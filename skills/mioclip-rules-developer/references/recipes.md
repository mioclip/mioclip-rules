# Production Rule Recipes

## Recipe A: POSIX / SSH Terminal (`Ctrl+Insert` / `Shift+Insert`)

```json
{
  "id": "ssh-posix-terminals",
  "name": { "zh": "SSH 与 POSIX 终端适配", "en": "SSH & POSIX Terminals" },
  "description": {
    "zh": "在 Git Bash、PuTTY、Xshell、MobaXterm 中读取划词自动复制，并使用 Ctrl+Insert / Shift+Insert 复制粘贴，避免 Ctrl+C 中断进程。",
    "en": "Uses Ctrl+Insert / Shift+Insert and selection auto-copy without sending Ctrl+C."
  },
  "kind": "adapter",
  "platforms": ["windows"],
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

## Recipe B: Borderless Canvas / Design Tool (Suppress Hold & Top Chrome Drag)

```json
{
  "id": "design-canvas-apps",
  "name": { "zh": "设计画布类应用（仅禁用长按与标题栏）", "en": "Design Canvas Apps" },
  "description": {
    "zh": "关闭长按粘贴和无边框顶部标题栏区域误触，保留在文字图层内划选文本时的工具条。",
    "en": "Disables Hold triggers and custom titlebar noise while keeping drag selection inside text boxes."
  },
  "kind": "adapter",
  "platforms": ["windows"],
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

## Recipe C: Higher-Priority Override Within a Subscription

```json
{
  "id": "wt-override",
  "name": { "zh": "Windows Terminal 专属覆写", "en": "Windows Terminal Override" },
  "kind": "adapter",
  "platforms": ["windows"],
  "priority": 10,
  "match": { "process": ["windowsterminal.exe"] },
  "adapter": {
    "copyShortcut": "ctrl+shift+c",
    "pasteShortcut": "ctrl+shift+v",
    "clientInsets": { "top": 40 }
  }
}
```

## Recipe D: Opaque UIA App with Delayed-Rendering Clipboard Contention (`pure_uia` + `allowDeferred`)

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
  "platforms": ["windows"],
  "apiVersion": 1,
  "match": { "process": ["fork.exe"] },
  "adapter": {
    "mode": "pure_uia",
    "allowDeferred": true
  }
}
```

## Recipe E: macOS Application / Terminal Adapter (Bundle ID + Process OR Match)

On macOS, `windowClass` matches the **lowercased App Bundle ID** and `process` matches the **lowercased app/process name**. Matching both via an OR-clause array keeps rules resilient across versions and launchers:

```json
{
  "id": "macos-terminals-example",
  "name": { "zh": "macOS 终端模拟器增强取词", "en": "macOS Terminal Emulators" },
  "description": {
    "zh": "对 macOS 主流终端启用积极剪贴板取词回退并标记为可编辑，稳定支持复制与粘贴。",
    "en": "Enables aggressive clipboard fallback and editable paste handling across common macOS terminals."
  },
  "kind": "adapter",
  "platforms": ["macos"],
  "apiVersion": 1,
  "match": [
    {
      "windowClass": [
        "com.apple.terminal",
        "com.googlecode.iterm2",
        "com.mitchellh.ghostty"
      ]
    },
    {
      "process": ["terminal", "iterm2", "ghostty"]
    }
  ],
  "adapter": {
    "mode": "aggressive",
    "copyShortcut": "ctrl+c",
    "editable": "always",
    "pasteSettleMs": 60
  }
}
```

> Tip: For macOS GPU/TUI terminals that auto-copy on selection release (such as Herdr), combine `"uia": "skip"` with `"autoCopyMs": 350` so MioClip reads the selection without triggering AX queries or sending copy shortcuts.
