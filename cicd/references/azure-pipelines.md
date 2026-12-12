# Azure Pipelines

Файлы: корневой `azure-pipelines.yml` (иногда `.azure-pipelines/*.yml`) и шаблоны `templates/*.yml` в том же или отдельном репозитории.
Справочник покрывает YAML-пайплайны Azure DevOps: генерацию, паттерны, безопасность, проверку и ревью. Classic/Release-пайплайны из UI не покрывает.

## Генерация

Порядок шагов:
1. Собрать вводные: стек и менеджер пакетов, команды build/test/lint, цель деплоя (App Service, контейнеры, AKS, VM), цепочку окружений, имена service connections и variable groups, нужны ли шаблоны. Чего нет — принять безопасное значение по умолчанию и явно назвать допущение в отчёте.
2. Выбрать форму: один job для простого CI; `stages` для CI/CD; `extends` + шаблоны, если в организации есть обязательный шаблон.
3. Написать YAML по стандартам ниже.
4. Прогнать гейты из раздела «Проверка». Исправить и повторить.
5. В отчёте перечислить, что пользователь настраивает руками в UI: service connections, variable groups, environments с approvals/checks, branch policy для PR.

Иерархия: `stages` → `jobs` → `steps`. Если stage один, `stages:` можно опустить и писать `jobs:` на верхнем уровне; если job один — сразу `steps:`. Смешивать уровни нельзя: на верхнем уровне только один из `stages`/`jobs`/`steps` (или `extends`). Виды job: `job` (обычный), `deployment` (деплой в `environment`, обязательны `environment` и `strategy`), `template`.

Обязательные стандарты:
- **Триггеры.** `trigger` и `pr` с явными `branches.include` и `paths`. Без `trigger` CI срабатывает на push в любую ветку. Для шаблонных репозиториев и ручных пайплайнов — `trigger: none`. `batch: true` для частых push в `main`. Ключ `pr` работает только для GitHub и Bitbucket; для Azure Repos проверка PR включается через branch policy (Build validation), `pr` там игнорируется.
- **Образ агента.** `vmImage: ubuntu-24.04` (или `windows-2022`, `macOS-15`), не `ubuntu-latest`. Компромисс: метка с версией защищает от внезапного перехода на новую ОС, но не от еженедельного обновления софта в образе. Метки устаревают, их надо поднимать раз в 1–2 года. Полная воспроизводимость — только container job с образом по digest или self-hosted агенты.
- **Версии задач.** Всегда `Task@N`: `Cache@2`, `Docker@2`, `AzureCLI@2`. Версия `@0` допустима, только если у задачи нет другой мажорной версии (`NodeTool@0`, `UsePythonVersion@0`). Задачу без `@N` считать ошибкой: версия не закреплена, валидаторы её отклоняют.
- **Таймауты.** `timeoutInMinutes` на каждом job, обязательно на deployment jobs. По умолчанию 60 минут, у публичных проектов больше; зависший job съедает параллельный слот.
- **Кэш.** `Cache@2` для npm, pip, NuGet, Maven, Go. Ключ — от lock-файла и `$(Agent.OS)`.
- **Деплой.** Только `deployment` job с `environment`. Approvals, branch control, business hours, exclusive lock и required template настраиваются на environment в UI — YAML их не задаёт и не может обойти.
- **Секреты.** Variable groups, группа, связанная с Key Vault, или задача `AzureKeyVault@2`. В YAML секретов нет.
- **Service connections.** Azure Resource Manager с workload identity federation (без секрета клиента), отдельная connection на окружение, scope — resource group, а не подписка. В YAML — только имя connection, не GUID.
- **Порядок и условия.** Явный `dependsOn` везде, где порядок важен или есть параллель. `condition` всегда через `and(succeeded(), ...)`, кроме шагов очистки и публикации отчётов.
- **Шаблоны.** Повторяющиеся шаги — в step/job/stage templates. `parameters` всегда с `type` (`string`, `number`, `boolean`, `object`, `step`, `stepList`, `job`, `jobList`, `deployment`, `deploymentList`, `stage`, `stageList`) и `values`, если набор допустимых значений известен. Шаблоны из другого репозитория — с `ref` на тег.
- **Прочее.** `displayName` у stages, jobs и значимых steps. `checkout` с `fetchDepth: 1`, если не нужна история. Тег образа для деплоя неизменяемый: `$(Build.BuildId)` или SHA коммита, не `latest`. Отчёты тестов — `PublishTestResults@2` с `condition: succeededOrFailed()`.

