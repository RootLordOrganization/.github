# RootLord

**RootLord** — универсальная агентская платформа (аналог Android для AI-агентов).
Сама платформа — это движок/runtime: CLI/TUI, agent loop, реестры, discovery,
механика install/update/remove и стабильные extension-контракты. Поверх неё
ставятся **modes** (режимы агента) и **tools** (самодостаточные возможности).

- **Mode** — устанавливаемый режим агента: свой prompt, инструкции, agent loop, default tools.
- **Tool** — независимо устанавливаемая capability: публикует manifest + runtime entrypoint (обычно MCP-сервер).
- **Store** — каталог пакетов (сейчас локальный, позже `rootlord.com`).

---

## Платформа (core)

| Репозиторий | Назначение |
|---|---|
| [RootLordHarness](https://github.com/RootLordOrganization/RootLordHarness) | Платформа: CLI/TUI, agent loop, install/discovery |
| [SharedRuntimeRootlord](https://github.com/RootLordOrganization/SharedRuntimeRootlord) | Shared runtime: topology, tool/backend клиенты, контракты discovery |
| [BackendsRootlord](https://github.com/RootLordOrganization/BackendsRootlord) | Backend API layer: OpenAI-совместимый boundary (anthropic / openai_compat) |

## Modes

**Базовые (встроены в платформу):**

| Репозиторий | Назначение |
|---|---|
| [AgentModeRootlord](https://github.com/RootLordOrganization/AgentModeRootlord) | Базовый agent-режим: основной agent loop |
| [PureModeRootlord](https://github.com/RootLordOrganization/PureModeRootlord) | Базовый pure-режим: голый LLM REPL без инструментов |

**Устанавливаемые:**

| Репозиторий | Назначение |
|---|---|
| [LoopModeRootlord](https://github.com/RootLordOrganization/LoopModeRootlord) | Автономный planner/executor loop |
| [TeamLeadModeRootlord](https://github.com/RootLordOrganization/TeamLeadModeRootlord) | Оркестрация worker-агентов (team-lead / product-manager) |
| [TraderModeRootlord](https://github.com/RootLordOrganization/TraderModeRootlord) | Trader-режим (использует независимые trader MCP tools) |

## Tools

**Базовые (встроены в платформу):**

| Репозиторий | Назначение |
|---|---|
| [FilesystemToolRootLord](https://github.com/RootLordOrganization/FilesystemToolRootLord) | Файловая система (MCP) |
| [ShellToolRootLord](https://github.com/RootLordOrganization/ShellToolRootLord) | Запуск команд/скриптов (MCP) |
| [UtilityToolRootLord](https://github.com/RootLordOrganization/UtilityToolRootLord) | Утилиты: date/time и пр. (MCP) |

**Устанавливаемые capability-tools:**

| Репозиторий | Назначение |
|---|---|
| [SearchToolRootLord](https://github.com/RootLordOrganization/SearchToolRootLord) | Веб-поиск (DuckDuckGo, MCP) |
| [TelegramToolRootLord](https://github.com/RootLordOrganization/TelegramToolRootLord) | Telegram (MCP) |
| [BrowserToolRootLord](https://github.com/RootLordOrganization/BrowserToolRootLord) | Браузер-автоматизация (Chrome/Playwright, MCP) |

## Trader (разбит на независимые домены)

| Репозиторий | Назначение |
|---|---|
| [TraderApiRootLord](https://github.com/RootLordOrganization/TraderApiRootLord) | Trader local API / control-plane |
| [TraderCoreRootLord](https://github.com/RootLordOrganization/TraderCoreRootLord) | Trader core library (зависимость domain-tools) |

**Domain MCP tools:**
[MarketHistory](https://github.com/RootLordOrganization/MarketHistoryRootLord) ·
[MacroRegime](https://github.com/RootLordOrganization/MacroRegimeRootLord) ·
[RiskEngine](https://github.com/RootLordOrganization/RiskEngineRootLord) ·
[DecisionEngine](https://github.com/RootLordOrganization/DecisionEngineRootLord) ·
[BacktestEngine](https://github.com/RootLordOrganization/BacktestEngineRootLord) ·
[ModelEvaluation](https://github.com/RootLordOrganization/ModelEvaluationRootLord) ·
[InstrumentMaster](https://github.com/RootLordOrganization/InstrumentMasterRootLord) ·
[NeuralTrader](https://github.com/RootLordOrganization/NeuralTraderRootLord) ·
[GradientBoostingModel](https://github.com/RootLordOrganization/GradientBoostingModelRootLord) ·
[DailyBaselineModel](https://github.com/RootLordOrganization/DailyBaselineModelRootLord) ·
[MicrostructureModel](https://github.com/RootLordOrganization/MicrostructureModelRootLord) ·
[NewsImpactModel](https://github.com/RootLordOrganization/NewsImpactModelRootLord) ·
[NewsIntelligence](https://github.com/RootLordOrganization/NewsIntelligenceRootLord) ·
[RealtimeStream](https://github.com/RootLordOrganization/RealtimeStreamRootLord) ·
[PaperSandboxJournal](https://github.com/RootLordOrganization/PaperSandboxJournalRootLord)

**Libraries / reference data:**
[QuantCostLib](https://github.com/RootLordOrganization/QuantCostLibRootLord) ·
[RiskMetricsLib](https://github.com/RootLordOrganization/RiskMetricsLibRootLord) ·
[SymbolMaster](https://github.com/RootLordOrganization/SymbolMasterRootLord) ·
[MoexReference](https://github.com/RootLordOrganization/MoexReferenceRootLord) ·
[TinkoffReference](https://github.com/RootLordOrganization/TinkoffReferenceRootLord)

## Store / клиенты / прочее

| Репозиторий | Назначение |
|---|---|
| [rootlord-store](https://github.com/RootLordOrganization/rootlord-store) | Локальный package store (catalog.json, index.html, архивы) |
| [rootlord-workspace](https://github.com/RootLordOrganization/rootlord-workspace) | Workspace-метаданные (ARCHITECTURE, TOPOLOGY) |
| [rootlordAndroid](https://github.com/RootLordOrganization/rootlordAndroid) | Android-клиент (Expo / React Native) |
| [ExternalDependenciesRootlord](https://github.com/RootLordOrganization/ExternalDependenciesRootlord) | Внешние/vendored зависимости |
| [RootLordVaultAndDocs](https://github.com/RootLordOrganization/RootLordVaultAndDocs) | Документация и design-заметки |

## Archived (read-only)

| Репозиторий | Назначение |
|---|---|
| [TraderToolRootLord](https://github.com/RootLordOrganization/TraderToolRootLord) | Оригинальный монолитный trader-monorepo (legacy reference) |
| [ArchiveRootLord_ver2](https://github.com/RootLordOrganization/ArchiveRootLord_ver2) | Снапшот версии 2 (reference) |

---

### Фильтрация по topics

Репозитории помечены topics — можно фильтровать список организации:
`platform` · `mode` · `tool` · `base-mode` · `base-tool` · `installable` ·
`trader` · `trader-domain` · `library` · `mcp` · `store` · `docs` · `archived`
