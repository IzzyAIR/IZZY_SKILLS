# Gitea Actions

Файлы: workflow в `.gitea/workflows/*.yml`. Если этой папки нет, Gitea читает `.github/workflows/`.
Папки не объединяются: при наличии `.gitea/workflows` файлы из `.github/workflows` игнорируются (настройка `WORKFLOW_DIRS`).
Синтаксис почти совпадает с GitHub Actions. Этот файл описывает только отличия. Общий синтаксис,
паттерны и ошибки бери из [github-actions.md](github-actions.md), затем применяй ограничения отсюда.

Сверено с docs.gitea.com в декабре 2026: Gitea 28.x (после 1.27 нумерация сменилась), runner 5.x.
Поведение зависит от версии. Если важная деталь не подтверждена, спроси версию Gitea у пользователя
или посмотри `https://<gitea>/api/v1/version`.

## Генерация

1. Узнай версию Gitea и runner'а, метки runner'ов (`runs-on`), есть ли у runner'а доступ к github.com,
   значение `DEFAULT_ACTIONS_URL` на инстансе, куда деплой.
2. Положи файл в `.gitea/workflows/`. Если в репозитории уже есть `.github/workflows/` и он должен
   работать и на GitHub, не создавай `.gitea/workflows/`: иначе Gitea перестанет видеть старые файлы.
3. Возьми базовый шаблон ниже. Паттерны (matrix, кеш, reusable workflow, composite action) бери
   из github-actions.md, проверив их по таблице отличий.
4. Проверь по разделу «Проверка».
5. В отчёте перечисли: секреты и переменные (уровень: repo / org / user), метки runner'ов,
   настройки репозитория (Actions включены, права токена, защищённые ветки и теги).

Отличия от GitHub Actions:

| Возможность | В Gitea | Что делать |
|---|---|---|
| `environment:` у job | Игнорируется. Нет approvals, нет секретов окружения | Защита деплоя — см. раздел «Деплой без environments» |
| OIDC (`permissions: id-token: write`) | Scope `id-token` не поддерживается | Короткоживущий токен из своего хранилища секретов или pull-деплой (Argo CD, Flux) |
| `permissions` | Работает для `contents`, `code`, `releases`, `issues`, `pull-requests`, `actions`, `wiki`, `projects`, `packages`. Scopes `statuses`, `checks`, `deployments`, `id-token`, `security-events`, `pages` не поддерживаются | Задавай `permissions` как в GitHub. Максимум ограничивают настройки репозитория (Settings → Actions → General) |
| `GITEA_TOKEN` и package registry | По странице сравнения токен не может публиковать в registry своего репозитория | Отдельный PAT со scope `write:package` в секрете |
| `uses:` | По умолчанию короткое имя ищется на `DEFAULT_ACTIONS_URL` (по умолчанию `github` = github.com). Можно абсолютный URL: `https://gitea.com/actions/checkout@v4`. Префикс `self:` — свой инстанс, `builtin:checkout` — встроенный checkout runner'а | Если у runner'а нет доступа к github.com, используй зеркало на своём инстансе и `self:` или абсолютный URL |
| Контекст | Есть `gitea.*` — алиас `github.*` | Пиши `github.*`: так файл понимают `actionlint` и GitHub |
| Токен | `secrets.GITEA_TOKEN` и `secrets.GITHUB_TOKEN` | Любое имя; для совместимости — `GITHUB_TOKEN` |
| `runs-on` | Метки runner'а, строка, массив или выражение. Нет меток GitHub-hosted, кроме тех, что зарегистрированы | Бери метки из конфигурации runner'а |
| Ref у `pull_request` | `refs/pull/N/head`, а не merge-коммит | Тесты идут на коде ветки PR без слияния с целевой |
| Таймаут | Действует `runner.timeout` (по умолчанию 3h) и серверный `ENDLESS_TASK_TIMEOUT` (3h) | Ставь `timeout-minutes` всё равно, но проверь, что версия его соблюдает. Не полагайся только на него |
| `concurrency` | Поддержка зависит от версии, в старых версиях ключ игнорировался | Оставь ключ. Для деплоя не полагайся только на него |
| Problem matchers, аннотации | Игнорируются | Смотри вывод в логе |
| `schedule` | Поддерживается, а также `@daily`, `@hourly`, `@weekly`, `@monthly`, `@yearly` | Для переносимости пиши обычный CRON |
| События | `push`, `pull_request`, `pull_request_target`, `workflow_dispatch`, `workflow_call`, `schedule` и др. | Как в GitHub |
| Артефакты и кеш | Runner подменяет `actions/cache`, `upload-artifact`, `download-artifact` (опция `runner.patch_actions`). Срок хранения артефактов по умолчанию 90 дней | На старом runner'е v4 артефакт-actions падает с ошибкой про GHES: обнови runner или используй v3 |
| Секреты и переменные | Уровни user, organization, repository. Имена без префиксов `GITHUB_`, `GITEA_`, переменные — без `CI` | Ближе к репозиторию — выше приоритет |

