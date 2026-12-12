# Jenkins

Файлы: `Jenkinsfile` в корне репозитория, shared library (`vars/*.groovy` — глобальные шаги, `src/**/*.groovy` — классы, `resources/` — файлы для `libraryResource`).
Здесь: как писать declarative и scripted pipeline, шаблон, паттерны, правила безопасности, проверка, частые ошибки и чек-лист ревью.

## Генерация

Порядок:

1. Выясни контекст. Тип job (multibranch или обычный Pipeline), метки агентов, есть ли Docker и Kubernetes, ID учётных данных в Jenkins, имя и версия shared library. Чего нет — спроси или оставь заглушку с комментарием `// TODO`.
2. Выбери стиль. По умолчанию — declarative (`pipeline { ... }`). Scripted (`node { ... }`) — только если нужна логика, которой нет в declarative: стадии, которые строятся во время сборки, сложные циклы, нестандартная обработка ошибок. Небольшую логику внутри declarative клади в `script { }`. Большую — в шаг shared library.
3. Собери скелет в порядке секций: `agent` → `options` → `parameters` → `environment` → `triggers` → `stages` → `post`.
4. Добавь обязательные стандарты (ниже).
5. Проверь результат по разделу «Проверка» и отчитайся: что сгенерировано, какие ID учётных данных и метки агентов надо создать или заменить.

Обязательные стандарты:

- `options { timeout(...); buildDiscarder(logRotator(...)); disableConcurrentBuilds(); timestamps() }`. Таймаут на уровне pipeline считает и ожидание `input`. Для PR-сборок удобно `disableConcurrentBuilds(abortPrevious: true)`.
- Тяжёлые шаги — на агенте уровня stage: `agent { docker { ... } }`, `agent { kubernetes { ... } }` или `agent { label '...' }`. На уровне pipeline — `agent none`. `agent any` не используй: он может занять executor на controller.
- Секреты — только через `credentials()` в `environment` или `withCredentials`. В shell секрет передаётся как переменная окружения в строке с одинарными кавычками.
- `post`: `always` — отчёты тестов, `failure` — уведомление, `cleanup` — `cleanWs()` (плагин Workspace Cleanup) или встроенный `deleteDir()`.
- Ветки и PR — через `when { branch ...; changeRequest() }` с `beforeAgent true`, чтобы не брать агент зря.
- Одобрение prod — `input` в отдельном stage с `agent none`, `submitter` и `timeout`. Иначе сборка держит executor, пока ждёт человека.
- Независимые проверки — `parallel` с `failFast true` или `options { parallelsAlwaysFailFast() }`. Комбинации ОС/версий — `matrix`.
- Файлы между агентами — `stash`/`unstash` (только небольшие наборы, до десятков МБ). Большие артефакты — во внешнее хранилище или реестр.
- Shared library — с закреплённой версией: `@Library('ci-lib@v1.2.3') _`. Не ветка `main`, не версия по умолчанию.
- Образы контейнеров — с явным тегом версии, для prod — с digest `@sha256:...`. Не `latest`.
- Многострочные команды — один `sh '''...'''`, а не десяток мелких `sh`.

## Базовый шаблон

Multibranch pipeline, Node.js-приложение, Docker-образ, деплой через скрипт `deploy/deploy.sh`. ID учётных данных и метки — примеры, их надо заменить.

