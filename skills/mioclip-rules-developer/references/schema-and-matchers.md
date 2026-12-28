# Manifest Schema, Window Matchers & Adapter Primitives

## 1. Top-Level Manifest Structure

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
| `schema` | `string` | Yes | Must be `"mioclip.rules/v1"` |
| `id` | `string` | Yes | Pattern `^[a-z0-9][a-z0-9._-]{1,63}$` (unique subscription ID; never use `"mioclip-official"` for third-party packs) |
| `name` | `string \| { zh?, en? }` | Yes | Display title (bilingual object recommended) |
| `description` | `string \| { zh?, en? }` | No | Shown on subscription card subtitle |
| `author` | `string` | No | Author or maintainer name |
| `homepage` | `string` | No | Repository or documentation URL |
| `version` | `string` | Yes | Semantic or incremental version string (e.g. `"1.2.0"`) |
| `updatedAt` | `string` | No | ISO-8601 timestamp |
| `minAppVersion` | `string` | No | Minimum MioClip version required for the entire manifest (e.g. `"0.1.0"`) |
| `ttlSec` | `integer` | No | Suggested auto-sync cache TTL in seconds (`min: 60`; runtime clamps `[300, 604800]`, default `43200`) |
| `platforms` | `("windows" \| "macos" \| "linux")[]` | No | Default target platforms inherited by rules that omit item-level `platforms` |
| `rules` | `RuleItem[]` | Yes | Array of rule objects |

---

## 2. Common `RuleItem` Fields

| Field | Type | Required | Default | Description |
| :--- | :--- | :---: | :---: | :--- |
| `id` | `string` | Yes | — | Unique within manifest; matches `^[a-z0-9][a-z0-9._-]{1,63}$` |
| `name` | `string \| { zh?, en? }` | Yes | — | Rule display name |
| `description` | `string \| { zh?, en? }` | No | — | Detailed explanation shown inside the `!` help popover |
| `kind` | `"website" \| "app" \| "adapter"` | Yes | — | Category of rule behavior |
| `platforms` | `("windows" \| "macos" \| "linux")[]` | No | All OSes (`website`) / `["windows"]` (`app`/`adapter`) | Restricts this rule to specific OSes (overrides manifest-level `platforms`) |
| `apiVersion` | `integer` | No | `1` | Rule primitive API version (`> 1` flags item `UpgradeRequired` cleanly without breaking older rules) |
| `minAppVersion` | `string` | No | — | Per-item minimum MioClip version |
| `enabledByDefault` | `boolean` | No | `true` | Default toggle state when user installs the subscription |
| `priority` | `integer` | No | `0` | Higher numbers take precedence when multiple rules match |

### Kind 1: `website`
Uses `patterns: string[]` (does not use `match` or `adapter`):
- Exact host: `"figma.com"` (does **not** match `docs.figma.com`)
- All subdomains + apex: `"*.github.com"`
- Path glob: `"github.com/*/edit/*"`
- Exception whitelist: `"!docs.figma.com"`
- Regex: `"regex:.*notion\\.site/p/.*"`

### Kind 2: `app`
Uses `match` + `mode`:
- `"disabled"`: Completely silent (no popup on selection, double-click, or hold; global hotkey still works).
- `"pure_uia"`: Non-invasive UI Automation capture (**无感取词 / Non-invasive**). Strictly forbids automatic `Ctrl+C` on mouse release; if UIA yields no text on a text drag, shows toolbar with deferred capture until a button is clicked.
- `"aggressive"`: Forces clipboard copy shortcut fallback on selection even if global clipboard fallback is disabled or the cursor is non-standard.

### Kind 3: `adapter`
Uses `match` + `adapter: { ... }` (and optional `adapter.mode`).

---

## 3. Window Matching Specification (`match`)

`match` accepts **either a single clause object or an array of OR-clauses** (`clause1 || clause2 || ...`).
Inside a single clause, all non-empty positive conditions are **AND-ed**, and all non-empty negative `exclude*` conditions **must NOT match**.
> Every clause must specify **at least one positive condition** (`process`, `windowClass`, or `windowTitle`). Pure negative clauses are rejected as invalid.

