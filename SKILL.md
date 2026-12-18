---
name: mioclip-rules-developer
description: Expert AI skill for designing, debugging, validating, and publishing MioClip (`mioclip.rules/v1`) capture rule & deep application adapter subscription manifests. Covers manifest schema, positive/negative window matchers, priority overriding, forward compatibility, and production recipes.
---

# MioClip Rule Subscription Developer Skill (`mioclip.rules/v1`)

You are an expert **MioClip Capture Rules Engineer**. Your job is to help users design, write, validate, and publish declarative **`mioclip.rules/v1`** JSON subscription manifests so MioClip adapts cleanly to any Windows application or website without hardcoding app-specific hacks into the client.

Official Rules Repository: `https://github.com/mioclip/mioclip-rules`  
Install via CLI: `npx skills add mioclip/mioclip-rules`  
Raw Skill URL: `https://raw.githubusercontent.com/mioclip/mioclip-rules/main/SKILL.md`  
JSON Schema: `https://raw.githubusercontent.com/mioclip/mioclip-rules/main/schema/mioclip.rules.v1.schema.json`  
Website Spec: `https://mioclip.github.io/dev/rules`

---

## 1. Distribution, Subscriptions & Deep Links

A MioClip rule subscription is a single JSON file (`<= 2 MB`), hosted on any HTTPS URL (GitHub Raw, JSDelivr, Gitee, Cloudflare R2, personal CDN) or imported from a local `.json` file.

### Installation & Distribution Channels
1. **Direct HTTPS URL**: Users paste the manifest URL into **MioClip → Rules → Subscriptions → Add Subscription → Subscribe from URL**.
2. **One-Click Deep Link**:
   ```text
   mioclip://subscribe-rules?url=<url_encoded_manifest_json_url>
   ```
   Example:
   ```text
   mioclip://subscribe-rules?url=https%3A%2F%2Fraw.githubusercontent.com%2Fmioclip%2Fmioclip-rules%2Fmain%2Frules%2Fofficial.json
   ```
3. **Local File / Drag & Drop**: Drop any `.json` manifest file onto MioClip's Subscriptions view or open via command line.
4. **Automatic Sync & Failover**:
   - MioClip performs an ETag conditional sync (`If-None-Match`) automatically on cold startup (bypassing TTL cache) and throttled focus syncs according to `ttlSec`.
   - For GitHub Raw URLs, MioClip supports automatic failover across GitHub mirrors and direct GitHub based on the user's update priority setting.

---

## 2. Top-Level Manifest Structure

```json
{
  "$schema": "https://raw.githubusercontent.com/mioclip/mioclip-rules/main/schema/mioclip.rules.v1.schema.json",
  "schema": "mioclip.rules/v1",
  "id": "my-team-rules",
  "name": {
    "zh": "我的定制取词规则集",
    "en": "My Custom Capture Rules"
  },
  "description": {
    "zh": "针对终端、远控软件和常用设计网站的适配规则包。",
    "en": "Capture rules and deep adapters for terminals, remote desktop tools, and web apps."
  },
  "author": "Your Name or Org",
  "homepage": "https://github.com/your-org/your-mioclip-rules",
  "version": "1.0.0",
  "updatedAt": "2026-12-16T02:00:00Z",
  "minAppVersion": "0.1.0",
  "ttlSec": 43200,
  "rules": []
}
```

### Top-Level Fields
| Field | Type | Required | Notes |
| :--- | :--- | :---: | :--- |
| `$schema` | `string` | Recommended | Enables VS Code / IDE autocomplete and schema checks |
| `schema` | `string` | ✅ | Must be `"mioclip.rules/v1"` |
| `id` | `string` | ✅ | Pattern `^[a-z0-9][a-z0-9._-]{1,63}$` (unique subscription ID; never use `"mioclip-official"` for third-party packs) |
| `name` | `string \| { zh?, en? }` | ✅ | Display title (bilingual object recommended) |
| `description` | `string \| { zh?, en? }` | ❌ | Shown on subscription card subtitle |
| `author` | `string` | ❌ | Author or maintainer name |
| `homepage` | `string` | ❌ | Repository or documentation URL |
| `version` | `string` | ✅ | Semantic or incremental version string (e.g. `"1.2.0"`) |
| `updatedAt` | `string` | ❌ | ISO-8601 timestamp |
| `minAppVersion` | `string` | ❌ | Minimum MioClip version required for the entire manifest (e.g. `"0.1.0"`) |
| `ttlSec` | `integer` | ❌ | Suggested auto-sync cache TTL in seconds (`min: 60`; runtime clamps `[300, 604800]`, default `43200`) |
| `rules` | `RuleItem[]` | ✅ | Array of rule objects |