```groovy
@Library('ci-lib@v1.4.0') _              // закреплённая версия; убрать, если библиотека не нужна

pipeline {
    agent none                            // executor берут только stage, которым он нужен

    options {
        timeout(time: 2, unit: 'HOURS')   // общий предел, включая ожидание input
        buildDiscarder(logRotator(numToKeepStr: '30', artifactNumToKeepStr: '10'))
        disableConcurrentBuilds()
        timestamps()
        skipDefaultCheckout(true)         // код забираем один раз в stage Checkout
        parallelsAlwaysFailFast()
    }

    environment {
        REGISTRY = 'registry.example.com'
        IMAGE    = 'registry.example.com/team/app'
    }

    stages {
        stage('Checkout') {
            agent { label 'linux' }
            steps {
                checkout scm
                script {
                    env.IMAGE_TAG = sh(script: 'git rev-parse --short=12 HEAD', returnStdout: true).trim()
                }
                stash name: 'src'         // .git исключается шаблонами по умолчанию
            }
            post { cleanup { cleanWs() } }
        }

        stage('Verify') {
            parallel {
                stage('Lint') {
                    agent { docker { image 'node:22-alpine'; label 'docker' } }
                    steps {
                        unstash 'src'
                        sh 'npm ci --cache .npm-cache && npm run lint'
                    }
                    post { cleanup { cleanWs() } }
                }
                stage('Unit tests') {
                    agent { docker { image 'node:22-alpine'; label 'docker' } }
                    steps {
                        unstash 'src'
                        sh 'npm ci --cache .npm-cache && npm test -- --ci'
                    }
                    post {
                        always  { junit testResults: 'reports/junit/*.xml', allowEmptyResults: false }
                        cleanup { cleanWs() }
                    }
                }
            }
        }

        stage('Build image') {
            agent { label 'docker' }
            steps {
                unstash 'src'
                withCredentials([usernamePassword(credentialsId: 'registry-creds',
                                                  usernameVariable: 'REG_USER',
                                                  passwordVariable: 'REG_PASS')]) {
                    sh '''
                        echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin "$REGISTRY"
                        docker build --pull -t "$IMAGE:$IMAGE_TAG" .
                        docker push "$IMAGE:$IMAGE_TAG"
                    '''
                }
            }
            post {
                always  { sh 'docker logout "$REGISTRY" || true' }
                cleanup { cleanWs() }
            }
        }

        stage('Deploy staging') {
            when { branch 'main'; beforeAgent true }
            agent { label 'deploy' }
            steps {
                unstash 'src'
                withCredentials([file(credentialsId: 'kubeconfig-staging', variable: 'KUBECONFIG')]) {
                    sh './deploy/deploy.sh staging "$IMAGE:$IMAGE_TAG"'
                }
            }
            post { cleanup { cleanWs() } }
        }

        stage('Approve prod') {
            when { branch 'main'; beforeInput true }
            agent none                    // ожидание не держит executor
            options { timeout(time: 30, unit: 'MINUTES') }
            input {
                message 'Выкатить в production?'
                ok 'Deploy'
                submitter 'release-managers'
                submitterParameter 'APPROVER'
            }
            steps { echo "Одобрил: ${env.APPROVER}" }
        }

        stage('Deploy prod') {
            when { branch 'main'; beforeAgent true }
            agent { label 'deploy' }
            steps {
                unstash 'src'
                withCredentials([file(credentialsId: 'kubeconfig-prod', variable: 'KUBECONFIG')]) {
                    sh './deploy/deploy.sh prod "$IMAGE:$IMAGE_TAG"'
                }
            }
            post { cleanup { cleanWs() } }
        }
    }

    post {
        // агента здесь нет (agent none): только шаги без workspace
        always  { echo "Результат: ${currentBuild.currentResult}" }
        failure { echo "Сборка упала: ${env.BUILD_URL}" }  // сюда slackSend или mail, если плагин есть
    }
}
```

Что важно в шаблоне: `env.IMAGE_TAG` задаётся в `script` и виден в следующих stage. Его нельзя объявлять в `environment {}`, иначе присваивание не сработает. `node:22-alpine` в prod закрепи digest.

## Паттерны

Matrix с исключениями. Значения осей доступны как переменные окружения:

```groovy
stage('Test matrix') {
    matrix {
        axes {
            axis { name 'PLATFORM'; values 'linux-amd64', 'linux-arm64' }
            axis { name 'JDK';      values '17', '21' }
        }
        excludes {
            exclude {
                axis { name 'PLATFORM'; values 'linux-arm64' }
                axis { name 'JDK';      values '17' }
            }
        }
        agent { label "${PLATFORM}" }
        stages {
            stage('Test') {
                steps { sh './gradlew test -PjavaVersion="$JDK"' }
            }
        }
    }
}
```