Три синтаксиса переменных:

| Синтаксис | Когда вычисляется | Где использовать |
|---|---|---|
| `${{ variables.x }}`, `${{ parameters.x }}` | при компиляции, до запуска | `${{ if }}`, `${{ each }}`, шаблоны, значения ключей. Видит только переменные из YAML и предопределённые, доступные в шаблонах |
| `$[ variables.x ]`, `$[ dependencies... ]` | в рантайме, до начала job/stage | только как целое значение в `variables:`. `condition` и так вычисляется в рантайме, `$[ ]` там не нужен |
| `$(x)` | в рантайме, перед запуском задачи | inputs задач, `script`, `displayName`. Неизвестная переменная остаётся строкой `$(x)` |

## Базовый шаблон

Node.js-приложение в Azure App Service: Build+Test → артефакт → Dev → Prod.

```yaml
trigger:
  batch: true
  branches:
    include: [main, 'release/*']
  paths:
    exclude: ['docs/*', '**/*.md']
pr:                                     # GitHub/Bitbucket; для Azure Repos — branch policy
  branches:
    include: [main]
variables:
  - group: webapp-common                # несекретные общие настройки
  - name: nodeVersion
    value: '22.x'
  - name: npmCache
    value: $(Pipeline.Workspace)/.npm
pool:
  vmImage: ubuntu-24.04
stages:
  - stage: Build
    displayName: Build and test
    jobs:
      - job: BuildTest
        displayName: Lint, test, package
        timeoutInMinutes: 20
        steps:
          - checkout: self
            fetchDepth: 1
          - task: NodeTool@0
            inputs:
              versionSpec: $(nodeVersion)
          - task: Cache@2
            inputs:
              key: 'npm | "$(Agent.OS)" | package-lock.json'
              restoreKeys: |
                npm | "$(Agent.OS)"
              path: $(npmCache)
          - script: npm ci --cache $(npmCache)
            displayName: Install dependencies
          - script: npm run lint && npm run test:ci   # test:ci пишет junit.xml
            displayName: Lint and unit tests
          - task: PublishTestResults@2
            displayName: Publish test results
            condition: succeededOrFailed()
            inputs:
              testResultsFormat: JUnit
              testResultsFiles: '**/junit.xml'
              failTaskOnFailedTests: true
          - script: npm run build && npm prune --omit=dev
            displayName: Build
          - task: ArchiveFiles@2
            displayName: Zip package
            inputs:
              rootFolderOrFile: $(System.DefaultWorkingDirectory)
              includeRootFolder: false
              archiveType: zip
              archiveFile: $(Build.ArtifactStagingDirectory)/app-$(Build.BuildId).zip
          - task: PublishPipelineArtifact@1
            displayName: Publish artifact
            inputs:
              targetPath: $(Build.ArtifactStagingDirectory)
              artifact: webapp
  - stage: DeployDev
    displayName: Deploy to dev
    dependsOn: Build
    condition: and(succeeded(), ne(variables['Build.Reason'], 'PullRequest'))
    variables:
      - group: webapp-dev               # webAppName для dev
    jobs:
      - deployment: DeployWeb
        environment: webapp-dev
        timeoutInMinutes: 30
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: webapp
                - task: AzureWebApp@1
                  displayName: Deploy to App Service
                  inputs:
                    azureSubscription: sc-webapp-dev   # ARM, workload identity federation
                    appType: webAppLinux
                    appName: $(webAppName)
                    package: $(Pipeline.Workspace)/webapp/app-$(Build.BuildId).zip
  - stage: DeployProd
    displayName: Deploy to prod
    dependsOn: DeployDev
    condition: and(succeeded(), eq(variables['Build.SourceBranch'], 'refs/heads/main'))
    variables:
      - group: webapp-prod              # связана с Key Vault
    jobs:
      - deployment: DeployWeb
        environment: webapp-prod        # approvals + branch control на environment
        timeoutInMinutes: 30
        strategy:
          runOnce:
            deploy:
              steps:
                - download: current
                  artifact: webapp
                - task: AzureWebApp@1
                  displayName: Deploy to App Service
                  inputs:
                    azureSubscription: sc-webapp-prod
                    appType: webAppLinux
                    appName: $(webAppName)
                    package: $(Pipeline.Workspace)/webapp/app-$(Build.BuildId).zip
                - script: curl -fsS --retry 5 --retry-delay 10 "https://$(webAppName).azurewebsites.net/health"
                  displayName: Smoke test
            on:
              failure:
                steps:
                  - script: echo "##vso[task.logissue type=error]Prod deploy failed, run $(Build.BuildId)"
                    displayName: Report failure
```