Версии actions. Новые мажорные версии (`checkout@v5+`, `setup-node@v5+`) работают на Node 24.
Старый runner может их не запустить. Если версия runner'а неизвестна, бери `@v4` и пиши в отчёте почему.
Закрепление SHA — как в github-actions.md, но `git ls-remote` делай на тот хост, откуда runner берёт action.

## Базовый шаблон

CI для Node.js: lint → test → build → публикация образа в registry Gitea по тегу `v*`.

```yaml
# .gitea/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
    tags: ['v*']
  pull_request:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  lint:
    runs-on: ubuntu-latest              # метка вашего runner'а
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4       # закрепить SHA перед выдачей
      - uses: actions/setup-node@v4
        with: { node-version: '24', cache: npm }
      - run: npm ci
      - run: npm run lint

  test:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: '24', cache: npm }
      - run: npm ci
      - run: npm test

  image:
    needs: [lint, test]
    if: startsWith(github.ref, 'refs/tags/v')
    runs-on: docker                     # runner с Docker CLI и доступом к демону
    timeout-minutes: 20
    steps:
      - uses: actions/checkout@v4
      - name: Build and push
        env:
          REGISTRY: gitea.example.com
          IMAGE: gitea.example.com/${{ github.repository }}
          TAG: ${{ github.ref_name }}
          REGISTRY_USER: ${{ github.actor }}
          REGISTRY_TOKEN: ${{ secrets.REGISTRY_TOKEN }}   # PAT со scope write:package
        run: |
          echo "$REGISTRY_TOKEN" | docker login "$REGISTRY" -u "$REGISTRY_USER" --password-stdin
          docker build --pull -t "$IMAGE:$TAG" .
          docker push "$IMAGE:$TAG"
          docker logout "$REGISTRY"
```

Что настроить: Actions включены в репозитории; runner с метками `ubuntu-latest` и `docker`;
секрет `REGISTRY_TOKEN`; защищённые теги `v*`, чтобы релиз мог создать только мейнтейнер.
Имя образа в registry должно быть в нижнем регистре: если владелец или репозиторий с заглавными
буквами, приведи `IMAGE` к нижнему регистру (`${IMAGE,,}` в bash).

## Паттерны

Общие паттерны — в github-actions.md. Ниже то, что в Gitea делается иначе.

Action с другого хоста и встроенный checkout:

```yaml
steps:
  - uses: https://gitea.com/actions/checkout@v4            # абсолютный URL
  - uses: self:infra/ci-actions/setup-tools@v1.2.0         # свой инстанс (зеркало)
  - uses: builtin:checkout                                 # встроенный в runner, без Node.js
```

`builtin:` и `self:` есть только в Gitea: такой файл не запустится на GitHub и не пройдёт `actionlint`.

Reusable workflow со своего инстанса:

```yaml
jobs:
  build:
    uses: self:platform/ci-templates/.gitea/workflows/build.yml@v1.4.0
    with:
      node-version: '24'
    secrets:
      NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

Для шаблонов из приватного репозитория владелец настраивает Collaborative owners или
Cross-Repository Access. Закрепляй тег или SHA, не ветку.

Деплой без environments. Approvals нет, поэтому защиту собирают из нескольких частей:

```yaml
on:
  workflow_dispatch:
    inputs:
      version: { description: Тег релиза, type: string, required: true }

jobs:
  deploy-prod:
    runs-on: deploy                       # отдельный runner только для деплоя
    timeout-minutes: 15
    if: github.ref == 'refs/heads/main'
    steps:
      - name: Check actor
        env:
          ACTOR: ${{ github.actor }}
          ALLOWED: ${{ vars.PROD_DEPLOYERS }}   # переменная репо: "alice bob"
        run: |
          case " $ALLOWED " in *" $ACTOR "*) ;; *) echo "not allowed: $ACTOR"; exit 1;; esac
      - name: Validate version
        env:
          VERSION: ${{ inputs.version }}
        run: '[[ "$VERSION" =~ ^v[0-9]+\.[0-9]+\.[0-9]+$ ]] || { echo "bad version"; exit 1; }'
      - uses: actions/checkout@v4
        with: { ref: '${{ inputs.version }}' }
      - name: Deploy
        env:
          DEPLOY_KEY: ${{ secrets.PROD_DEPLOY_KEY }}
          VERSION: ${{ inputs.version }}
        run: ./scripts/deploy.sh prod "$VERSION"
