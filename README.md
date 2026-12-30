# Hi, I’m bw 👋

I build tools that make everyday development a little smoother.

### What I’m building

**[CresoEdit](https://github.com/cresohq/cresoedit)** is an open-source
code editor for macOS, Linux, and Windows that I’m building in Rust. It brings
editing, Git, a terminal, and your choice of coding agent into one workspace.

[Download the latest release](https://github.com/cresohq/cresoedit/releases/latest):

- **macOS:** Apple Silicon
- **Linux:** AppImage, `.deb` or `.tar.gz` for x86_64 and ARM64
- **Windows (preview):** installer or portable ZIP for x64

![CresoEdit with a Rust file open and Codex docked beside the editor](https://raw.githubusercontent.com/cresohq/cresoedit/main/docs/media/workspace.webp)

I also built **[auto-basic-auth](https://github.com/bwfront/auto-basic-auth)**,
a browser extension that handles HTTP Basic and Digest Auth without
interrupting you with login popups.

### Open source contributions

Upstreamed while building CresoEdit:

- **[gpui-kit](https://github.com/longbridge/gpui-kit)**, a Rust UI kit that
  CresoEdit's own kit grew out of: very long lines shaped only where they are visible
  ([#4348](https://github.com/longbridge/gpui-kit/pull/4348)), fast soft-wrap
  resizing for JetBrains Mono
  ([#4572](https://github.com/longbridge/gpui-kit/pull/4572)) and for lines with
  arrows, key symbols and box drawing
  ([#4573](https://github.com/longbridge/gpui-kit/pull/4573)), indent guides
  through blank and wrapped lines
  ([#4485](https://github.com/longbridge/gpui-kit/pull/4485)), a highlighted
  indent guide for the block at the cursor
  ([#4488](https://github.com/longbridge/gpui-kit/pull/4488)), Cmd-hover and
  Cmd-click in inactive windows on macOS
  ([#4489](https://github.com/longbridge/gpui-kit/pull/4489)), tooltips without
  a window re-render on press ([#4475](https://github.com/longbridge/gpui-kit/pull/4475)),
  `TextViewState::is_parsing` ([#4474](https://github.com/longbridge/gpui-kit/pull/4474)),
  and an `indent_tab_size` getter ([#4473](https://github.com/longbridge/gpui-kit/pull/4473))
- **[gpui-fast](https://github.com/longbridge/gpui-fast)**, GPUI with retained
  rendering: mouse press and release no longer redraw every view in the window
  ([#246](https://github.com/longbridge/gpui-fast/pull/246)), and menus fall back
  into the window instead of crashing when the driver rejects a popup surface
  on Linux ([#292](https://github.com/longbridge/gpui-fast/pull/292))

Browser features for **[Ardia](https://github.com/ardia-browser/ardia)**, a free
Chromium browser with a sidebar:

- ⌥↩ in the command bar opens a URL in Split View
  ([#1142](https://github.com/ardia-browser/ardia/pull/1142))
- ⌘W closes all Shift-selected sidebar tabs
  ([#1165](https://github.com/ardia-browser/ardia/pull/1165))
- Borderless page frame, and no frame in full screen when tabs are hidden
  ([#1181](https://github.com/ardia-browser/ardia/pull/1181))