Docker agent (плагин Docker Pipeline). `args` — дополнительные флаги `docker run`:

```groovy
agent {
    docker {
        image 'maven:3.9-eclipse-temurin-21'
        label 'docker'
        args  '-v $HOME/.m2:/root/.m2'
    }
}
```

Kubernetes agent (плагин Kubernetes). Pod описывается YAML, шаги идут в `defaultContainer`:

```groovy
agent {
    kubernetes {
        defaultContainer 'maven'
        yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: maven
    image: maven:3.9-eclipse-temurin-21
    command: ["sleep"]
    args: ["infinity"]
    resources:
      requests: { cpu: "500m", memory: "1Gi" }
      limits:   { memory: "2Gi" }
'''
    }
}
```

Другой контейнер пода — `container('kubectl') { sh '...' }`. Длинный YAML вынеси в файл: `kubernetes { yamlFile 'ci/pod.yaml' }`.

`withCredentials` для разных типов (плагин Credentials Binding):

```groovy
withCredentials([usernamePassword(credentialsId: 'nexus', usernameVariable: 'NX_USER', passwordVariable: 'NX_PASS')]) {
    sh 'curl -fsS -u "$NX_USER:$NX_PASS" -T app.jar "$NEXUS_URL/repo/app.jar"'
}
withCredentials([file(credentialsId: 'gcp-sa-json', variable: 'GOOGLE_APPLICATION_CREDENTIALS')]) {
    sh 'gcloud auth activate-service-account --key-file="$GOOGLE_APPLICATION_CREDENTIALS"'
}
withCredentials([sshUserPrivateKey(credentialsId: 'deploy-ssh', keyFileVariable: 'SSH_KEY', usernameVariable: 'SSH_USER')]) {
    sh 'ssh -i "$SSH_KEY" -o StrictHostKeyChecking=yes "$SSH_USER@app.example.com" ./restart.sh'
}
```

Secret text — `string(credentialsId: '...', variable: 'API_TOKEN')`. `credentials()` в `environment`: для username/password создаёт `X`, `X_USR`, `X_PSW`; для secret text и secret file — только `X`.

Отчёты тестов и артефакты:

```groovy
post {
    always  { junit testResults: '**/target/surefire-reports/*.xml', allowEmptyResults: true }
    success { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
}
```

`allowEmptyResults: true` ставь, только если тестов на этой ветке правда может не быть. Иначе пропавшие отчёты останутся незамеченными.

Условия `when`:

```groovy
when { branch 'main' }                                          // GLOB по умолчанию
when { branch pattern: 'release/\\d+\\.\\d+', comparator: 'REGEXP' }
when { changeRequest target: 'main' }                           // только PR в main
when { tag pattern: 'v*', comparator: 'GLOB' }
when { changeset 'services/api/**' }                            // изменения в этой папке
when { allOf { branch 'main'; not { changeRequest() } }; beforeAgent true }
when { expression { params.RUN_E2E } }
```

`branch`, `changeRequest`, `tag` работают только в multibranch job. В обычном Pipeline job используй `expression { env.GIT_BRANCH == 'origin/main' }`.

Retry и timeout вокруг нестабильных шагов. Таймаут внутри retry — на каждую попытку:

```groovy
retry(3) {
    timeout(time: 5, unit: 'MINUTES') {
        sh './scripts/integration-test.sh'
    }
}
// на уровне stage: options { retry(2); timeout(time: 20, unit: 'MINUTES') }
// повтор только при потере агента: retry(count: 2, conditions: [agent()]) { ... }
```

Не оборачивай в `retry` деплой и миграции, если они не идемпотентны.

Шаг shared library в `vars/`. Имя файла — имя шага в camelCase:

```groovy
// vars/dockerBuildPush.groovy
def call(Map cfg = [:]) {
    if (!cfg.image || !cfg.tag || !cfg.credentialsId) {
        error 'dockerBuildPush: нужны image, tag, credentialsId'
    }
    String registry = cfg.registry ?: cfg.image.tokenize('/')[0]
    withEnv(["IMAGE=${cfg.image}", "TAG=${cfg.tag}", "REGISTRY=${registry}"]) {
        withCredentials([usernamePassword(credentialsId: cfg.credentialsId,
                                          usernameVariable: 'REG_USER', passwordVariable: 'REG_PASS')]) {
            sh '''
                echo "$REG_PASS" | docker login -u "$REG_USER" --password-stdin "$REGISTRY"
                docker build -t "$IMAGE:$TAG" .
                docker push "$IMAGE:$TAG"
            '''
        }
    }
}
```

Вызов: `@Library('ci-lib@v1.2.3') _` и `dockerBuildPush(image: env.IMAGE, tag: env.IMAGE_TAG, credentialsId: 'registry-creds')`. Значения из Groovy передаются в shell через `withEnv`, а не интерполяцией. Классы в `src/` делай `implements Serializable` и передавай им `this` (script), чтобы вызывать шаги.

Scripted pipeline с динамическими стадиями:

```groovy
properties([
    buildDiscarder(logRotator(numToKeepStr: '30')),
    disableConcurrentBuilds()
])

node('linux') {
    try {
        stage('Checkout') {
            checkout scm
        }
        stage('Test services') {
            def services = sh(script: 'ls services', returnStdout: true).trim().split('\n')
            def branches = [:]
            for (svc in services) {
                def name = svc                     // копия для замыкания
                branches[name] = {
                    withEnv(["SVC=${name}"]) {
                        sh './gradlew ":services:$SVC:test"'
                    }
                }
            }
            branches.failFast = true
            timeout(time: 30, unit: 'MINUTES') {
                parallel branches
            }
        }
    } catch (err) {
        currentBuild.result = 'FAILURE'
        throw err                                  // не глотать ошибку
    } finally {
        junit testResults: '**/build/test-results/**/*.xml', allowEmptyResults: true
        cleanWs()
    }
}
```

## Безопасность

- **critical** — секрет в коде: пароль, токен, ключ в `Jenkinsfile`, `vars/`, `environment`, `-p password`, `Authorization: Bearer ...`. Перенести в Jenkins Credentials, подставлять через `credentials()` или `withCredentials`. Утёкший секрет — отозвать: он остался в истории git.
- **critical** — пользовательский ввод в `sh` без экранирования: `sh "git checkout ${params.BRANCH}"`, то же с именем ветки, заголовком PR, сообщением коммита. Это инъекция команд на агенте. Правильно: `choice` вместо `string`, проверка regex (`if (!(params.BRANCH ==~ /[\w.\/-]+/)) { error 'bad BRANCH' }`), передача через окружение и одинарные кавычки: `withEnv(["BR=${params.BRANCH}"]) { sh 'git checkout "$BR"' }`. Параметры и так доступны в shell как `$BRANCH`.
- **high** — интерполяция секрета в Groovy-строке: `sh "curl -u admin:${PASSWORD} ..."`. Groovy подставляет значение до запуска shell. Секрет попадает в аргументы процесса и в описание шага; Jenkins пишет предупреждение «A secret was passed to "sh" using Groovy String interpolation». Правильно: `sh 'curl -u "admin:$PASSWORD" ...'` — подставляет shell.
- **high** — `agent any` или сборка на controller. Код из репозитория получает доступ к файлам Jenkins. У built-in node должно быть 0 executors; в pipeline — явная метка или контейнер.
- **high** — непинованная shared library: `@Library('ci-lib') _`, `@Library('ci-lib@main') _`. Изменение в библиотеке сразу меняет все сборки. Global (trusted) library выполняется без sandbox: права на её репозиторий — только у администраторов. Закреплять тег или SHA.
- **high** — `@NonCPS` и script approval. Методы вне sandbox требуют одобрения администратора. Не одобрять сигнатуры вроде `java.lang.Runtime exec`, `groovy.lang.GroovyShell`, `jenkins.model.Jenkins getInstance`, доступ к файлам controller: это выполнение кода на controller. Вместо этого — шаги плагинов или `sh` на агенте. `@NonCPS` — только для чистых вычислений без шагов pipeline.
- **high** — `sh 'curl ... | bash'`, `wget -O- ... | sh`: выполнение непроверенного кода. Скачать в файл, сверить `sha256sum -c`, затем запустить. Лучше — готовый образ с нужным инструментом.
- **high** — PR из форков. Jenkinsfile из форка выполняется с доступом к агенту. В Branch Source настроить доверие (например, только пользователи с правами Write), секреты prod не давать PR-сборкам.
- **medium** — образы без версии: `image 'node'`, `:latest`. Сборка меняется без коммита. Явный тег, для prod — digest.
- **medium** — `input` без `submitter`. Одобрить деплой может любой с правом Build. Указать группу или пользователей; `submitterParameter` пишет, кто одобрил.
- **medium** — `set -x`, `env`, `printenv` в шагах с секретами. Jenkins маскирует только точное значение секрета; base64 или часть строки не маскируются.
- **low** — нет `buildDiscarder`. Логи с чувствительными данными хранятся бессрочно, диск заполняется.

## Проверка

Учётные данные Jenkins модель не вводит и не просит прислать в чат. Если для проверки нужен Jenkins, попроси пользователя задать `JENKINS_URL`, `JENKINS_USER`, `JENKINS_TOKEN` (API token) в своём окружении или выполнить команду самому.

Инструменты:

- Declarative linter по HTTP (проверяет только declarative, со знанием установленных плагинов):
  ```bash
  curl -fsS -X POST --user "$JENKINS_USER:$JENKINS_TOKEN" \
       -F "jenkinsfile=<Jenkinsfile" "$JENKINS_URL/pipeline-model-converter/validate"
  ```
  Успех — `Jenkinsfile successfully validated.` С API token отдельный CSRF crumb не нужен.
- Declarative linter через CLI:
  ```bash
  ssh -p "$JENKINS_SSH_PORT" "$JENKINS_USER@jenkins.example.com" declarative-linter < Jenkinsfile
  java -jar jenkins-cli.jar -s "$JENKINS_URL" -auth @"$HOME/.jenkins-cli-auth" declarative-linter < Jenkinsfile
  ```
  Для `ssh` нужен включённый SSH-порт Jenkins и публичный ключ в профиле пользователя.
- `npm-groovy-lint` — офлайн, работает без Jenkins, ловит синтаксис Groovy и стиль (CodeNarc). Нужны Node.js и Java.
  ```bash
  npm install -g npm-groovy-lint          # или: npx npm-groovy-lint ...
  npm-groovy-lint --failon error Jenkinsfile
  npm-groovy-lint --failon error vars/ src/
  ```
  Конфиг `.groovylintrc.json` с `"extends": "recommended-jenkinsfile"` убирает ложные срабатывания на DSL pipeline. Не применяй `--fix` молча: он переписывает файл.
- Jenkins Pipeline Unit (`com.lesfurets:jenkins-pipeline-unit`) — unit-тесты shared library на JUnit. Тест наследует `BasePipelineTest`, подменяет шаги через `helper.registerAllowedMethod('sh', [String], { ... })`, загружает `loadScript('vars/dockerBuildPush.groovy')` и проверяет стек вызовов. Запуск — `./gradlew test` или `mvn test` в репозитории библиотеки.
- Replay в UI. На странице сборки — Replay: правка `Jenkinsfile` и скриптов библиотеки без коммита, для отладки. Найденное исправление всё равно коммитить. Для declarative есть также «Restart from Stage».
- Справочник шагов конкретного Jenkins: `$JENKINS_URL/pipeline-syntax` (Snippet Generator), `/pipeline-syntax/globals`, `/directive-generator`. Там видно, какие шаги реально установлены.

