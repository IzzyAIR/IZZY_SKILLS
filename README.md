# IZZY_SKILLS

Мои скиллы для Claude Code. Каждый скилл лежит в своей папке с файлом `SKILL.md`.

| Скилл | Что делает |
|---|---|
| [ste80](ste80/SKILL.md) | Пишет и переписывает текст в стиле STE80: простой технический язык по мотивам ASD-STE100, без признаков «ИИ-текста». Работает на русском и английском. |
| [cicd](cicd/SKILL.md) | Создаёт, проверяет, чинит и переносит CI/CD-пайплайны: GitHub Actions, Gitea Actions, GitLab CI, Azure Pipelines, Jenkins. По мотивам [akin-ozer/cc-devops-skills](https://github.com/akin-ozer/cc-devops-skills) (Apache-2.0). |
| [docker](docker/SKILL.md) | Создаёт, проверяет, чинит и оптимизирует `Dockerfile` и `.dockerignore`: multi-stage, non-root, секреты сборки, кеш, multi-platform. По мотивам [akin-ozer/cc-devops-skills](https://github.com/akin-ozer/cc-devops-skills) (Apache-2.0). |

## Установка

Скопируйте папку скилла в `~/.claude/skills/`:

```bash
git clone https://github.com/IzzyAIR/IZZY_SKILLS.git
cp -r IZZY_SKILLS/ste80 ~/.claude/skills/
cp -r IZZY_SKILLS/cicd ~/.claude/skills/
cp -r IZZY_SKILLS/docker ~/.claude/skills/
```

На Windows папка скиллов — `C:\Users\<имя>\.claude\skills\`.

После копирования скилл вызывается командой `/ste80`. Claude также включает его сам, если вы просите
писать проще или убрать ИИ-стиль. Скилл `cicd` вызывается командой `/cicd` или включается сам,
когда речь идёт о пайплайнах, workflow, `.gitea/workflows`, `.gitlab-ci.yml`, `Jenkinsfile` и т. п. Скилл `docker` вызывается командой `/docker` или включается сам
при работе с `Dockerfile`, образами и ошибками `docker build`.