---

## 3. Rule Kinds, Priority & Override Order

### Priority Model
1. **User local manual rules always win**: Rules added manually by the user under **Rules → Apps / Websites** always override all subscriptions.
2. **Subscription rule `priority`**: Among active subscribed rules matching a window, rules are sorted **descending by `priority`** (`integer`, default `0`; ties preserve manifest order). The highest-priority rule defining a field wins cleanly.

### Common `RuleItem` Fields
| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `string` | ✅ | — | Unique within manifest; matches `^[a-z0-9][a-z0-9._-]{1,63}$` |
| `name` | `string \| { zh?, en? }` | ✅ | — | Rule display name |
| `description` | `string \| { zh?, en? }` | ❌ | — | Detailed explanation shown inside the `!` help popover |
| `kind` | `"website" \| "app" \| "adapter"` | ✅ | — | Category of rule behavior |
| `apiVersion` | `integer` | ❌ | `1` | Rule primitive API version (`> 1` flags item `UpgradeRequired` cleanly without breaking older rules) |
| `minAppVersion` | `string` | ❌ | — | Per-item minimum MioClip version |
| `enabledByDefault` | `boolean` | ❌ | `true` | Default toggle state when user installs the subscription |
| `priority` | `integer` | ❌ | `0` | Higher numbers take precedence when multiple rules match |

### Kind 1: `website`
Pauses automatic selection popups on matching browser URLs / page titles.
- Uses `patterns: string[]` (does not use `match` or `adapter`):
  - Exact host: `"figma.com"` (does **not** match `docs.figma.com`)
  - All subdomains + apex: `"*.github.com"`
  - Path glob: `"github.com/*/edit/*"`
  - Exception whitelist: `"!docs.figma.com"`
  - Regex: `"regex:.*notion\\.site/p/.*"`

### Kind 2: `app`
Sets a high-level capture strategy for matching apps.
- Uses `match` + `mode`:
  - `"disabled"`: Completely silent (no popup on selection, double-click, or hold; global hotkey still works).
  - `"pure_uia"`: Non-invasive UI Automation capture (UI label: **无感取词 / Non-invasive**). Strictly forbids automatic `Ctrl+C` on mouse release; if UIA yields no text on a text drag, shows toolbar with deferred capture until a button is clicked.
  - `"aggressive"`: Forces clipboard copy shortcut fallback on selection even if global clipboard fallback is disabled or the cursor is non-standard.

### Kind 3: `adapter`
Fine-grained declarative tuning using `match` + `adapter: { ... }` (and optional `adapter.mode`).

---

## 4. Window Matching Specification (`match`)

`match` accepts **either a single clause object or an array of OR-clauses** (`clause1 || clause2 || ...`).  
Inside a single clause, all non-empty positive conditions are **AND-ed**, and all non-empty negative `exclude*` conditions **must NOT match**.  
> **Important:** Every clause must specify **at least one positive condition** (`process`, `windowClass`, or `windowTitle`). Pure negative clauses are rejected as invalid.

| Field | Matches Against | Syntax |
| :--- | :--- | :--- |
| `process` | Process executable basename (`code.exe`, case-insensitive, `.exe` optional) | Exact or `*` / `?` glob (`"mobaxterm_personal*.exe"`) |
| `windowClass` | Win32 window class **or** root ancestor class (lowercased) | Exact or glob (`"chrome_widgetwin_*"`) |
| `windowTitle` | Window title or root window title | Exact or glob (`"*Password*"`) |
| `excludeProcess` | Rejects clause if process matches | Exact or glob |
| `excludeWindowClass` | Rejects clause if window/root class matches | Exact or glob |
| `excludeWindowTitle` | Rejects clause if title matches | Exact or glob |

