---
name: cicd
description: Создаёт, проверяет, чинит и переносит CI/CD-пайплайны для GitHub Actions, Gitea Actions, GitLab CI, Azure Pipelines и Jenkins. Используй, когда пользователь просит написать, настроить, отревьюить, отладить или перевести пайплайн, workflow, `.github/workflows/*.yml`, `.gitea/workflows/*.yml`, `action.yml`, `.gitlab-ci.yml`, `azure-pipelines.yml`, `Jenkinsfile`, shared library, а также при словах «CI», «CD», «пайплайн», «деплой из CI», «почему упал пайплайн». Works for English requests too.
---

# CI/CD

Цель: пайплайн проходит проверку, работает с первого запуска и не открывает дыр в безопасности.
Скилл покрывает пять платформ. Детали каждой лежат в отдельном справочнике.

## Шаг 1. Определи платформу

| Признак | Платформа | Справочник |
|---|---|---|
| `.github/workflows/*.yml`, `action.yml`, «GitHub Actions» | GitHub Actions | [references/github-actions.md](references/github-actions.md) |
| `.gitea/workflows/*.yml`, remote на Gitea, «Gitea Actions», `act_runner` / `gitea-runner` | Gitea Actions | [references/gitea-actions.md](references/gitea-actions.md) + [references/github-actions.md](references/github-actions.md) |
| `.gitlab-ci.yml`, `include:`, CI/CD components | GitLab CI/CD | [references/gitlab-ci.md](references/gitlab-ci.md) |
| `azure-pipelines.yml`, `stages:` + `pool:`, Azure DevOps | Azure Pipelines | [references/azure-pipelines.md](references/azure-pipelines.md) |
| `Jenkinsfile`, `vars/*.groovy`, `pipeline { }` | Jenkins | [references/jenkins.md](references/jenkins.md) |

1. Если платформа видна по файлу или по словам пользователя, бери её.
2. Если нет, посмотри в репозитории: remote (`git remote -v`), существующие CI-файлы.
3. Если и это не помогло, задай один вопрос: «Для какой платформы: GitHub Actions, Gitea Actions, GitLab CI, Azure Pipelines или Jenkins?»

Файлы в `.github/workflows/` при remote на Gitea — это Gitea Actions: Gitea читает эту папку, если нет `.gitea/workflows/`.
Для Gitea читай оба справочника: синтаксис из github-actions.md, ограничения из gitea-actions.md.

Прочитай справочник платформы целиком до того, как писать или ревьюить YAML/Groovy.
Для переноса прочитай оба справочника.

## Шаг 2. Определи режим

| Режим | Запрос | Результат |
|---|---|---|
| Создать | «напиши пайплайн», «добавь деплой», «сделай reusable workflow» | Новые файлы + проверка + отчёт |
| Проверить | «проверь», «отревьюй», «lint», «аудит безопасности» | Список находок по уровням, без правок файла |
| Починить | «упал пайплайн», лог ошибки, «почему не запускается» | Причина + минимальная правка + проверка |
| Перенести | «переведи с Jenkins на GitHub Actions» | Новый файл на целевой платформе + таблица соответствий |
| Объяснить | «что делает этот пайплайн» | Описание по стадиям, риски отдельно |

В режиме «Проверить» не меняй файлы, пока пользователь не попросит.

## Шаг 3. Собери требования (режим «Создать» и «Перенести»)

Сначала найди ответы в репозитории, потом спрашивай:

| Что узнать | Где искать |
|---|---|
| Язык, версия, менеджер пакетов | `package.json` + lock-файл, `go.mod`, `pyproject.toml` / `requirements*.txt`, `pom.xml`, `build.gradle*`, `*.csproj`, `.nvmrc`, `.python-version` |
| Команды lint / test / build | `scripts` в `package.json`, `Makefile`, `tox.ini`, `justfile`, README |
| Docker-образ | `Dockerfile`, `docker-compose*.yml` |
| Куда деплой | `k8s/`, `helm/`, `terraform/`, `serverless.yml`, README |
| Основная ветка | `git symbolic-ref refs/remotes/origin/HEAD` или `git branch -a` |
| Существующий CI | все CI-файлы в репозитории |

Спрашивай только то, что нельзя вывести: целевое окружение деплоя, нужны ли ручные approvals,
какие секреты уже заведены, свои раннеры или облачные. Не больше трёх вопросов за раз.
Если ответа нет, выбери безопасный вариант по умолчанию и запиши его в «Допущения».

## Шаг 4. Общие стандарты для всех платформ

Каждый созданный пайплайн выполняет эти правила. Как именно — в справочнике платформы.