| Field | Matches Against | Syntax |
| :--- | :--- | :--- |
| `process` | Windows executable basename (`code.exe`, case-insensitive, `.exe` optional) or macOS lowercased app/process name (`terminal`, `path finder`) | Exact or `*` / `?` glob (`"mobaxterm_personal*.exe"`) |
| `windowClass` | Windows: Win32 window class or root ancestor class (lowercased); macOS: **lowercased App Bundle ID** (`com.apple.finder`, `com.googlecode.iterm2`) | Exact or glob (`"chrome_widgetwin_*"`) |
| `windowTitle` | Window title or root window title | Exact or glob (`"*Password*"`) |
| `excludeProcess` | Rejects clause if process matches | Exact or glob |
| `excludeWindowClass` | Rejects clause if window/root class (Windows) or bundle ID (macOS) matches | Exact or glob |
| `excludeWindowTitle` | Rejects clause if title matches | Exact or glob |

---

## 4. Deep Adapter Primitives Reference (`adapter`)

| Field | Type | Default | What It Controls |
| :--- | :--- | :--- | :--- |
| `mode` | `"disabled" \| "pure_uia" \| "aggressive"` | — | Capture strategy mode override |
| `uia` | `"default" \| "skip"` | `"default"` | `"skip"` skips Windows UIA / macOS AX tree queries (crucial for custom GPU/TUI canvases like GPUI/terminals) |
| `editable` | `"default" \| "always" \| "never" \| "win32_edit_only" \| "client_cursors"` | `"default"` | How Hold/Double-Click determines whether paste actions should appear (`"never"` also applies when hovering child/preview windows) |
| `editableCursors` | `("ibeam" \| "arrow" \| "hidden" \| "custom")[]` | `[]` | Allowed Win32 cursor shapes when `editable: "client_cursors"` |
| `clientAreaOnly` | `boolean` | `false` | Requires `WM_NCHITTEST == HTCLIENT` so title bars, borders, and resize grips are excluded from Hold/Double-Click |
| `clientInsets` | `{ top?, right?, bottom?, left? }` | `{0,0,0,0}` | Logical 96-DPI px insets (automatically scaled by `GetDpiForWindow`). Suppresses **non-IBeam** gestures in custom borderless title bars/edges while still allowing real `I-Beam` search boxes |
| `disableTriggers` | `("drag" \| "double_click" \| "shift_click" \| "hold")[]` | `[]` | Selectively suppresses specific gesture types (e.g. `["hold", "double_click"]` in drawing/CAD/board apps) |
| `suppressNonIbeam` | `boolean` | `false` | Ignores all drag/selection gestures when cursor is not `I-Beam` (also checked across start/trigger/end windows) |
| `cursorExempt` | `boolean` | `false` | Allows clipboard fallback & deferred capture even when app draws custom non-standard cursor handles (e.g. PDF readers, WPS) |
| `allowCtrlC` | `boolean` | `true` | Set `false` to prevent any automatic or on-demand copy keystroke injection (critical for TUI/terminals) |
| `copyShortcut` | `"ctrl+c" \| "ctrl+insert" \| "ctrl+shift+c" \| "none"` | `"ctrl+c"` | Keystroke used for clipboard capture and `before: copy` extension steps (`"ctrl+c"` maps to `Cmd+C` on macOS) |
| `pasteShortcut` | `"ctrl+v" \| "shift+insert" \| "ctrl+shift+v"` | `"ctrl+v"` | Keystroke used for built-in Paste, `after: paste-result`, `paste-plain`, and `mioclip.paste()` (`"ctrl+v"` maps to `Cmd+V` on macOS) |
| `pasteSettleMs` | `integer` (`10..2000`) | `150` | Delay before restoring original clipboard after injecting a paste shortcut |
| `allowDeferred` | `boolean` | `true` | Set `false` to disallow empty deferred toolbars when UIA/clipboard yields no selection |
| `autoCopyMs` | `integer` | — | Window (ms) after mouse release to read terminal auto-copy clipboard updates without injecting keys |
| `stagedWriteMs` | `integer` | — | Extra settle wait (ms) for apps that write clipboard formats in multiple stages |
| `preferPlace` | `"auto" \| "below" \| "above"` | `"auto"` | Preferred toolbar anchor relative to selection (use `"below"` to avoid Word/WPS top mini-toolbars) |
| `isBrowser` | `boolean` | `false` | Marks matched app as a web browser for URL rule filtering |
| `addressBarIds` | `string[]` | `[]` | UIA `AutomationId` candidates for reading the active browser address bar |
| `titleSuffixes` | `string[]` | `[]` | Window title app-name suffixes stripped before title-based URL rule matching |