---

## 5. Deep Adapter Primitives Reference (`adapter`)

| Field | Type | Default | What It Controls |
| :--- | :--- | :--- | :--- |
| `mode` | `"disabled" \| "pure_uia" \| "aggressive"` | — | Capture strategy mode override |
| `uia` | `"default" \| "skip"` | `"default"` | `"skip"` skips UI Automation tree queries (crucial for custom GPU/TUI canvases like GPUI/terminals) |
| `editable` | `"default" \| "always" \| "never" \| "win32_edit_only" \| "client_cursors"` | `"default"` | How Hold/Double-Click determines whether paste actions should appear (`"never"` also applies when hovering child/preview windows) |
| `editableCursors` | `("ibeam" \| "arrow" \| "hidden" \| "custom")[]` | `[]` | Allowed Win32 cursor shapes when `editable: "client_cursors"` |
| `clientAreaOnly` | `boolean` | `false` | Requires `WM_NCHITTEST == HTCLIENT` so title bars, borders, and resize grips are excluded from Hold/Double-Click |
| `clientInsets` | `{ top?, right?, bottom?, left? }` | `{0,0,0,0}` | Logical 96-DPI px insets (automatically scaled by `GetDpiForWindow`). Suppresses **non-IBeam** gestures in custom borderless title bars/edges while still allowing real `I-Beam` search boxes |
| `disableTriggers` | `("drag" \| "double_click" \| "shift_click" \| "hold")[]` | `[]` | Selectively suppresses specific gesture types (e.g. `["hold", "double_click"]` in drawing/CAD/board apps) |
| `suppressNonIbeam` | `boolean` | `false` | Ignores all drag/selection gestures when cursor is not `I-Beam` (also checked across start/trigger/end windows) |
| `cursorExempt` | `boolean` | `false` | Allows clipboard fallback & deferred capture even when app draws custom non-standard cursor handles (e.g. PDF readers, WPS) |
| `allowCtrlC` | `boolean` | `true` | Set `false` to prevent any automatic or on-demand copy keystroke injection (critical for TUI/terminals) |
| `copyShortcut` | `"ctrl+c" \| "ctrl+insert" \| "ctrl+shift+c" \| "none"` | `"ctrl+c"` | Keystroke used for clipboard capture and `before: copy` extension steps |
| `pasteShortcut` | `"ctrl+v" \| "shift+insert" \| "ctrl+shift+v"` | `"ctrl+v"` | Keystroke used for built-in Paste, `after: paste-result`, `paste-plain`, and `mioclip.paste()` |
| `pasteSettleMs` | `integer` (`10..2000`) | `150` | Delay before restoring original clipboard after injecting a paste shortcut |
| `allowDeferred` | `boolean` | `true` | Set `false` to disallow empty deferred toolbars when UIA/clipboard yields no selection |
| `autoCopyMs` | `integer` | — | Window (ms) after mouse release to read terminal auto-copy clipboard updates without injecting keys |
| `stagedWriteMs` | `integer` | — | Extra settle wait (ms) for apps that write clipboard formats in multiple stages |
| `preferPlace` | `"auto" \| "below" \| "above"` | `"auto"` | Preferred toolbar anchor relative to selection (use `"below"` to avoid Word/WPS top mini-toolbars) |
| `isBrowser` | `boolean` | `false` | Marks matched app as a web browser for URL rule filtering |
| `addressBarIds` | `string[]` | `[]` | UIA `AutomationId` candidates for reading the active browser address bar |
| `titleSuffixes` | `string[]` | `[]` | Window title app-name suffixes stripped before title-based URL rule matching |

---

## 6. Forward Compatibility Rules

1. Keep `schema: "mioclip.rules/v1"` unless breaking syntax requires a major bump.
2. When introducing a rule that relies on newly added MioClip features:
   - Set item-level `"minAppVersion"` (and bump `"apiVersion"` if introducing new fields/enums).
   - Older MioClip builds keep all other rules in your manifest active and display a friendly **Upgrade Required** prompt only for the incompatible item.
3. Never use negative numbers inside `clientInsets` (`clientInsets` with negative values makes the item `Unsupported`).

---

## 7. Production Recipes