| # | Правило | Зачем |
|---|---|---|
| C1 | Минимальные права токена пайплайна. Повышать только для конкретного job | Компрометация одного шага не даёт записи в репозиторий |
| C2 | Секреты только из хранилища платформы (secrets, masked/protected variables, variable groups, credentials). Ни одного секрета в файле | Файл виден всем, у кого есть доступ к репозиторию |
| C3 | Для облака — OIDC / workload identity вместо долгоживущих ключей | Нет ключа — нечему утечь |
| C4 | Внешний код закреплён: actions по SHA, образы по тегу (лучше digest), include / library по тегу или SHA, задачи Azure по мажорной версии `@N` | Чужой релиз не меняет ваш пайплайн молча |
| C5 | Таймаут на каждый job | Зависший job не жжёт минуты часами |
| C6 | Отмена устаревших запусков одной ветки (concurrency / interruptible / disableConcurrentBuilds) | Экономия раннеров, нет гонок деплоя |
| C7 | Кеш зависимостей с ключом от lock-файла | Быстрее и воспроизводимо |
| C8 | Артефакты с ограниченным сроком хранения | Не копится мусор |
| C9 | Деплой в prod — только из защищённой ветки, через environment с approval или ручным шагом | Нет случайного деплоя |
| C10 | Код из PR форков не получает секретов | Чужой PR не крадёт секреты |
| C11 | Нет `curl ... \| bash` и скачивания скриптов без проверки контрольной суммы | Supply-chain атака |
| C12 | Пользовательский ввод (имя ветки, заголовок PR, параметры) не подставляется в shell напрямую — только через переменную окружения | Script injection |
| C13 | Понятные имена stage/job, файл с осмысленным именем в нижнем регистре через дефис | Читаемость и поиск по логам |
| C14 | Шаги очистки и отчёты выполняются и при падении (`if: always()`, `post { always }`, `when: always`, `condition: always()`) | Отчёты тестов видны при красном билде |

Не добавляй то, что пользователь не просил (деплой, security-сканеры, уведомления), без отметки
«Предлагаю добавить». Предложения пиши отдельным списком, не в файл.

## Шаг 5. Закрепление версий

Не выдумывай SHA, теги и версии. Получай их командой и пиши в ответе, откуда взял.

```bash
# Последние теги action
git ls-remote --tags --refs https://github.com/actions/checkout | tail -5
# SHA коммита для точного тега. Если строк две (аннотированный тег),
# бери SHA из строки с ^{}: первая строка — объект тега, а не коммит
git ls-remote https://github.com/actions/checkout refs/tags/v7.0.1 'refs/tags/v7.0.1^{}'
# Digest образа (если есть docker / crane)
docker buildx imagetools inspect node:22-alpine --format '{{json .Manifest.Digest}}'
```

Формат в GitHub Actions: `uses: actions/checkout@<40-символьный SHA> # v7.0.1`.
Если сети нет, оставь тег и напиши в отчёте: «SHA не закреплён, нет доступа к сети».
Если пользователь явно просит теги вместо SHA, выполни просьбу и отметь риск один раз.

## Шаг 6. Проверка

Каждый созданный или исправленный файл проходит проверку. Порядок гейтов:

1. **Синтаксис и схема** — обязательно. Если упало, чини и запускай снова.
2. **Безопасность** — обязательно. Находки `critical` и `high` исправляй до выдачи.
3. **Лучшие практики** — рекомендуется. Находки `medium` и `low` чини или перечисли в отчёте.
4. **Локальный прогон** — по желанию и только если инструмент уже есть.

| Платформа | Синтаксис | Безопасность | Локальный прогон |
|---|---|---|---|
| GitHub Actions | `actionlint` | `zizmor`, ручной чек-лист | `act` |
| Gitea Actions | `actionlint .gitea/workflows/*.yml` | `zizmor --offline`, ручной чек-лист | `gitea-runner exec` (раньше `act_runner exec`) |
| GitLab CI | `check-jsonschema --builtin-schema vendor.gitlab-ci`, `glab ci lint` | ручной чек-лист | `gitlab-ci-local` |
| Azure Pipelines | `yamllint`, `check-jsonschema --builtin-schema vendor.azure-pipelines`, REST API preview | ручной чек-лист | нет офлайн-средства |
| Jenkins | `npm-groovy-lint`, declarative linter на сервере | ручной чек-лист | Replay в UI |

Правила проверки:
- Сначала проверь, установлен ли инструмент (`actionlint -version`, `Get-Command actionlint`).
  Не устанавливай глобально без согласия пользователя. Предложи команду установки.
- Проверки, которым нужен сервер (GitLab CI Lint API, Azure preview API, Jenkins linter), требуют
  токен. Не вводи и не запрашивай токены в чате. Дай пользователю готовую команду, где токен
  берётся из переменной окружения.
- Если ни один инструмент не доступен, пройди «Чек-лист ревью» из справочника вручную
  и напиши в отчёте: «Не проверено инструментом, только ручной ревью».
- Не запускай реальные пайплайны, не пушь, не меняй настройки CI в веб-интерфейсе без явной просьбы.

## Уровни находок

