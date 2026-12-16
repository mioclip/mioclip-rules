# FlyClip Official Rules (`flyclip-rules`)

Official declarative rules and deep application adapters for [FlyClip](https://github.com/flyclip-app/flyclip).

## Subscription URL

Add this URL inside **FlyClip → Rules → Subscriptions → Add Subscription**:

```text
https://raw.githubusercontent.com/flyclip-app/flyclip-rules/main/rules/official.json
```

One-click subscribe link:

```text
flyclip://subscribe-rules?url=https%3A%2F%2Fraw.githubusercontent.com%2Fflyclip-app%2Fflyclip-rules%2Fmain%2Frules%2Fofficial.json
```

## Rule Format (`flyclip.rules/v1`)

A rule manifest supports three rule kinds:

1. **`website`**: Domain, wildcard, path, and `!exception` patterns for pausing auto-selection on specific websites.
2. **`app`**: Basic per-process capture modes (`disabled`, `pure_uia`, `aggressive`).
3. **`adapter`**: Declarative capture primitives for UIA policy, capture mode, per-gesture suppression (`disableTriggers`), borderless titlebar safe zones (`clientInsets`), custom copy/paste shortcuts and settle delay (`copyShortcut`, `pasteShortcut`, `pasteSettleMs`), auto-copy window polling, clipboard staged write settling, cursor gating, Win32 editability overrides, explicit rule `priority`, negative window matchers (`excludeProcess` / `excludeWindowClass` / `excludeWindowTitle`), and browser identification.

## Documentation & AI Skill

- **Authoring Guide & Full Schema Reference**: [https://flyclip-app.github.io/dev/rules](https://flyclip-app.github.io/dev/rules) (中文: [https://flyclip-app.github.io/zh/dev/rules](https://flyclip-app.github.io/zh/dev/rules))
- **AI Rule Developer Skill (`SKILL.md`)**: [`SKILL.md`](SKILL.md) (Raw: `https://raw.githubusercontent.com/flyclip-app/flyclip-rules/main/SKILL.md`)
- **JSON Schema**: [`schema/flyclip.rules.v1.schema.json`](schema/flyclip.rules.v1.schema.json)

Unknown future fields and higher-version rule items follow forward-compatibility semantics: valid rules stay active while newer incompatible items clearly prompt the user to upgrade FlyClip.