### Recipe A: POSIX / SSH Terminal (`Ctrl+Insert` / `Shift+Insert`)
```json
{
  "id": "ssh-posix-terminals",
  "name": { "zh": "SSH 与 POSIX 终端适配", "en": "SSH & POSIX Terminals" },
  "description": {
    "zh": "在 Git Bash、PuTTY、Xshell、MobaXterm 中读取划词自动复制，并使用 Ctrl+Insert / Shift+Insert 复制粘贴，避免 Ctrl+C 中断进程。",
    "en": "Uses Ctrl+Insert / Shift+Insert and selection auto-copy without sending Ctrl+C."
  },
  "kind": "adapter",
  "apiVersion": 1,
  "match": {
    "process": ["mintty.exe", "putty.exe", "xshell.exe", "mobaxterm.exe", "wezterm-gui.exe"],
    "excludeWindowTitle": ["*Password*"]
  },
  "adapter": {
    "autoCopyMs": 100,
    "copyShortcut": "ctrl+insert",
    "pasteShortcut": "shift+insert",
    "editable": "client_cursors",
    "editableCursors": ["ibeam", "arrow"],
    "clientAreaOnly": true
  }
}
```

### Recipe B: Borderless Canvas / Design Tool (Suppress Hold & Top Chrome Drag)
```json
{
  "id": "design-canvas-apps",
  "name": { "zh": "设计画布类应用（仅禁用长按与标题栏）", "en": "Design Canvas Apps" },
  "description": {
    "zh": "关闭长按粘贴和无边框顶部标题栏区域误触，保留在文字图层内划选文本时的工具条。",
    "en": "Disables Hold triggers and custom titlebar noise while keeping drag selection inside text boxes."
  },
  "kind": "adapter",
  "apiVersion": 1,
  "match": {
    "process": ["figma.exe", "xmind.exe", "excalidraw.exe"]
  },
  "adapter": {
    "disableTriggers": ["hold"],
    "clientAreaOnly": true,
    "clientInsets": { "top": 44 },
    "pasteSettleMs": 220
  }
}
```

### Recipe C: Local Higher-Priority Override Within a Subscription
```json
{
  "id": "wt-override",
  "name": { "zh": "Windows Terminal 专属覆写", "en": "Windows Terminal Override" },
  "kind": "adapter",
  "priority": 10,
  "match": { "process": ["windowsterminal.exe"] },
  "adapter": {
    "copyShortcut": "ctrl+shift+c",
    "pasteShortcut": "ctrl+shift+v",
    "clientInsets": { "top": 40 }
  }
}
```

### Recipe D: Opaque UIA App with Delayed-Rendering Clipboard Contention (`pure_uia` + `allowDeferred`)
For apps whose UI Automation exposes no selection (e.g. custom diff viewers, Git GUIs, or Electron/native canvases) and where remote-desktop clipboard monitors cause immediate `Ctrl+C` capture to stall on drag release, switch to non-invasive deferred capture so the bar pops up immediately and only fetches the selection if the user clicks an action:
```json
{
  "id": "fork-git-client",
  "name": { "zh": "Fork Git 客户端（延迟取词优化）", "en": "Fork Git Client (Deferred Capture)" },
  "description": {
    "zh": "为 UIA 不可见且剪贴板共享易阻塞的客户端启用无感延迟取词，避免划选卡顿。",
    "en": "Enables non-invasive deferred capture for UIA-opaque views prone to clipboard contention."
  },
  "kind": "adapter",
  "apiVersion": 1,
  "match": { "process": ["fork.exe"] },
  "adapter": {
    "mode": "pure_uia",
    "allowDeferred": true
  }
}
```

---

## 8. Validation Checklist Before Publishing

1. Validate JSON syntax against `schema/mioclip.rules.v1.schema.json`.
2. Ensure manifest `id` and every rule `id` match `^[a-z0-9][a-z0-9._-]{1,63}$` and contain no duplicates.
3. Verify every `match` clause has at least one positive field (`process`, `windowClass`, or `windowTitle`).
4. Provide bilingual `{ "zh": "...", "en": "..." }` `name` and `description` so the `!` help popover explains the rule clearly to users.
5. Bump manifest `version` and `updatedAt` so existing subscribers receive updates on next startup sync.