Что настроить в UI: environments `webapp-dev`/`webapp-prod` (на prod — Approvals и Branch control на `refs/heads/main`), variable groups, service connections `sc-webapp-dev`/`sc-webapp-prod` с доступом только к этому пайплайну.

## Паттерны

Matrix — параллельные варианты одного job:
```yaml
jobs:
  - job: Test
    timeoutInMinutes: 30
    strategy:
      maxParallel: 3
      matrix:
        linux_node22: { imageName: ubuntu-24.04, nodeVersion: '22.x' }
        windows_node24: { imageName: windows-2022, nodeVersion: '24.x' }
    pool:
      vmImage: $(imageName)
    steps:
      - task: NodeTool@0
        inputs:
          versionSpec: $(nodeVersion)
      - script: npm ci && npm test
```

`Cache@2` для npm, pip, NuGet. Кэшируется каталог менеджера пакетов, не `node_modules`:
```yaml
variables:
  PIP_CACHE_DIR: $(Pipeline.Workspace)/.pip
  NUGET_PACKAGES: $(Pipeline.Workspace)/.nuget/packages   # нужен packages.lock.json
steps:
  - task: Cache@2
    inputs:
      key: 'npm | "$(Agent.OS)" | package-lock.json'
      path: $(Pipeline.Workspace)/.npm                     # и npm ci --cache с тем же путём
  - task: Cache@2
    inputs:
      key: 'pip | "$(Agent.OS)" | requirements.txt'
      path: $(PIP_CACHE_DIR)
  - task: Cache@2
    inputs:
      key: 'nuget | "$(Agent.OS)" | **/packages.lock.json,!**/bin/**,!**/obj/**'
      path: $(NUGET_PACKAGES)
```

`Docker@2`: `build` и `push` раздельно, потому что `buildAndPush` игнорирует `arguments`:
```yaml
- task: Docker@2
  inputs:
    command: build
    containerRegistry: sc-acr            # service connection к реестру
    repository: shop/api
    Dockerfile: src/Api/Dockerfile
    buildContext: .
    arguments: --build-arg APP_VERSION=$(Build.BuildNumber)
    tags: $(Build.BuildId)
- task: Docker@2
  inputs:
    command: push
    containerRegistry: sc-acr
    repository: shop/api
    tags: $(Build.BuildId)
```

Стратегии deployment job: `runOnce` (базовый шаблон), `rolling` (environment с ресурсами VirtualMachine), `canary` (Kubernetes). Хуки: `preDeploy`, `deploy`, `routeTraffic`, `postRouteTraffic`, `on.failure`, `on.success`. Хука `postDeploy` нет. Deployment job не делает `checkout` сам, но автоматически скачивает артефакты текущего запуска (отключается `- download: none`).
```yaml
- deployment: DeployVMs                  # rolling: по 2 VM за раз
  environment:
    name: web-prod
    resourceType: VirtualMachine
    tags: web
  strategy:
    rolling:
      maxParallel: 2
      deploy:
        steps:
          - script: ./scripts/deploy.sh
      routeTraffic:
        steps:
          - script: ./scripts/enable-and-check.sh
      on:
        failure:
          steps:
            - script: ./scripts/rollback.sh
```