```

Проверка `github.actor` в шаге не защищает секреты: секреты репозитория видит любой workflow в любой ветке.
Надёжнее:
- prod-секреты держать в отдельном deploy-репозитории, куда пишут только мейнтейнеры;
- или pull-деплой: CI публикует образ, а Argo CD / Flux в кластере сам забирает новую версию;
- метка runner'а `deploy` только на runner'е, зарегистрированном в этом репозитории или организации.

Сборка образа. Job должен видеть Docker-демон. Варианты:
- runner с меткой `host` или `self-hosted` и Docker на хосте — просто, но job работает прямо на хосте;
- проброс сокета хоста в job-контейнер — фактически root на хосте runner'а;
- rootless BuildKit или Buildah в job-контейнере — безопаснее, без privileged.

Разрешённые для монтирования пути задаёт `container.valid_volumes` в конфиге runner'а, привилегированный режим — `container.privileged`.

## Безопасность

Правила из github-actions.md действуют полностью: script injection, `pull_request_target` с checkout кода PR,
секреты в логах, `curl | bash`, закрепление actions. Дополнительно для Gitea:

- **critical — нет секретов окружения.** Секреты repo и org видит любой workflow в любой ветке. Пользователь с правом push создаёт ветку с workflow, который печатает секрет в файл или отправляет наружу. Prod-секреты держи вне репозитория с широким доступом на запись (см. «Деплой без environments»).
- **critical — `environment:` ничего не защищает.** Ключ игнорируется. Не пиши в отчёте, что деплой защищён approvals.
- **high — runner с доступом к Docker-демону хоста.** Проброс `/var/run/docker.sock`, `container.privileged: true`, метка `host` дают коду из репозитория root на хосте. Такие runner'ы — только для доверенных репозиториев, не для PR из форков и не на общем инстансе.
- **high — общий runner на весь инстанс.** Runner уровня instance выполняет код всех репозиториев. Для деплоя и секретов регистрируй runner на уровне репозитория или организации, лучше с `--ephemeral`.
- **high — `uses:` с чужого хоста без закрепления.** Абсолютный URL на неизвестный git-хост — то же, что непинованный action. Закрепляй SHA, критичные actions зеркалируй на свой инстанс.
- **high — PAT для registry с лишними правами.** Отдельный токен только со scope `write:package`, от служебного пользователя, не от администратора.
- **medium — права `GITEA_TOKEN`.** По умолчанию максимум `write` для всех scopes. В Settings → Actions → General выставь ограничительный режим и задавай `permissions: contents: read` в каждом workflow.
- **medium — `DEFAULT_ACTIONS_URL=github` при закрытом контуре.** Runner ходит на github.com за каждым action. Для изолированной сети — зеркала и `self`.
- **medium — `--instance` runner'а указывает на `localhost`.** Job-контейнеры не достучатся до Gitea. Указывай `ROOT_URL` инстанса.

## Проверка

`actionlint` работает, но с оговорками:
- путь передавай явно, иначе проверяется только `.github/workflows`:
  `actionlint .gitea/workflows/*.yml`;
- свои метки runner'ов внеси в `.github/actionlint.yaml` (`self-hosted-runner: labels: [docker, deploy]`);
- `gitea.*`, `self:`, `builtin:`, абсолютные URL в `uses:` он считает ошибками. Это ожидаемые находки, а не баг файла. Отметь их в отчёте.

`zizmor` — для security-аудита так же, как для GitHub: `zizmor --offline .gitea/workflows/`.
Онлайн-аудиты zizmor обращаются к GitHub API и для Gitea-actions не подходят.

Локальный прогон через runner (Docker или Podman):

```bash
gitea-runner exec -W .gitea/workflows/ci.yml -j lint        # раньше: act_runner exec ...
gitea-runner exec -W .gitea/workflows/ci.yml -n             # dry-run
gitea-runner exec -W .gitea/workflows/ci.yml -s NPM_TOKEN --var NODE_ENV=test
```

`exec` работает без инстанса Gitea. Кеш и связь с сервером в нём не действуют.
Можно и `act -W .gitea/workflows/`, но он не знает Gitea-расширений.

Серверная проверка: workflow с ошибкой разбора Gitea показывает в списке Actions репозитория с текстом ошибки.
Отправь ветку и посмотри вкладку Actions. Пуш делай только с согласия пользователя.

Порядок гейтов:
1. `actionlint` по `.gitea/workflows/*.yml`. Ошибки, кроме ожидаемых Gitea-расширений, исправь.
2. `zizmor --offline`. Critical и high исправь.
3. Ручной чек-лист ниже.
4. `gitea-runner exec` для job без внешних сервисов.

Если инструментов нет, проверь вручную и напиши «не проверено инструментами»:
- файл лежит там, где его прочитает Gitea (`.gitea/workflows` или `.github/workflows`, но не оба варианта с разным содержимым);
- `runs-on` совпадает с метками runner'а;
- нет надежды на `environment`, OIDC, approvals;
- секреты не выводятся и не уходят в артефакты;
- external actions закреплены и доступны runner'у по сети.

## Частые ошибки

| Симптом | Причина | Исправление |
|---|---|---|
| Workflow не появляется во вкладке Actions | Actions выключены в репозитории или на инстансе | Включить в настройках репозитория (и `[actions] ENABLED` на сервере) |
| Файл из `.github/workflows` не запускается | Есть папка `.gitea/workflows`, Gitea берёт только её | Перенести файл или удалить пустую `.gitea/workflows` |
| Job висит в ожидании runner'а | Нет online runner'а с меткой из `runs-on` | Исправить метку или зарегистрировать runner с ней |
| Job запустился в неожиданном образе | `runs-on` не совпал с метками, взят `runner.default_image` | Добавить метку в runner: `имя:docker://образ` |
| `uses: actions/...` не скачивается | Нет доступа к github.com или `DEFAULT_ACTIONS_URL=self` без зеркала | Зеркало на инстансе, абсолютный URL или открыть доступ |
| Action на Node 24 не запускается | Старый runner не знает `runs.using: node24` | Обновить runner или взять предыдущую мажорную версию action |
| `upload-artifact@v4`: ошибка про GHES | Старый runner без подмены артефакт-actions или `runner.patch_actions: false` | Обновить runner, включить подмену или взять `@v3` |
| Кеш не восстанавливается | Job-контейнер не достаёт до cache-сервера runner'а | Настроить `cache.host`/`cache.port` или внешний cache-сервер |
| `401` / `denied` при `docker push` | `GITEA_TOKEN` не пишет в registry | PAT со scope `write:package` в секрете |
| `Cannot connect to the Docker daemon` | В job-контейнере нет доступа к демону | Runner с Docker-демоном, разрешённый сокет в `valid_volumes` или rootless BuildKit |
| Job не достучался до Gitea: `connection refused` на `localhost` | Runner зарегистрирован с `--instance http://localhost:3000` | Перерегистрировать с адресом `ROOT_URL` |
| Нет запроса approval перед деплоем | `environment:` игнорируется | `workflow_dispatch` + проверка автора + отдельный runner или pull-деплой |
| `actionlint`: `undefined variable "gitea"` | Контекст `gitea.*` не знает actionlint | Заменить на `github.*` |
| Секрет пустой | PR из форка, неверный уровень секрета или запрещённое имя (`GITEA_*`, `GITHUB_*`) | Проверить уровень и имя; для форков секретов нет |
| Тесты PR зелёные, а после merge падают | У `pull_request` ref = `refs/pull/N/head`, без слияния с целевой веткой | Отдельный job: `git merge origin/main` перед тестом или прогон на `push` в main |
| Job оборвался через 3 часа | `runner.timeout` / `ENDLESS_TASK_TIMEOUT` | Ускорить job или поднять лимит в конфиге runner'а и сервера |

## Чек-лист ревью

- [critical] Prod-секреты недоступны workflow из произвольных веток: отдельный deploy-репозиторий, pull-деплой или аналог.
- [critical] Отчёт не утверждает, что `environment:` даёт approvals или секреты окружения.
- [critical] Все пункты [critical] из чек-листа github-actions.md: injection, `pull_request_target`, секреты в логах.
- [high] Runner'ы с доступом к Docker-демону, `privileged` или меткой `host` не выполняют недоверенный код.
- [high] Деплой — на отдельном runner'е уровня репозитория или организации.
- [high] Внешние actions закреплены по SHA; хост action доступен runner'у; критичные actions зеркалированы.
- [high] Registry — через PAT с минимальным scope, `docker login --password-stdin`.
- [medium] `permissions` задан на уровне workflow; режим токена в настройках ограничительный.
- [medium] `runs-on` совпадает с реальными метками; `timeout-minutes` стоит, лимиты runner'а известны.
- [medium] Используется `github.*`, а не `gitea.*`, если файл должен проверяться `actionlint` или работать на GitHub.
- [medium] Версии actions совместимы с версией runner'а.
- [low] Файл лежит в правильной папке; нет двух копий в `.gitea/` и `.github/`.
- [low] В отчёте перечислены секреты, переменные, метки runner'ов и настройки репозитория.
