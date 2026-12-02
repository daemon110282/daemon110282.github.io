# UI UX and AI

- [UI UX and AI](#ui-ux-and-ai)
  - [Зачем](#зачем)
  - [TODO](#todo)
  - [Prototype](#prototype)
  - [Дизайн система](#дизайн-система)
  - [UI Kit](#ui-kit)
  - [TODO flow](#todo-flow)
  - [Технологии](#технологии)

## Зачем

Vibe Design

## TODO

- [x] [UI\UX agent генерация Code + Code2Figma + Figma2Code in Codex](https://www.youtube.com/watch?v=3mMPtWjlefM)

## Prototype

Запуск из Codex:

- $prototype - разработать 3 варианта прототипа, сохранить в проекте
- $ui-ux-expert - оцени прототип

Запуск из ChatGPT:

- $product-design:ideate - разработать 3 варианта прототипа как изображения

## Дизайн система

## UI Kit

$emil-design-eng

## TODO flow

| Команда                 | Назначение                                            |
| :---------------------- | :---------------------------------------------------- |
| /speckit.uiux.discover  | Анализ пользователей, целей и контекста               |
| /speckit.uiux.flow      | Построение User Flow и Navigation Flow                |
| /speckit.uiux.specify   | Формирование спецификации экранов                     |
| /speckit.uiux.behavior  | Описание интеракций, событий и состояний              |
| /speckit.uiux.map       | Маппинг требований на компоненты                      |
| /speckit.uiux.wireframe | Генерация low-fidelity макетов                        |
| /speckit.uiux.design    | Проектирование визуального интерфейса                 |
| /speckit.uiux.prototype | Создание интерактивного прототипа                     |
| /speckit.uiux.review    | UX-аудит и проверка дизайн-системы                    |
| /speckit.uiux.approve   | Фиксация явного согласования                          |
| /speckit.uiux.handoff   | Передача Design Contract в техническое планирование   |
| /speckit.uiux.verify    | Проверка реализованного интерфейса                    |
| /speckit.uiux.sync      | Выявление рассинхронизации дизайна, требований и кода |

Для MVP достаточно реализовать пять команд:
specify → map → prototype → review → verify.

| Артефакт             | Содержание                      | Источник истины для      |
| :------------------- | :------------------------------ | :----------------------- |
| spec.md              | FR, UC, бизнес-правила          | Функциональности         |
| ui-spec.md           | Экраны, элементы, компоновка    | Структуры UI             |
| ui-behavior.md       | События, состояния, переходы    | Поведения UI             |
| inventory.json       | Доступные компоненты            | Повторного использования |
| tokens.json          | Цвета, типографика, отступы     | Визуального языка        |
| component-map.json   | Связи требований с компонентами | Композиции UI            |
| design-contract.json | Версии, ссылки, согласования    | Design Handoff           |
| prototype/           | Исполняемый прототип            | Демонстрации сценариев   |
| design-review.md     | Замечания, дефекты, решения     | Качества дизайна         |

Прототип не заменяет спецификацию поведения. Он является её исполняемым представлением.

Quality Gates

G1 UX Requirements Gate Полнота требований к интерфейсу
  Все пользовательские сценарии идентифицированы
  Определены экраны и переходы
  Неоднозначности поведения устранены
G2 Design System Gate Соответствие дизайн-системе
  Компоненты сопоставлены с inventory
  Токены используются вместо произвольных значений
  Новые компоненты согласованы
G3 Behavior Gate Полнота интерактивного поведения
  Описаны альтернативные и негативные сценарии
  Определены ошибки и восстановление
  Проверены состояния и переходы
G4 Design Approval Gate Готовность к технической реализации
  Прототип покрывает обязательные сценарии
  Критические замечания устранены
  Получено явное согласование
G5 Implementation Verification Gate Соответствие production UI спецификации
  Behavior/E2E-тесты пройдены
  Visual regression проверен
  Accessibility и responsive проверены

## Технологии

- [Codex](https://www.youtube.com/watch?v=BpLybOU5_vU)
  - Plugin
    - Creative Production - генерирует варианты дизайна как изображения
    - Product Design - генерирует из изображений прототипы динамические
    - Figma
  - Skill
    - Figma Generate Design: [Code2Figma](https://www.youtube.com/watch?v=3mMPtWjlefM)
    - Figma Design to Code: [Figma2Code](https://www.youtube.com/watch?v=3mMPtWjlefM)
    - [Design Engineer](https://emilkowal.ski/ui/agents-with-taste)
      - npx skills add emilkowalski/skill
    - [UI UX Expert](https://www.youtube.com/watch?v=3mMPtWjlefM)
  - MCP
    - [Figma](https://mcp.figma.com/mcp)
- [ ] [spec-kit-design-system](../sdd/spec-kit/spec-kit.custom.md#spec-kit-design-system)