Порядок гейтов:

1. Поиск секретов и опасных паттернов (grep или ручной просмотр по разделу «Безопасность»). Найден critical — дальше не идти, сначала исправить.
2. `npm-groovy-lint --failon error`.
3. Declarative linter, если есть доступ к Jenkins.
4. Pipeline Unit для изменённых шагов библиотеки.
5. Пробный запуск на feature-ветке или Replay. Только после зелёной сборки — merge.

Если инструменты недоступны, сообщи об этом в отчёте и пройди ручной чек-лист:

- скобки `{}`, `()`, `[]` и кавычки сбалансированы; `'''` и `"""` закрыты;
- файл начинается с `pipeline {` (или `@Library ... _`, затем `pipeline {`); вне `pipeline` нет блоков, кроме импортов, `@Library` и объявлений функций;
- есть `agent` на уровне pipeline или у каждого stage; есть `stages` хотя бы с одним `stage('Имя')`;
- каждый stage содержит ровно одно из: `steps`, `parallel`, `matrix`, `stages`;
- `environment`, `options`, `parameters`, `triggers`, `tools` стоят на уровне pipeline или stage, не внутри `steps`;
- Groovy-логика (`def`, `if`, циклы, присваивание `env.X`) в declarative — только внутри `script { }`;
- у `matrix` есть `axes` (у каждой `axis` — `name` и `values`) и `stages`;
- после `@Library(...)` стоит `_`, если нет `import`;
- каждый шаг существует и его плагин установлен: `docker` agent — Docker Pipeline, `kubernetes` — Kubernetes, `cleanWs` — Workspace Cleanup, `timestamps()` — Timestamper, `slackSend` — Slack Notification; при сомнении сверить с `/pipeline-syntax`;
- в `sh "..."` с двойными кавычками нет секретов и пользовательского ввода; shell-переменные в них экранированы `\$`;
- в `post` без агента нет шагов, которым нужен workspace.

## Частые ошибки

| Симптом | Причина | Исправление |
|---|---|---|
| `java.io.NotSerializableException: java.util.regex.Matcher` (или `LazyMap`, `JsonSlurper`) | Несериализуемый объект живёт в переменной между шагами pipeline | Вынести обработку в метод `@NonCPS` без шагов; для JSON — `readJSON` (Pipeline Utility Steps) или `JsonSlurperClassic` |
| `Method code too large` / `General error during class generation` | Jenkinsfile больше лимита JVM 64 КБ на метод | Логику — в shared library, длинные shell-скрипты — в файлы репозитория, лишние stage объединить |
| `RejectedAccessException: Scripts not permitted to use method ...` | Вызов метода вне sandbox | Заменить шагом плагина или `sh`; одобрять в Script Approval только безопасные сигнатуры |
| Сборка висит с `Waiting for next available executor`, пока ждёт `input` | `input` внутри stage с агентом или при агенте уровня pipeline | `agent none` на уровне pipeline и на stage одобрения; агенты — у рабочих stage |
| `script returned exit code 1` | Команда в `sh` вернула ненулевой код, stage упал | Исправить команду; если код ожидаем — `sh(script: '...', returnStatus: true)` и явная проверка |
| Ошибка в середине конвейера `a \| b` не роняет сборку | `sh` запускает `/bin/sh -xe`, без `pipefail` | Первой строкой `#!/bin/bash`, затем `set -euo pipefail` |
| `MissingPropertyException: No such property: HOME` | `$HOME` внутри `sh "..."` — Groovy ищет свою переменную | Одинарные кавычки или `\$HOME` |
| Предупреждение `A secret was passed to "sh" using Groovy String interpolation` | Секрет подставлен в `"..."` | `sh '... "$PASSWORD" ...'` |
| Условие `if (env.DEPLOY)` всегда истинно | `env.*` — всегда строка, `"false"` истинна в Groovy | Использовать `params.DEPLOY` (тип boolean) или `env.DEPLOY == 'true'` |
| `env.VERSION = '2.0'` не меняет значение | Переменная объявлена в `environment {}`, он имеет приоритет | Не объявлять её в `environment` или использовать `withEnv` |
| `No such DSL method 'cleanWs'` (или другой шаг) | Плагин не установлен или опечатка | Сверить с `/pipeline-syntax`; поставить плагин или заменить (`deleteDir()`) |
| `Invalid agent type "docker" specified` | Нет плагина Docker Pipeline | Установить плагин или использовать `label` / `kubernetes` |
| `Expected a step` / `Not a valid section definition` | Groovy-код в declarative вне `script {}` или секция не на своём месте | Обернуть в `script { }`; проверить порядок секций |
| Stage с `when { branch 'main' }` всегда пропускается | Job не multibranch, `BRANCH_NAME` не задан | Multibranch job или `expression { env.GIT_BRANCH == 'origin/main' }` |
| `No such saved stash 'src'` | `stash` не выполнился, другое имя или stash из другой сборки | Проверить порядок stage и имя; stash живёт только в пределах одной сборки |
| В `parallel` все ветки работают с последним элементом цикла | Замыкание захватило переменную цикла | Локальная копия `def name = svc` внутри цикла |
| `npm ERR! EACCES: permission denied, mkdir '/.npm'` в docker agent | Контейнер запущен с UID пользователя Jenkins, `HOME=/` | `npm ci --cache .npm-cache` или `environment { HOME = "${env.WORKSPACE}" }` в stage |
| `Library ci-lib expected to contain at least one of src or vars directories` / версия не найдена | Тег не существует или репозиторий библиотеки не той структуры | Проверить тег и структуру; в настройках библиотеки разрешить смену версии |
| Пустой вывод или лишний перевод строки из `sh(returnStdout: true)` | Вывод содержит `\n` в конце | Всегда `.trim()` |

## Чек-лист ревью

- **critical** — в коде нет паролей, токенов, ключей; всё через `credentials()` / `withCredentials`.
- **critical** — параметры и данные из SCM (ветка, тег, заголовок PR) не попадают в `sh "..."` интерполяцией.
- **high** — секреты не интерполируются в Groovy-строки с двойными кавычками.
- **high** — нет `agent any` и сборок на controller; тяжёлые stage — на docker/kubernetes/label-агентах.
- **high** — shared library закреплена тегом или SHA; образы — тегом, prod — digest.
- **high** — нет `curl | bash` и запуска скачанного кода без проверки контрольной суммы.
- **high** — нет новых одобрений опасных сигнатур в Script Approval; `@NonCPS` без шагов pipeline.
- **high** — prod-деплой: `when` на нужную ветку, `input` с `submitter`, stage одобрения без агента, таймаут на ожидание.
- **medium** — `options` содержит `timeout`, `buildDiscarder`, `disableConcurrentBuilds`, `timestamps`.
- **medium** — `post` есть: `always` (отчёты), `failure` (уведомление), `cleanup` (очистка workspace).
- **medium** — `parallel` и `matrix` падают быстро (`failFast true` или `parallelsAlwaysFailFast()`).
- **medium** — нестабильные внешние вызовы в `retry` + `timeout`; деплой и миграции не повторяются автоматически.
- **medium** — `when` использует `beforeAgent true`, чтобы не брать агент зря.
- **medium** — все шаги существуют в установленных плагинах; declarative linter или `npm-groovy-lint` прошли.
- **low** — `junit` и `archiveArtifacts` (с `fingerprint: true`) публикуют результаты; `stash` только для небольших файлов.
- **low** — имена stage понятные; повторяющаяся логика вынесена в `vars/`; длинные скрипты — в файлах репозитория.
- **low** — Groovy-логика в declarative — минимальная и внутри `script {}`; scripted — только с обоснованием.
