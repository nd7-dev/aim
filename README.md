<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/aim-lockup-transparent-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="assets/aim-lockup-transparent-light.svg" />
    <img alt="Aim — Agent Interface Multiplexer" src="assets/aim-lockup-transparent-dark.svg" width="240" />
  </picture>
</p>

<h3 align="center">Agent Interface Multiplexer</h3>
<p align="center">
  Modal. Recursive. Composable.<br />
  <a href="https://nd7.dev/aim">nd7.dev/aim</a> · Built by <a href="https://github.com/nd7-dev">nd7</a>
</p>

---

**Aim** is a native macOS, Metal-accelerated terminal workspace built for orchestrating multiple AI coding agents, shells, and sandboxed execution environments side by side.

## Highlights (Canary)

- **Chrome-style session persistence & automatic restoration** — sessions, windows, split layouts, working directories, Seatbelt sandboxes, terminal scrollback (silently restored), and coding agents (`claude --resume`, `codex resume`, `gemini --resume`, `opencode --session`, `agy --resume`) automatically survive `aimd` restarts, upgrades, crashes, and macOS reboots, with one-click **Restart & Restore** in both the Menu Bar and Aim.app plus `aim server restart` / `aim server snapshot`.
- **Smooth configurable GPU cursor animations** — 4-corner spring-interpolated Metal cursor rendering (`off` / `glide` / `smear` / `comet`) with `CADisplayLink` pacing, macOS Reduce Motion support, live Settings preview, and `[terminal]` `config.toml` tuning.
- **Remote file & image attachment uploads (`file.upload`)** — drag-and-drop files or paste screenshots directly into remote Aim Roam panes (or run `aim upload`), streaming chunks securely over QUIC/SSH-Mux into per-block remote staging with automatic path insertion.
- **Aim Roam (remote workspaces)** — SSH-bootstrapped QUIC (`aim-roam/1`) with automatic `yamux` SSH-Mux fallback, multi-machine sidebar with RTT/transport chips, Fleet Shadow Cache (`aim @all ls`), and seamless Wi-Fi/5G roaming.
- **Aim agent skill & layout CLI (`aim skill`, `focus`, `zoom`, `resize`, `swap`)** — `nd7 init` and guided onboarding automatically install the progressive-disclosure Aim skill stub across Claude Code, Codex, Antigravity (`agy`), OpenCode, and Gemini CLI so coding agents can create and modify sessions/panes safely and escalate cross-block access via `nd7 mcp`.
- **Sparkle 2 automatic updates & guided onboarding** — signed in-app updates via `nd7.dev/aim/appcast.xml`, first-run agent auto-detection with 1-click CLI/MCP/skill setup, and `aim doctor` environment diagnostics.
- **Native Metal terminal renderer** backed by `nd7-render` and `libnd7term` (full Unicode, Arabic/RTL & CJK shaping, OpenType programming ligatures, Nerd Fonts, frosted-glass translucency, 44 bundled themes, and `~/.config/aim/config.toml` hot reload).
- **Persistent sessions & splits (`aimd`)** — sessions survive app restarts; manage windows, splits, labels, and folding via the sidebar, `⌘P` Unified Command Palette, Activity Inbox (`⌘.`), or the `aim` CLI.
- **Live agent awareness** — automatic foreground process badges, 5-state attention rollup (`blocked`, `working`, `done`, `idle`), and native macOS notifications (`OSC 9`/`777` + agent lifecycle hooks).
- **Kernel sandbox & interactive F6 permission approvals** — sandboxed blocks with Seatbelt floor protection, MCP permission tools (`nd7 mcp`), prompt-injection-resistant inline pane approval banners, and interactive macOS notification actions (**Allow Once** / **Allow Session** / **Deny**).
- **Multi-agent hook, MCP & skill integration** — one-command `nd7 init` for Claude Code (including `CLAUDE_CONFIG_DIR` profiles), Codex, Antigravity (`agy`), OpenCode, and Gemini CLI.

## Install (macOS Apple Silicon)

### Homebrew (recommended)

```bash
brew install --cask nd7-dev/tap/aim
```

### Standalone installer

```bash
curl -fsSL https://nd7.dev/install.sh | sh
```

Both install **Aim.app** (Apple Developer ID signed, notarized, with Sparkle 2 automatic updates) and add `aim` and `nd7` to your `PATH`.

### Direct download

1. Download **`Aim-0.1.0-canary.14-arm64.dmg`** (or `.zip`) from [GitHub Releases](https://github.com/nd7-dev/aim/releases).
2. Open the DMG and drag **Aim.app** into **Applications**.
3. Launch **Aim** — the guided first-run setup detects your coding agents and wires hooks, `nd7 mcp`, the Aim agent skill, and the `aim`/`nd7` CLIs in one click (or run `aim doctor` anytime):
   ```bash
   nd7 init claude codex agy opencode gemini --no-alias
   ```

## Release Components (`v0.1.0-canary.14`)

| Component | Repository | Tag |
| :--- | :--- | :--- |
| App, daemon, CLI & renderer | [`nd7-dev/nd7-core`](https://github.com/nd7-dev/nd7-core/tree/v0.1.0-canary.14) | `v0.1.0-canary.14` |
| Headless VT core | [`nd7-dev/libnd7term`](https://github.com/nd7-dev/libnd7term/tree/v0.1.0-canary.1) | `v0.1.0-canary.1` |
| macOS distribution & releases | `nd7-dev/aim` | `v0.1.0-canary.14` |

## Configuration

Aim reads `~/.config/aim/config.toml` and reloads changes live (theme, font, opacity, blur radius, animations, notifications, and keybindings).

## License

Aim and its underlying Rust libraries (`nd7-core`, `aimd`, `nd7-render`, `nd7-proto`, `nd7term`, and `nd7term-vt-abi`) are open source under the [MIT License](LICENSE).