Kubernetes через `KubernetesManifest@1`, canary с promote/reject:
```yaml
- deployment: CanaryApi
  environment: aks-prod.shop             # environment.ресурс (namespace)
  timeoutInMinutes: 30
  strategy:
    canary:
      increments: [25]
      deploy:
        steps:
          - checkout: self
          - task: KubernetesManifest@1
            inputs:
              action: deploy
              connectionType: kubernetesServiceConnection
              kubernetesServiceConnection: sc-aks-prod
              namespace: shop
              strategy: canary
              percentage: $(strategy.increment)
              manifests: k8s/deployment.yml
              containers: myacr.azurecr.io/shop/api:$(Build.BuildId)
      on:
        failure:
          steps:
            - task: KubernetesManifest@1
              inputs:
                action: reject
                kubernetesServiceConnection: sc-aks-prod
                namespace: shop
                strategy: canary
                manifests: k8s/deployment.yml
        success:
          steps:
            - task: KubernetesManifest@1
              inputs:
                action: promote
                kubernetesServiceConnection: sc-aks-prod
                namespace: shop
                strategy: canary
                manifests: k8s/deployment.yml
                containers: myacr.azurecr.io/shop/api:$(Build.BuildId)
```
Для обычного деплоя без canary — тот же `action: deploy` в `runOnce` без `strategy` и `percentage`. Задача сама ждёт rollout.

Stage template с типизированными параметрами и `${{ each }}` (`templates/deploy-stages.yml`):
```yaml
parameters:
  - name: environments
    type: object
    default:
      - { name: dev, serviceConnection: sc-webapp-dev }
      - { name: prod, serviceConnection: sc-webapp-prod }
  - name: region
    type: string
    default: westeurope
    values: [westeurope, northeurope]
  - name: dependsOn
    type: object
    default: []
stages:
  - ${{ each env in parameters.environments }}:
      - stage: Deploy_${{ env.name }}
        ${{ if gt(length(parameters.dependsOn), 0) }}:   # пустой [] сделал бы stage параллельным
          dependsOn: ${{ parameters.dependsOn }}
        jobs:
          - deployment: Deploy
            environment: webapp-${{ env.name }}
            timeoutInMinutes: 30
            strategy:
              runOnce:
                deploy:
                  steps:
                    - task: AzureCLI@2
                      inputs:
                        azureSubscription: ${{ env.serviceConnection }}
                        scriptType: bash
                        scriptLocation: inlineScript
                        inlineScript: ./scripts/deploy.sh ${{ env.name }} ${{ parameters.region }}
```
Вызов: `- template: templates/deploy-stages.yml` внутри `stages:` с блоком `parameters:`. Stages из `each` без `dependsOn` идут последовательно по порядку списка.

`resources` и `extends` с обязательным шаблоном. Шаблон задаёт каркас, пайплайн передаёт только параметры. На environment и service connection ставится check «Required template»: без `extends` нужного шаблона запуск не получит к ним доступ.
```yaml
resources:
  repositories:
    - repository: templates              # шаблоны, закреплены на тег
      type: git
      name: Platform/pipeline-templates
      ref: refs/tags/v2.3.0
    - repository: config                 # в job: - checkout: config
      type: github
      name: org/app-config
      endpoint: sc-github                # service connection к GitHub
  pipelines:
    - pipeline: upstream                 # в job: - download: upstream
      source: shop-api-ci                # имя пайплайна-источника
      trigger:
        branches:
          include: [main]
extends:
  template: secure/node-app.yml@templates
  parameters:
    buildSteps:                          # в шаблоне: type: stepList
      - script: npm run build
        displayName: Build
```

Output variables. У шага обязателен `name`, у переменной `isOutput=true`, у потребителя `dependsOn`:
```yaml
stages:
  - stage: Build
    jobs:
      - job: Version
        steps:
          - bash: echo "##vso[task.setvariable variable=appVersion;isOutput=true]1.4.$(Build.BuildId)"
            name: setVer
  - stage: Deploy
    dependsOn: Build
    condition: and(succeeded(), ne(dependencies.Build.outputs['Version.setVer.appVersion'], ''))
    variables:
      appVersion: $[ stageDependencies.Build.Version.outputs['setVer.appVersion'] ]
    jobs:
      - job: Show
        steps:
          - script: echo "$(appVersion)"
```
Шпаргалка путей: внутри job — `$(setVer.appVersion)`; job → job — `dependencies.<job>.outputs['<step>.<var>']`; в job другого stage — `stageDependencies.<stage>.<job>.outputs['<step>.<var>']`; в `condition` stage — `dependencies.<stage>.outputs['<job>.<step>.<var>']`. У deployment job с `runOnce` перед шагом стоит имя job: `outputs['<deployJob>.<step>.<var>']`.

