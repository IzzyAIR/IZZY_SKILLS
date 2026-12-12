# GitLab CI/CD

Файлы: `.gitlab-ci.yml` в корне репозитория, include-файлы (обычно `.gitlab/ci/*.yml`), CI/CD components (`templates/<name>.yml` или `templates/<name>/template.yml` в проекте компонентов).
Справочник покрывает генерацию, типовые паттерны, безопасность, проверку инструментами и ревью. Ключи сверены с актуальным GitLab (18.x); если проект на старом self-managed GitLab, уточните версию у пользователя.

## Генерация

Порядок шагов:

1. Соберите контекст: язык и менеджер пакетов (lock-файл), Dockerfile, куда деплой (k8s, VM, облако), какие окружения, есть ли монорепо, версия GitLab (SaaS или self-managed), теги runner'ов.
2. Решите модель пайплайна: MR-пайплайны + пайплайны веток (по умолчанию), теги для релизов. Зафиксируйте это в `workflow:rules`.
3. Определите `stages` (короткие имена: `lint`, `test`, `build`, `deploy`). Связи между job задайте через `needs`, а не только через порядок stage.
4. Вынесите общее в `default:` и скрытые job (`.name`) с `extends`. Повтор отдельных секций — через `!reference`.
5. Напишите job. Для каждого задайте `timeout`, `rules`, кеш или артефакты по необходимости.
6. Проверьте файл (раздел «Проверка») и пройдите «Чек-лист ревью».
7. В отчёте перечислите переменные CI/CD, которые пользователь должен создать (имя, `masked`/`protected`, окружение), и настройки проекта (protected branches/environments, runner'ы).

Обязательные стандарты:

- `workflow:rules` с защитой от дублей: если для ветки открыт MR, branch-пайплайн не создаётся. Без этого на каждый push идут два пайплайна.
- Только `rules`. `only`/`except` устарели, смешивать их с `rules` в одном job нельзя (ошибка конфигурации).
- `needs` для DAG. Job без зависимостей получает `needs: []` и стартует сразу. Если артефакты не нужны: `needs: [{job: build, artifacts: false}]`.
- `interruptible: true` для lint/test/build плюс `workflow:auto_cancel:on_new_commit: interruptible`. Деплой — `interruptible: false`.
- `timeout` на каждом job (обычно 10–30 минут). Так зависший job не держит runner час.
- Кеш с `key: files:` (lock-файл). Кеш — для зависимостей, артефакты — для результатов сборки. Job, которые только читают кеш, ставят `policy: pull`.
- `artifacts:expire_in` всегда. Отчёты тестов — через `artifacts:reports` (`junit`, `coverage_report`).
- Образы с конкретным тегом (`node:22.12.0-alpine`, `python:3.12-slim`), не `latest` и не без тега. Для prod-критичных образов — digest (`image@sha256:...`).
- Деплой: `environment` (`name`, `url`, `deployment_tier`), prod — `when: manual` и protected environment с обязательным approval в настройках проекта.
- `resource_group` на каждом деплое: два деплоя в одно окружение не идут параллельно. `id_tokens` (OIDC) для доступа в облако и Vault вместо статичных ключей в переменных.
- `default:` для `image`, `timeout`, `interruptible`, `retry`, `tags`. `extends` и `!reference` вместо копипасты. YAML-якоря (`&`/`*`) работают только внутри одного файла — для include они не подходят.
- `retry` только на инфраструктурные сбои (`runner_system_failure`, `stuck_or_timeout_failure`, `api_failure`), `max` не больше 2. Повтор упавших тестов маскирует flaky-тесты.
- Имена job — kebab-case (`test-unit`, `deploy-production`). Переменные — UPPER_SNAKE_CASE.

## Базовый шаблон

Node.js-приложение: lint и test параллельно → сборка образа → staging автоматически → production вручную.

```yaml
workflow:
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH && $CI_OPEN_MERGE_REQUESTS
      when: never                       # для ветки с открытым MR работает только MR-пайплайн
    - if: $CI_COMMIT_BRANCH
    - if: $CI_COMMIT_TAG
  auto_cancel:
    on_new_commit: interruptible

stages:
  - lint
  - test
  - build
  - deploy

variables:
  IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

default:
  image: node:22.12.0-alpine            # конкретный тег; обновляйте осознанно
  interruptible: true
  timeout: 15 minutes
  retry:
    max: 2
    when: [runner_system_failure, stuck_or_timeout_failure]

.node-deps:
  cache:
    key:
      files: [package-lock.json]
    paths: [.npm/]
  before_script:
    - npm ci --cache .npm --prefer-offline

lint:
  stage: lint
  extends: .node-deps
  needs: []
  timeout: 10 minutes
  script:
    - npm run lint

test:
  stage: test
  extends: .node-deps
  needs: []
  timeout: 20 minutes
  script:
    - npm test -- --ci --coverage
  coverage: '/All files[^|]*\|[^|]*\s+([\d\.]+)/'
  artifacts:
    when: always
    expire_in: 1 week
    reports:
      junit: junit.xml
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

build-image:
  stage: build
  image: docker:27.5.1
  services:
    - docker:27.5.1-dind
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  needs:
    - { job: lint, artifacts: false }
    - { job: test, artifacts: false }
  timeout: 20 minutes
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
  script:
    - docker build --pull -t "$IMAGE" .
    - docker push "$IMAGE"
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

.deploy:
  stage: deploy
  image: alpine:3.20
  interruptible: false
  timeout: 15 minutes
  id_tokens:
    DEPLOY_ID_TOKEN:
      aud: https://deploy.example.com   # audience, который ждёт облако или Vault
  script:
    - ./scripts/deploy.sh "$CI_ENVIRONMENT_NAME" "$IMAGE"

deploy-staging:
  extends: .deploy
  needs: [build-image]
  resource_group: staging
  environment:
    name: staging
    url: https://staging.example.com
    deployment_tier: staging
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH

deploy-production:
  extends: .deploy
  needs: [deploy-staging]
  resource_group: production
  environment:
    name: production
    url: https://example.com
    deployment_tier: production
  manual_confirmation: "Deploy to production?"
  rules:
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
      when: manual                      # manual в rules => allow_failure: false, пайплайн ждёт запуска
```

Что настроить в проекте: `main` — protected branch; `production` — protected environment с approval; переменные деплоя — `protected` и `masked`; OIDC-доверие на стороне облака для `aud` и `project_path`.

## Паттерны

`parallel:matrix` — до 200 job из одного описания. Переменные матрицы доступны в `image` и `script`:

```yaml
test-matrix:
  stage: test
  image: python:${PYTHON_VERSION}-slim
  timeout: 20 minutes
  parallel:
    matrix:
      - PYTHON_VERSION: ["3.11", "3.12", "3.13"]
        DB: [postgres, mysql]
  script:
    - pytest --db "$DB"
```

Кеш по менеджеру пакетов. Путь кеша должен лежать внутри `$CI_PROJECT_DIR`:

```yaml
.npm-cache:
  cache:
    key: { files: [package-lock.json] }
    paths: [.npm/]
  before_script: [npm ci --cache .npm --prefer-offline]

.pip-cache:
  variables:
    PIP_CACHE_DIR: $CI_PROJECT_DIR/.cache/pip
  cache:
    key: { files: [requirements.txt] }
    paths: [.cache/pip/]

.maven-cache:
  variables:
    MAVEN_OPTS: -Dmaven.repo.local=$CI_PROJECT_DIR/.m2/repository
  cache:
    key: { files: [pom.xml] }
    paths: [.m2/repository/]
```

Сборка образа. Варианты:

- DinD + `docker buildx`: полный Docker CLI, multi-arch, кеш слоёв через `--cache-from`/`--cache-to type=registry`. Минус: нужен runner с `privileged = true` — job получает root на хосте runner'а. Только на выделенных runner'ах.
- BuildKit rootless (`moby/buildkit:*-rootless`) или Buildah: без privileged, кеш в registry. Минус: другой CLI, на некоторых хостах нужны настройки seccomp/AppArmor у runner'а.
- Kaniko: upstream-проект Google архивирован в 2025 году. Для новых пайплайнов не выбирайте; в существующих — закрепите версию и запланируйте переход.

```yaml
build-multiarch:
  stage: build
  image: docker:27.5.1
  services: [docker:27.5.1-dind]
  variables:
    DOCKER_TLS_CERTDIR: "/certs"
  timeout: 30 minutes
  before_script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login -u "$CI_REGISTRY_USER" --password-stdin "$CI_REGISTRY"
    - docker buildx create --use
  script:
    - docker buildx build --platform linux/amd64,linux/arm64
        --cache-from type=registry,ref=$CI_REGISTRY_IMAGE:buildcache
        --cache-to type=registry,ref=$CI_REGISTRY_IMAGE:buildcache,mode=max
        -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" --push .
```

`include` — всегда с закреплённой версией:

```yaml
include:
  - local: .gitlab/ci/test.yml
  - project: my-group/ci-templates
    ref: v2.3.0                         # тег или SHA, не ветка
    file:
      - /templates/docker.yml
  - remote: https://example.com/ci/common.yml
    integrity: sha256-<base64-хеш>      # GitLab 17.9+; иначе — скопируйте файл в репозиторий
  - template: Jobs/SAST.gitlab-ci.yml
  - component: $CI_SERVER_FQDN/my-group/ci-components/node-test@1.2.0
    inputs:
      stage: test
```

CI/CD component. Файл `templates/node-test/template.yml` в проекте компонентов; заголовок `spec` отделён `---`; значения подставляются через `$[[ inputs.* ]]` при создании пайплайна:

```yaml
spec:
  inputs:
    stage:
      default: test
    node_version:
      default: "22"
      options: ["20", "22", "24"]
      description: Node.js major version
    test_command:
      default: npm test
---
node-test:
  stage: $[[ inputs.stage ]]
  image: node:$[[ inputs.node_version ]]-alpine
  timeout: 20 minutes
  script:
    - npm ci
    - $[[ inputs.test_command ]]
```

Версия компонента: `@1.2.0` (точно), `@1.2` или `@1` (последний релиз в рамках версии, нужен релиз в CI/CD Catalog), `@<sha>`, `@~latest` (не для prod). Секреты в `inputs` не передавайте — передавайте имя переменной.

Parent-child и multi-project. `strategy: depend` делает статус родителя зависимым от downstream:

```yaml
backend:
  stage: test
  trigger:
    include: backend/.gitlab-ci.yml
    strategy: depend
  rules:
    - changes: [backend/**/*]

deploy-infra:
  stage: deploy
  variables:
    APP_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA   # уходит в downstream
  trigger:
    project: my-group/infra
    branch: main
    strategy: depend
```

Динамический child-пайплайн: job генерирует YAML в артефакт, trigger-job подключает его через `trigger:include: [{artifact: child.yml, job: generate-child}]` и `needs: [generate-child]`. Для multi-project пользователь, запустивший пайплайн, должен иметь право запускать пайплайны в ветке downstream-проекта.

`rules:changes` для монорепо. В MR-пайплайне сравнение идёт с целевой веткой. В branch-пайплайнах для новой ветки и в tag-пайплайнах `changes` всегда истинно — задайте `compare_to`:

```yaml
api-test:
  stage: test
  script: make -C services/api test
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      changes:
        paths: [services/api/**/*, libs/common/**/*]
    - if: $CI_COMMIT_BRANCH
      changes:
        paths: [services/api/**/*, libs/common/**/*]
        compare_to: refs/heads/main
```

Review apps. Stop-job: то же окружение, `action: stop`, `when: manual`, те же `rules` и `needs`, что у основного job:

```yaml
review:
  stage: deploy
  script: ./scripts/review-up.sh
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    url: https://$CI_ENVIRONMENT_SLUG.review.example.com
    on_stop: stop-review
    auto_stop_in: 3 days
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"

stop-review:
  stage: deploy
  script: ./scripts/review-down.sh
  environment:
    name: review/$CI_COMMIT_REF_SLUG
    action: stop
  allow_failure: true
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
      when: manual
```

Встроенные security-шаблоны. Им нужен stage `test` в `stages`. Настройка — через переменные (например, `SAST_EXCLUDED_PATHS`) или переопределение job с тем же именем:

```yaml
include:
  - template: Jobs/SAST.gitlab-ci.yml
  - template: Jobs/Secret-Detection.gitlab-ci.yml
  - template: Jobs/Dependency-Scanning.gitlab-ci.yml
```

Шаблоны содержат свои `rules`. Если `workflow:rules` оставляет только MR-пайплайны, часть security-job может не попасть в пайплайн. Проверьте итоговый список job в CI Lint (dry run) или pipeline editor. SAST и Secret Detection работают на всех тарифах. Dependency Scanning и отчёты в MR-виджете — Ultimate; уточните тариф у пользователя.

## Безопасность

| Уровень | Правило |
|---|---|
| critical | Секрет в YAML: пароль, токен, ключ, приватный ключ, строка подключения с паролем — в `variables`, `script`, `inputs` компонента. Перенесите в CI/CD variables (`masked`, `protected`) или во внешний secrets manager (`secrets:`). Утёкший секрет — отозвать, удаления из истории мало. |
| critical | `include:remote` по `http://`. Только HTTPS. |
| high | `curl ... \| bash`, `wget ... \| sh`, `eval $VAR`. Скачайте файл, проверьте контрольную сумму, затем запускайте. |
| high | Вывод секретов в лог: `echo $TOKEN`, `env`, `printenv`, `set -x` в job с секретами, `docker login -p $PASS`. Используйте `--password-stdin`, не печатайте окружение. |
| high | `include:remote` без проверки целостности. Добавьте `integrity` (17.9+) или храните копию в своём проекте и подключайте через `project` + `ref`. |
| high | Деплой в prod без защиты: нет protected branch/tag в `rules`, нет protected environment, нет `when: manual`. Prod-деплой запускается только с protected ref. |
| high | Переменные с секретами без `protected`: их видит любой пайплайн, включая ветки разработчиков. Без `masked` (или «masked and hidden») — значение попадёт в лог при случайном выводе. |
| high | Артефакты с широкими путями (`.`, `**/*`) или чувствительными файлами (`.env`, `*.pem`, `secrets/`). Указывайте явные пути. |
| high | Статичные облачные ключи (`AWS_SECRET_ACCESS_KEY` и т.п.) там, где можно `id_tokens` (OIDC) с короткоживущими токенами. |
| medium | DinD требует `privileged = true` у runner'а. Используйте выделенные runner'ы для сборки или rootless BuildKit/Buildah. Не запускайте privileged на общих runner'ах с чужими проектами. |
| medium | Образы `:latest` или без тега, образ из переменной без digest. Закрепите тег, для критичных — digest. |
| medium | `include:project` без `ref` или с веткой в `ref`; компонент `@~latest`. Закрепите тег или SHA. |
| medium | `CI_JOB_TOKEN` scope: держите включённым allowlist (Settings > CI/CD > Job token permissions), добавляйте только нужные проекты. Не заменяйте job token персональным токеном. |
| medium | `CI_DEBUG_TRACE: "true"` в файле: выводит все переменные. Только временно и не в prod-job. |
| medium | `--insecure`, `curl -k`, `chmod 777`, `--no-verify`, `npm install` без lock-файла, `pip install` без версий. |
| medium | `GIT_STRATEGY: none` в job, который запускает скрипты: код приходит не из репозитория — убедитесь, что источник доверенный. |
| low | Образы из неизвестных registry; удобнее Dependency Proxy или свой registry-mirror. |
| low | Старые пути шаблонов `Security/*.gitlab-ci.yml` — предпочитайте `Jobs/*.gitlab-ci.yml` из актуальной документации; `include:template` Auto-DevOps без ревью его состава. |

Merge request из форков: пайплайн форка по умолчанию идёт в проекте форка и не видит protected-переменные родителя. Не включайте запуск пайплайнов форков в родительском проекте без ревью кода.

## Проверка

Инструменты:

- `check-jsonschema` — схема GitLab CI, без сети и токена:
  `check-jsonschema --builtin-schema vendor.gitlab-ci --data-transform gitlab-ci .gitlab-ci.yml`
  `--data-transform gitlab-ci` нужен для тегов `!reference`. Схема не раскрывает `include` и не проверяет связи между job.
- `yamllint` — синтаксис и стиль YAML: `yamllint -d "{extends: default, rules: {line-length: disable, document-start: disable}}" .gitlab-ci.yml`.
- CI Lint API — полная серверная проверка с раскрытием `include`, `extends`, `rules`: `POST /api/v4/projects/:id/ci/lint` с полем `content`; `dry_run: true` симулирует создание пайплайна. Глобальный `POST /api/v4/ci/lint` удалён в GitLab 16.0.
- `glab ci lint .gitlab-ci.yml` — то же через CLI, в контексте текущего проекта.
- `gitlab-ci-local` — локальный прогон, нужен Docker (и Node.js для установки): `gitlab-ci-local --list` (какие job попадут в пайплайн), `gitlab-ci-local --preview` (итоговый YAML после include/extends), `gitlab-ci-local <job>` (запуск job).

CI Lint API и `glab` требуют токен GitLab. Модель не вводит и не запрашивает токен в чате. Попросите пользователя выполнить `glab auth login` или задать токен в переменной окружения сам, затем запускайте команду. Пример с готовой переменной:

```bash
jq -n --rawfile c .gitlab-ci.yml '{content: $c, dry_run: true}' \
  | curl -sS --header "PRIVATE-TOKEN: $GITLAB_TOKEN" --header "Content-Type: application/json" \
    --data @- "https://gitlab.example.com/api/v4/projects/<id>/ci/lint"
```

`include:local` в CI Lint берётся из репозитория на сервере, а не из рабочей копии. Новые include-файлы сначала запушьте в ветку или проверяйте через `gitlab-ci-local --preview`.

Порядок гейтов:

1. `yamllint` — YAML парсится. Ошибка — стоп, исправить.
2. `check-jsonschema` — ключи и типы значений.
3. CI Lint API / `glab ci lint` (если пользователь дал доступ) — итоговая конфигурация, include, rules.
4. Ручная проверка связей и разделы «Безопасность» и «Чек-лист ревью». Все critical и high — исправить до сдачи.
5. По желанию: `gitlab-ci-local --list` и прогон отдельных job.

Если инструментов нет, проверьте вручную:

- Каждый `stage:` job есть в `stages` (или это `.pre`/`.post`). Без `stages` доступны только `build`, `test`, `deploy`.
- Каждый job (без точки в имени) содержит `script`, `trigger` или получает их через `extends`.
- `needs`, `dependencies`, `extends`, `!reference`, `on_stop` ссылаются на существующие job; циклов нет. Глубина `extends` — до 11 уровней, `needs` у job — до 50.
- Job из `needs` попадает в тот же пайплайн при тех же условиях; иначе `needs: [{job: x, optional: true}]`.
- `rules` не дают пустой пайплайн: в MR-пайплайне и в пайплайне `main` есть хотя бы один job.
- В одном job нет `rules` вместе с `only`/`except`.
- Имена job не совпадают с глобальными ключами (`image`, `services`, `stages`, `variables`, `cache`, `include`, `default`, `workflow`, `before_script`, `after_script`).
- `when` — одно из `on_success`, `on_failure`, `always`, `manual`, `delayed`, `never`. Строки с `: `, `#`, `{`, `*` в `script` взяты в кавычки.
- Все переменные из `script` либо предопределены, либо объявлены в YAML, либо перечислены пользователю как CI/CD variables.

## Частые ошибки

| Симптом | Причина | Исправление |
|---|---|---|
| `chosen stage X does not exist` | stage job не указан в `stages` | Добавить stage в `stages` или исправить опечатку. |
| `config should implement a script: or a trigger: keyword` (в новых версиях в тексте есть и `run:`) | Шаблон без точки в имени или job без `script` | Скрытым шаблонам — префикс `.`; job — добавить `script`. |
| `job needs 'X', but 'X' does not exist in the pipeline` | `rules` исключили job из `needs` | Согласовать `rules` или `needs: [{job: X, optional: true}]`. |
| На каждый push два пайплайна (branch и MR) | Нет `workflow:rules` с `$CI_OPEN_MERGE_REQUESTS` | Добавить `workflow:rules` из базового шаблона. |
| Пайплайн не создаётся совсем | `workflow:rules` или `rules` всех job дали `never` | Проверить условия в CI Lint с `dry_run`; добавить нужный `if`. |
| `config key may not be used with rules: only` | `rules` и `only`/`except` в одном job (часто через `extends`) | Перевести на `rules` весь job и его шаблоны. |
| `rules:changes` срабатывает всегда | Новая ветка, тег или расписание — нет базы для сравнения | Сравнивать в MR-пайплайне или задать `changes:compare_to`. |
| Кеш не восстанавливается | Путь вне `$CI_PROJECT_DIR`, ключ меняется каждый раз, разные runner'ы без общего кеша | Путь внутри проекта, `key: files:`, распределённый кеш (S3/GCS) у runner'ов. |
| Нет файлов сборки в следующем job | Результат положен в кеш, не в артефакты; `artifacts: false` в `needs`; артефакты истекли | Передавать результат через `artifacts:paths`; проверить `needs` и `expire_in`. |
| Protected-переменная пустая | Пайплайн идёт на незащищённой ветке или в MR из форка | Деплой только с protected ref; для MR — не использовать prod-секреты. |
| Переменная не сохраняется как masked | Значение короче 8 символов, многострочное или с недопустимыми символами | Base64-кодировать значение или использовать File-переменную без вывода в лог. |
| Job висит в `pending` | Нет активного runner'а с нужными `tags` | Исправить `tags` или зарегистрировать runner. |
| `Cannot connect to the Docker daemon at tcp://docker:2375` | Runner без `privileged`, рассинхрон TLS | `privileged = true` на runner'е, `DOCKER_TLS_CERTDIR: "/certs"`, одинаковые версии `docker` и `docker:*-dind`. |
| `mapping values are not allowed here` в `script` | Строка с `: ` воспринята как ключ | Взять строку в одинарные кавычки или вынести в скрипт. |
| Пайплайн в статусе `blocked` | Manual-job в `rules` по умолчанию с `allow_failure: false` | Так задумано для prod-гейта; для необязательных manual-job — `allow_failure: true`. |
| `Project not found or access denied` в include | Нет доступа к проекту или неверный `ref`/`file` | Проверить путь, `ref`, права пользователя, запускающего пайплайн. |
| Downstream упал, а upstream зелёный | `trigger` без `strategy: depend` | Добавить `strategy: depend`. |
| Job SAST/Secret Detection не появляются | Нет stage `test` или `rules` шаблона не совпали с `workflow:rules` | Добавить stage `test`; проверить список job в CI Lint. |
| Job падает по timeout раньше указанного | Лимит runner'а (maximum job timeout) меньше `timeout` job | Поднять лимит runner'а или уменьшить работу job. |
| `!reference` ломает внешний валидатор | Инструмент не знает тег | `check-jsonschema --data-transform gitlab-ci`; финально — CI Lint. |

## Чек-лист ревью

- [critical] В YAML, `inputs` и скриптах нет секретов; все секреты — CI/CD variables или `secrets:`. `include:remote` только по HTTPS.
- [critical] Файл проходит `yamllint` и схему; CI Lint без ошибок (если доступен).
- [high] Есть `workflow:rules`; нет дублей MR + branch.
- [high] Prod-деплой: protected branch/tag в `rules`, `when: manual`, protected environment, `resource_group`.
- [high] Нет `curl | bash`, `eval $VAR`, `set -x`/`env` в job с секретами, `docker login -p`.
- [high] Секретные переменные помечены `protected` и `masked` (в отчёте пользователю).
- [high] Облачный доступ через `id_tokens`, не статичные ключи.
- [high] Артефакты с явными путями, без `.env` и ключей.
- [high] `needs`, `dependencies`, `extends`, `on_stop` ссылаются на существующие job; циклов нет.
- [medium] Все образы с конкретным тегом; `include:project` и компоненты закреплены тегом или SHA.
- [medium] Только `rules`, нет `only`/`except`. `timeout` на каждом job; `retry` только на инфраструктурные сбои.
- [medium] Кеш с `key: files:`, `policy: pull` у читающих job; `artifacts:expire_in` у каждого job с артефактами.
- [medium] DinD только на выделенных runner'ах; рассмотрен rootless-вариант.
- [medium] `CI_JOB_TOKEN` allowlist включён; downstream-проекты добавлены явно.
- [low] DAG через `needs` (независимые job — `needs: []`); `interruptible: true` у lint/test/build и `auto_cancel` в `workflow`.
- [low] Общие настройки в `default:`, повторы через `extends`/`!reference`; имена job в kebab-case, окружения в нижнем регистре.
- [low] Review apps с `on_stop` и `auto_stop_in`; отчёты `junit`/`coverage_report` и нужные security-шаблоны подключены.
