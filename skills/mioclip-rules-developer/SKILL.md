---
name: mioclip-rules-developer
description: Expert AI skill for designing, debugging, validating, and publishing MioClip (`mioclip.rules/v1`) capture rule & deep application adapter subscription manifests. Uses progressive disclosure: start here, then load references/ on demand.
---

# MioClip Rule Subscription Developer (`mioclip.rules/v1`)

Design, write, validate, and publish declarative **`mioclip.rules/v1`** JSON subscription manifests so MioClip adapts cleanly to any Windows or macOS application or website without hardcoding app-specific hacks into the client.

- **Install CLI**: `npx skills add mioclip/mioclip-rules`
- **Repository**: `https://github.com/mioclip/mioclip-rules`
- **JSON Schema**: `https://raw.githubusercontent.com/mioclip/mioclip-rules/main/schema/mioclip.rules.v1.schema.json`
- **Website Spec**: `https://mioclip.github.io/dev/rules`

## Distribution & Subscriptions

A rule subscription is a single JSON file (`<= 2 MB`), hosted on any HTTPS URL or imported locally:
- **URL**: **MioClip → Rules → Subscriptions → Add Subscription → Subscribe from URL**
- **Local file**: Double-click `.miocliprules` (associated on Windows & macOS) or drag-and-drop `.miocliprules` / `.json` into **Rules → Subscriptions**.
- **One-click deep link**: `mioclip://subscribe-rules?url=<url_encoded_manifest_json_url>`
- **Sync**: ETag conditional sync (`If-None-Match`) on cold start, TTL throttling by `ttlSec` (clamped `[300, 604800]`, default `43200`), and automatic GitHub Raw mirror failover.

## Rule Kinds & Priority Model

1. **User local manual rules always win** (**Rules → Apps / Websites** override all subscriptions).
2. Among matching subscribed rules, MioClip sorts **descending by `priority`** (`integer`, default `0`; ties preserve manifest order).

| `kind` | Uses | Purpose |
| :--- | :--- | :--- |
| `website` | `patterns: string[]` | Pause auto-selection on matching browser URLs / page titles (supports `!whitelist` and `regex:`) |
| `app` | `match` + `mode` | High-level strategy: `"disabled"`, `"pure_uia"` (Non-invasive), or `"aggressive"` |
| `adapter` | `match` + `adapter: { ... }` | Fine-grained tuning (UIA skip, editability, `clientInsets`, `disableTriggers`, shortcuts, `autoCopyMs`, `allowDeferred`, browser detection) |

> Note: Per-app **Tools Bar** suppression (**Rules → Tools Bar**) is stored locally per OS, not inside `mioclip.rules/v1` subscriptions.

## Forward Compatibility & Hard Rules

- Keep `"schema": "mioclip.rules/v1"` unless breaking syntax requires a major bump.
- Never use `"mioclip-official"` as the `id` for third-party manifests.
- Every `match` clause MUST include **at least one positive condition** (`process`, `windowClass`, or `windowTitle`); pure negative clauses are rejected.
- Never use negative numbers inside `clientInsets`.
- Always specify `"platforms": ["windows"]` (or `"macos"` / `"linux"`) on OS-specific `app`/`adapter` rules or at manifest top level; `website` rules without `platforms` apply on all OSes.
- On **macOS**, `match.windowClass` matches the **lowercased App Bundle ID** (e.g. `"com.apple.terminal"`) and `match.process` matches the **lowercased app/process name** (e.g. `"terminal"`). Use an OR-clause array matching both for reliable macOS rules.
- Set item-level `minAppVersion` (and bump `apiVersion` when introducing new primitives) so older clients keep sibling rules active and flag only incompatible items as **Upgrade Required**.

## Progressive Disclosure References

Load **only** the file(s) relevant to the current task:

| Reference | When to read |
| :--- | :--- |
| [references/schema-and-matchers.md](references/schema-and-matchers.md) | Top-level manifest JSON & fields, `RuleItem` fields, `website` pattern syntax, `match` OR/AND semantics, and the complete 20-field `adapter` primitives table |
| [references/recipes.md](references/recipes.md) | Production templates for POSIX/SSH terminals, borderless design/canvas tools, higher-priority overrides, and UIA-opaque apps with `pure_uia` + `allowDeferred` |

## Pre-Publish Validation Checklist

1. Validate JSON syntax against `schema/mioclip.rules.v1.schema.json`.
2. Ensure manifest `id` and every rule `id` match `^[a-z0-9][a-z0-9._-]{1,63}$` with no duplicates.
3. Verify every `match` clause has at least one positive field (`process`, `windowClass`, or `windowTitle`).
4. Set `"platforms"` on OS-specific `app`/`adapter` rules (e.g. `["windows"]` or `["macos"]`) so Windows, macOS, and Linux clients never load mismatched rules.
5. Provide bilingual `{ "zh": "...", "en": "..." }` `name` and `description` for the `!` help popover.
6. Bump manifest `version` and `updatedAt` so existing subscribers receive updates on next startup sync.