| Уровень | Что значит | Действие |
|---|---|---|
| `critical` | Секрет в открытом виде, прямой путь к компрометации | Блокирует выдачу. Исправить сразу |
| `high` | Эксплуатируемое небезопасное поведение: injection, секреты в PR форков, `write-all` | Исправить до merge |
| `medium` | Пробел в защите с реальным риском: непинованный action, нет таймаута на деплое | Исправить скоро |
| `low` | Оптимизация и читаемость: нет кеша, лишний job, плохие имена | По желанию |

В режиме «Проверить» каждая находка: файл и строка, уровень, правило (C1–C14 или ID из справочника),
одна фраза о проблеме, исправление в виде кода.

## Режим «Починить»

1. Попроси или найди полный лог упавшего job. Без лога сначала проверь синтаксис.
2. Найди первую ошибку в логе, а не последнюю.
3. Сверься с таблицей «Частые ошибки» в справочнике платформы.
4. Внеси минимальную правку. Не переписывай пайплайн целиком без просьбы.
5. Прогони гейты из шага 6.
6. Напиши: причина одной фразой, что изменено, как убедиться, что помогло.

## Режим «Перенести»

Перенеси логику, а не синтаксис построчно. Таблица соответствий:

| Понятие | GitHub Actions | GitLab CI | Azure Pipelines | Jenkins |
|---|---|---|---|---|
| Файл | `.github/workflows/*.yml` | `.gitlab-ci.yml` | `azure-pipelines.yml` | `Jenkinsfile` |
| Триггер | `on:` | `workflow:rules`, `rules` | `trigger`, `pr`, `schedules` | `triggers {}`, webhook, multibranch |
| Группа шагов | `job` | `job` | `job` в `stage` | `stage` |
| Порядок | `needs` | `stages` + `needs` | `dependsOn` | порядок `stage`, `parallel` |
| Исполнитель | `runs-on` | `tags`, `image` | `pool` | `agent` |
| Матрица | `strategy.matrix` | `parallel:matrix` | `strategy: matrix` | `matrix {}` |
| Кеш | `actions/cache`, `setup-*` cache | `cache:` | `Cache@2` | плагин или volume на агенте |
| Артефакты | `upload/download-artifact` | `artifacts:` + `needs` | `PublishPipelineArtifact@1` | `archiveArtifacts`, `stash` |
| Секреты | `secrets.*`, environments | CI/CD variables (masked, protected) | variable groups, Key Vault | `credentials()`, `withCredentials` |
| Ручной шаг | environment + required reviewers | `when: manual`, protected env | environment approvals | `input` |
| Переиспользование | reusable workflow, composite action | `include`, `extends`, components | templates, `extends` | shared library |
| Условие | `if:` | `rules: - if:` | `condition:` | `when {}` |
| Отмена старых запусков | `concurrency` | `interruptible` + auto-cancel | `pr: autoCancel`, `trigger: batch` | `disableConcurrentBuilds(abortPrevious: true)` |

Gitea Actions в таблице — как GitHub Actions, кроме: файл в `.gitea/workflows/`, ручной шаг — только
`workflow_dispatch` с проверкой автора (environments и approvals игнорируются), OIDC нет.
Перенос GitHub ↔ Gitea обычно сводится к правкам из таблицы отличий в gitea-actions.md.

После переноса приложи список того, что не переносится один к одному (плагины Jenkins без аналога,
настройки в UI, секреты, которые нужно завести заново).

## Формат ответа

**Создать / перенести:**
1. Пути созданных файлов.
2. Файлы целиком.
3. Результат проверки: какие инструменты запущены и что они вернули. Или «не проверено инструментом».
4. Решения по безопасности: какие права выданы, какие секреты и переменные нужно завести, где.
5. Допущения.
6. Закреплённые версии: action / образ, тег, SHA или digest, источник.
7. «Предлагаю добавить» — если есть.

**Проверить:** таблица находок по уровням, от `critical` к `low`. В конце итог: сколько находок
каждого уровня и можно ли мержить.

**Починить:** причина, diff правки, как проверить.

## Когда задача выполнена

- Платформа и режим выбраны явно.
- Справочник платформы прочитан.
- Правила C1–C14 выполнены или отклонения перечислены с причиной.
- Внешние зависимости закреплены, или в отчёте сказано, почему нет.
- Гейты 1 и 2 пройдены, или в отчёте сказано, что проверка ручная.
- Нет `critical` и `high` находок в выданном файле.

## Источник

Скилл собран по мотивам CI/CD-части [akin-ozer/cc-devops-skills](https://github.com/akin-ozer/cc-devops-skills)
(скиллы `github-actions-*`, `gitlab-ci-*`, `azure-pipelines-*`, `jenkinsfile-*`), лицензия Apache-2.0.
Тексты переработаны и сокращены, скрипты исходника не включены.
Справочника по Gitea в исходнике нет: он написан по документации docs.gitea.com (декабрь 2026).
