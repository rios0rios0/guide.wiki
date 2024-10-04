## Context
This is a guide to developing software the way we do.
And its objective is not to limit the development to a specific form, but to provide a common basis so that the synergy is better and starts with learning from past contexts.

## Summary
<!-- in GitHub Wiki each file name (page name) is an anchor. Make sure you have no duplicates -->
- [Home](Home)
- [Onboarding](Onboarding)
- [Agile & Culture](Agile-&-Culture)
  - [PDCA](PDCA)
- [Life Cycle](Life-Cycle)
  - [Git Flow](Git-Flow)
    - [Merge Guide](Merge-Guide)
  - [Architecture](Architecture)
    - [Backend](Backend-Design)
    - [Frontend](Frontend-Design)
  - [Tests](Tests)
  - [CI & CD](CI-&-CD)
  - [Security](Security)
  - [Documentation & Change Control](Documentation-&-Change-Control)
    - [README Template](README-Template)
    - [CONTRIBUTING Template](CONTRIBUTING-Template)
    - [CHANGELOG Formatting](CHANGELOG-Formatting)
- [Code Style](Code-Style)
  - [Language Guide Template](Language-Guide-Template)
  - [GoLang](GoLang)
    - [Conventions](GoLang-Conventions)
    - [Formatting and Linting](GoLang-Formatting-and-Linting)
    - [Type System](GoLang-Type-System)
    - [Logging](GoLang-Logging)
    - [Testing](GoLang-Testing)
    - [Project Structure](GoLang-Project-Structure)
  - [JavaScript](JavaScript)
    - [JavaScript Testing](JavaScript-Testing)
  - [YAML](YAML)
  - [Java](Java)
    - [Conventions](Java-Conventions)
    - [Formatting and Linting](Java-Formatting-and-Linting)
    - [Type System](Java-Type-System)
    - [Logging](Java-Logging)
    - [Testing](Java-Testing)
    - [Project Structure](Java-Project-Structure)
  - [Python](Python)
    - [Conventions](Python-Conventions)
    - [Formatting and Linting](Python-Formatting-and-Linting)
    - [Type System](Python-Type-System)
    - [Logging](Python-Logging)
    - [Testing](Python-Testing)
    - [Project Structure](Python-Project-Structure)
- [Cookbooks](Cookbooks)
  - [Tools & Setup](Tools-&-Setup)
    - [WSL Setup](WSL-Setup)
    - [Install Azure CLI](Install-Azure-CLI)
    - [Azure Functions Setup](Azure-Functions-Setup)
    - [Database Sync](Database-Sync)
  - [Forking Technique](Forking-Technique)
  - [Historical Repository Cleaner](Historical-Repository-Cleaner)
  - [Mapper Design Pattern](Mapper-Design-Pattern)
  - [Bulk Operations](Bulk-Operations)
  - [AI-Assisted Workflows](AI-Assisted-Workflows)

## AI Assistant Rules

This repository automatically generates rule files for AI coding assistants (Claude Code, Cursor, Codex, GitHub Copilot) from the documentation. Generated files live on the [`generated`](https://github.com/rios0rios0/guide/tree/generated) branch. Install with [aisync](https://github.com/rios0rios0/aisync):

```bash
aisync init
aisync source add guide --source-repo rios0rios0/guide --branch generated
aisync pull
```

Or as a Claude Code plugin: `/plugin marketplace add rios0rios0/guide`

## References
- [Vizir's StyleGuide](https://github.com/Vizir/styleguide)
- [Awesome OSS Alternatives](https://github.com/VolhaBakanouskaya/awesome-oss-alternatives-public)
