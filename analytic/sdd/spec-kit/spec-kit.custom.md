# Spec-Kit Кастомизация

- [Spec-Kit Кастомизация](#spec-kit-кастомизация)
	- [How to](#how-to)
	- [Project-local overrides and resolution](#project-local-overrides-and-resolution)
	- [Extension](#extension)
		- [speckit-grill-me - grilling в формате Spec Kit](#speckit-grill-me---grilling-в-формате-spec-kit)
		- [spec-kit-design-system](#spec-kit-design-system)
	- [Preset](#preset)
		- [test-first-governance - BDD, ATDD, TDD, Traceability US-FR-TC, Quality Gate](#test-first-governance---bdd-atdd-tdd-traceability-us-fr-tc-quality-gate)
	- [Workflow](#workflow)

## How to

[Мануал](https://github.github.com/spec-kit/how-to/customization.html)

## Project-local overrides and resolution

- Рекомендуется использовать для кастомизации команд Spec-Kit в рамках конкретного проекта.
- Лучше использовать [Preset](#preset) для кастомизации команд Spec-Kit, если кастомизация должна быть доступна в нескольких проектах.
- [ ] .specify/templates/overrides/

Проверить, как работает кастомизация:

```powershell
specify artifact info template:spec-template --json
specify preset resolve spec-template  
```

## Extension

- Добавление новых возможностей в Spec-Kit через расширения (extensions) позволяет кастомизировать процесс разработки и документации, добавляя специфические для проекта функции и автоматизации.

```powershell
specify extension search tracer
specify extension list
specify extension add {name}
```

TODO:

- [x] DEPRECATED [spec-kit-tracer](https://github.com/haveard/spec-kit-tracer)
- [ ] [speckit-grill-me](https://github.com/yoshi1220/speckit-grill-me)
- [ ] [spec-kit-changelog](https://github.com/Quratulain-bilal/spec-kit-changelog)
- [ ] [spec-kit-markitdown](https://github.com/BenBtg/spec-kit-markitdown)
- [ ] [spec-kit-analytics](https://github.com/Fyloss/spec-kit-analytics)

### speckit-grill-me - grilling в формате Spec Kit

[speckit-grill-me](https://github.com/yoshi1220/speckit-grill-me/blob/main/spec-kit-extension/README.md)

### spec-kit-design-system

[spec-kit-design-system](https://github.com/artursopelnik/spec-kit-design-system) — расширение Spec Kit, которое привязывает __требования к интерфейсу__ к действующей __дизайн-системе__.

[ ] Нужно разбираться с концепцией дизайн системы. Тест не удачный

## Preset

- Изменение существующих команд Spec-Kit через preset позволяет адаптировать стандартные команды под специфические требования проекта, изменяя их поведение и вывод.
- Можно вынести в отдельный каталог и раздавать независимо от репозитория.
- После обновления самого Spec Kit кастомизированные команды могут оказаться несовместимы с новой версией.
- Дополнительно потребуется поддерживать инфраструктуру для хранения и доставки preset.
- [Comunity catalog](https://github.com/github/spec-kit/blob/main/presets/catalog.community.json)

[Команды](https://github.github.com/spec-kit/presets/overview.html)

```powershell
specify preset list
specify preset search {name}
specify preset add {name}
```

[Проверка применения изменений](https://github.github.com/spec-kit/presets/overview.html#how-do-i-see-which-file-is-being-used)

TODO:

- [ ] Table of Contents Navigation ([toc-navigation](https://github.com/Quratulain-bilal/spec-kit-preset-toc-navigation)) v1.0.0
- [ ] iSAQB Architecture Governance (isaqb-architecture-governance) v0.2.5
- [ ] Jira Issue Tracking (jira) v1.0.0
- [ ] Security Governance (security-governance) v0.7.4

### test-first-governance - BDD, ATDD, TDD, Traceability US-FR-TC, Quality Gate

- [x] [Трассировка спецификаций, тестов и кода в разработке с использованием AI](https://www.glukhov.org/ru/app-architecture/testing-architecture/specs-tests-code-traceability-ai-development/)

[test-first-governance](https://github.com/ka-zo/spec-kit-preset-test-first-governance)

- __[Behavior-Driven Development](../../../arch/pattern/bdd.md)__ (BDD) expresses applicable __user-visible behavior and business rules as executable Gherkin examples__.
- __[Acceptance Test-Driven Development](../../../arch/pattern/atdd.md)__ (ATDD) defines __executable stakeholder-facing acceptance evidence__ before implementation.
- __[Test-Driven Development](../../../arch/pattern/tdd.md)__ (TDD) applies incremental __Red-Green-Refactor__ cycles to production logic.
- __Traceability__ connects stories, requirements, edge cases, scenarios, tests, and current execution evidence.
- __Risk-based quality gates__ apply coverage, linting, formatting, static analysis, security, and runtime checks according to the project's stack and risk surface.

Install

```powershell
specify preset add --from "https://github.com/ka-zo/spec-kit-preset-test-first-governance/archive/refs/tags/1.3.0.zip" --priority 5
```

## Workflow

TODO:
