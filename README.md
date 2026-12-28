# MioClip Official Rules (`mioclip-rules`)

Official declarative rules and deep application adapters for [MioClip](https://github.com/mioclip/mioclip) (Windows & macOS).

## Subscription URL

Add this URL inside **MioClip → Rules → Subscriptions → Add Subscription**, drag-and-drop a `.miocliprules` / `.json` file, or double-click a `.miocliprules` file (associated on both Windows & macOS):

```text
https://raw.githubusercontent.com/mioclip/mioclip-rules/main/rules/official.json
```

One-click subscribe link:

```text
mioclip://subscribe-rules?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmioclip%2Fmioclip-rules%2Fmain%2Frules%2Fofficial.json
```

## Rule Format (`mioclip.rules/v1`)

A rule manifest supports three rule kinds:

1. **`website`**: Domain, wildcard, path, and `!exception` patterns for pausing auto-selection on specific websites.
2. **`app`**: Basic per-process capture modes (`disabled`, `pure_uia`, `aggressive`).
3. **`adapter`**: Declarative capture primitives for UIA/AX policy, capture mode, per-gesture suppression (`disableTriggers`), borderless titlebar safe zones (`clientInsets`), custom copy/paste shortcuts and settle delay (`copyShortcut`, `pasteShortcut`, `pasteSettleMs`), auto-copy window polling, clipboard staged write settling, cursor gating, Win32 editability overrides, explicit rule `priority`, negative window matchers (`excludeProcess` / `excludeWindowClass` / `excludeWindowTitle`), and browser identification. On macOS, `windowClass` matches the lowercased App Bundle ID (e.g. `com.apple.terminal`) and `process` matches the lowercased app/process name.

> Note: Per-app **Tools Bar** suppression (**Rules → Tools Bar**) is stored locally per OS, not inside `mioclip.rules/v1` subscriptions.

## Documentation & AI Skill

- **Authoring Guide & Full Schema Reference**: [https://mioclip.github.io/dev/rules](https://mioclip.github.io/dev/rules) (中文: [https://mioclip.github.io/zh/dev/rules](https://mioclip.github.io/zh/dev/rules))
- **AI Rule Developer Skill (Progressive Disclosure)**: [`skills/mioclip-rules-developer/SKILL.md`](skills/mioclip-rules-developer/SKILL.md) (CLI: `npx skills add mioclip/mioclip-rules`, Raw: `https://raw.githubusercontent.com/mioclip/mioclip-rules/main/skills/mioclip-rules-developer/SKILL.md`)
- **JSON Schema**: [`schema/mioclip.rules.v1.schema.json`](schema/mioclip.rules.v1.schema.json)

Unknown future fields and higher-version rule items follow forward-compatibility semantics: valid rules stay active while newer incompatible items clearly prompt the user to upgrade MioClip.