## Безопасность

| Уровень | Правило | Что делать |
|---|---|---|
| critical | Пароль, токен, ключ, connection string, private key в YAML (`variables`, `inputs`, `script`) | Удалить, ротировать секрет, перенести в variable group / Key Vault |
| critical | Деплой в prod без `deployment` job + `environment` с approvals и branch control | Deployment job, environment с checks в UI |
| high | `curl ... \| bash`, `wget ... \| sh`, `iwr ... \| iex` | Скачать файл, проверить checksum или подпись, потом запустить |
| high | Секрет в командной строке: `mytool --password $(dbPassword)` | Передать через `env:` и читать из окружения внутри скрипта |
| high | Fork PR builds с доступом к секретам («Make secrets available to builds of forks») | Оставить выключенным, требовать комментарий участника команды перед сборкой PR |
| high | Service connection на всю подписку, с «Grant access to all pipelines» | Scope на resource group, доступ только нужным пайплайнам, workload identity federation |
| high | Недоверенный ввод в скрипте: `$(System.PullRequest.SourceBranch)`, сообщение коммита, параметры очереди | Передавать через `env:` в кавычках, не подставлять макросом в код |
| medium | `echo`/`Write-Host` секретной переменной, вывод в base64 или по частям | Не печатать секреты: маскирование ловит только точное значение |
| medium | Значение из скрипта, которое является секретом, без `issecret=true` | `##vso[task.setvariable variable=token;issecret=true]...` |
| medium | Переменная с именем `*password*`, `*token*`, `*key*` объявлена открыто | Перенести в секретную переменную UI или variable group |
| medium | Контейнер или `resources.containers` с `:latest` или без тега | Конкретный тег, для prod — digest `@sha256:...` |
| medium | Задача без версии `@N`, шаблон из другого репо без `ref` на тег | Закрепить мажорную версию и тег |
| medium | `--insecure`, `-k`, `http.sslVerify false`, `--no-verify`, `chmod 777`, `eval $VAR` | Убрать, исправить причину |
| low | `checkout` с `persistCredentials: true` | Включать только для шагов, которые пушат в репозиторий; токен остаётся в `.git/config` |
| low | Service connection указана GUID; `submodules: recursive` без `fetchDepth` | Указывать имя; ограничить глубину |

Секретная переменная не попадает в окружение скрипта сама: нужен `env: DB_PASSWORD: $(dbPassword)`. Маскирование скрывает только точное значение; base64 или подстрока секрета попадут в лог. В `${{ }}` и в сборках из форков секретов нет. В настройках проекта включить «Limit job authorization scope to current project», «Protect access to repositories in YAML pipelines», «Limit variables that can be set at queue time».

## Проверка

Полного офлайн-линтера для Azure Pipelines нет. Сервер раскрывает шаблоны и выражения `${{ }}` только при запуске или preview. Поэтому проверка многоступенчатая.

Гейты по порядку:
1. **`yamllint`** — синтаксис YAML, отступы, дубликаты ключей. Для хуков `on:` задать `truthy` так, чтобы ключ `on` не считался ошибкой:
   ```yaml
   # .yamllint; запуск: yamllint -c .yamllint azure-pipelines.yml templates/
   extends: default
   rules:
     document-start: disable
     line-length: {max: 150, level: warning}
     truthy: {allowed-values: ['true', 'false'], check-keys: false}
   ```
2. **Схема (частично).** Если установлен `check-jsonschema`: `check-jsonschema --builtin-schema vendor.azure-pipelines azure-pipelines.yml`. Схема ловит опечатки в ключах, но не раскрывает шаблоны. Ошибки внутри `${{ }}`-блоков принимать с осторожностью.
3. **Ручной чек-лист** (ниже). Обязателен всегда: шаги внутри `${{ if }}` и хуков `on.failure`/`on.success` легко пропустить глазами и сканерами.
4. **REST preview** — главная серверная проверка. Раскрывает шаблоны, проверяет схему, параметры, ссылки на шаблоны, возвращает итоговый YAML (`finalYaml`) или ошибку с номером строки. Запуска не создаёт. Требования: пайплайн уже создан в Azure DevOps (нужен `pipelineId`), PAT со scope Build (Read & execute). Модель не вводит и не печатает токен: просит пользователя выполнить `export AZDO_PAT=...` в своём терминале и затем запускает команду.
   ```bash
   jq -Rs '{previewRun: true, yamlOverride: .}' azure-pipelines.yml > preview.json
   curl -sS -u ":${AZDO_PAT}" -H "Content-Type: application/json" -X POST \
     "https://dev.azure.com/${ORG}/${PROJECT}/_apis/pipelines/${PIPELINE_ID}/preview?api-version=7.1" \
     --data @preview.json | jq -r '.finalYaml // .message'
   ```
   Если сервер не принимает `api-version=7.1`, используй `7.1-preview.1`. Шаблоны по относительным путям берутся из репозитория, а не с диска. Изменённые шаблоны надо запушить в ветку и указать её в теле: `"resources": {"repositories": {"self": {"refName": "refs/heads/<branch>"}}}`. Runtime-выражения `$[ ]`, права service connections и работу скриптов preview не проверяет.
5. **Редактор в UI** (Pipelines → Edit → меню → Validate) — та же серверная проверка вручную. Предложить пользователю, если PAT нет.
6. **Пробный запуск** через `az pipelines` в feature-ветке:
   ```bash
   az extension add --name azure-devops
   az devops configure --defaults organization=https://dev.azure.com/<org> project=<project>
   az pipelines show --name <pipeline> --query id          # pipelineId для preview
   az pipelines run --name <pipeline> --branch feature/x --parameters runSmoke=false
   ```
   Статус: `az pipelines runs show --id <runId>`. Аутентификацию (`az login` или `AZURE_DEVOPS_EXT_PAT`) выполняет пользователь. Запуск с деплоем — только с его явного согласия.

Ручной чек-лист. Если других гейтов не было, так и написать в отчёте: «Проверка: только ручная».
- Верхний уровень: один из `stages`/`jobs`/`steps`/`extends`. Отступ 2 пробела, без табов.
- Каждый `dependsOn` ссылается на существующий stage/job того же уровня. Циклов нет. Имена stage/job уникальны, только `[A-Za-z0-9_]`.
- Каждая задача в формате `Name@N`, включая шаги в хуках и в `${{ if }}`-блоках.
- `${{ }}` — только для параметров и переменных, известных при компиляции. `$[ ]` — только целым значением в `variables`. `$( )` — в inputs и скриптах.
- Каждый `condition` без функции статуса начинается с `and(succeeded(), ...)`, если шаг не должен идти после падения.
- У `deployment` есть `environment` и ровно одна стратегия (`runOnce`/`rolling`/`canary`); хуки только из допустимого списка.
- Output variables: у шага есть `name`, у переменной `isOutput=true`, путь совпадает со шпаргалкой. У параметров шаблонов есть `type`, имена при вызове совпадают с объявленными.
- Пройти таблицу «Безопасность» и «Чек-лист ревью».

## Частые ошибки

| Симптом | Причина | Исправление |
|---|---|---|
| `${{ if eq(variables.x, 'y') }}` никогда не срабатывает | `x` задаётся скриптом или группой в рантайме, при компиляции его нет | Runtime-условие: `condition: eq(variables['x'], 'y')` |
| Ошибка разбора на `$[ ... ]` в input задачи или в середине строки | `$[ ]` разрешён только целым значением переменной | Вынести в `variables: v: $[ ... ]`, в задаче использовать `$(v)` |
| В bash `command not found` или пустая строка вместо значения | `$(x)` не определена, макрос остался текстом и bash выполнил подстановку команды | Определить переменную или проверить имя; в bash читать через `env:` |
| Шаг или stage выполняется после падения предыдущих | Свой `condition` заменяет неявный `succeeded()` | `and(succeeded(), <условие>)` |
| Stage пропущен, хотя ошибок не было | Stage из `dependsOn` пропущен по условию, а `succeeded()` требует успеха зависимостей | `and(in(dependencies.X.result, 'Succeeded', 'Skipped'), ...)` |
| Stage из шаблона стартует параллельно с build | Шаблон вставил `dependsOn: []` из пустого параметра | Вставлять `dependsOn` через `${{ if gt(length(parameters.dependsOn), 0) }}` |
| Ошибка про задачу в хуке `on.failure`, которую никто не видел | `task: CmdLine` без версии внутри `runOnce.on.failure`; ревью и сканеры не обошли хук | `CmdLine@2`; проверять все хуки, не только `deploy` |
| `curl ... \| bash` прошёл ревью | Шаг спрятан в `${{ if eq(variables['Build.SourceBranch'], ...) }}` | Проверять ветки `${{ if }}` и развёрнутый YAML из preview |
| `Unexpected value 'postDeploy'` | Такого хука нет | `postRouteTraffic` или шаг в конце `deploy` |
| yamllint ругается на `on:`, Python-скрипты не видят хук | YAML 1.1 читает ключ `on` как `true` | `truthy: {check-keys: false}`; в скриптах учитывать ключ `True` |
| PR в Azure Repos не запускает сборку | Ключ `pr` для Azure Repos не работает | Branch policy → Build validation |
| Секрет в скрипте пустой | Секреты не мапятся в окружение автоматически; в fork PR их нет совсем | `env: NAME: $(secretVar)`; для форков — без секретов |
| Output variable в следующем job пустая | Нет `name` у шага, нет `isOutput=true`, нет `dependsOn` или неверный путь (у `runOnce` нужен префикс job) | Свериться со шпаргалкой путей |
| Approval не запросился | Опечатка в имени environment: он создаётся автоматически без checks | Сверить имя с существующим environment, создавать environments заранее |
| Кэш никогда не попадает | Ключ включает меняющийся файл, `path` не совпадает с каталогом кэша менеджера, кэшируется `node_modules` при `npm ci` | Ключ по lock-файлу, кэшировать `~/.npm`/`PIP_CACHE_DIR`/`NUGET_PACKAGES` |
| Сборка сломалась без изменений в репо | `ubuntu-latest` переехал на новую ОС | Метка с версией, версии инструментов через `NodeTool@0`/`UsePythonVersion@0` |

## Чек-лист ревью

- [critical] Нет секретов в YAML, шаблонах и скриптах в репозитории.
- [critical] Деплой в prod только через `deployment` job с `environment`, на котором есть approvals и branch control.
- [critical] Prod-stage ограничен веткой (`condition` по `Build.SourceBranch`) и не запускается из PR.
- [high] Нет `curl | bash` и аналогов, включая шаги внутри `${{ if }}` и хуков.
- [high] Секреты передаются через `env:`, не в аргументах и не через `echo`.
- [high] Service connections: workload identity federation, узкий scope, отдельная на окружение, без доступа для всех пайплайнов.
- [high] Сборки из форков без секретов; недоверенные значения не подставляются макросом в скрипт.
- [high] Все задачи с `@N`, включая хуки; `dependsOn` ссылается на существующие stage/job, пустой `dependsOn` из шаблона не вставляется.
- [medium] `condition` с `and(succeeded(), ...)`; отчёты и очистка — `succeededOrFailed()`/`always()`.
- [medium] `vmImage` с версией, контейнеры по тегу или digest, тег деплоя неизменяемый.
- [medium] `timeoutInMinutes` на всех jobs; три синтаксиса переменных использованы по назначению.
- [medium] `trigger`/`pr` с явными ветками и `paths`; для Azure Repos указано про branch policy.
- [medium] Шаблоны из другого репо закреплены на тег; у параметров есть `type`.
- [low] `Cache@2` там, где ставятся зависимости; `displayName` у stages, jobs и значимых шагов.
- [low] `fetchDepth: 1`, если история не нужна; `persistCredentials` только где нужен push.
- [low] Публикуются только нужные артефакты; `PublishTestResults@2` с `succeededOrFailed()`.
- [low] В отчёте перечислено, что настроить в UI: environments и checks, variable groups, service connections, branch policy.
