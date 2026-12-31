# Baton — Local Multi-AI Agent Orchestration & Group Chat Workspace

> **100% Free for Personal Use (Freeware) · 100% Local Privacy · Zero Extra API Fees**
>
> Coordinate your own **Gemini, ChatGPT, WorkBuddy, Antigravity, Muse, Grok Bot, DoubaoWork, and Codex/Claude CLI** side-by-side in one clean local workspace — in **Orchestrator Mode** or **Multi-Agent Group Chat PK Mode**.

[⬇️ Download Latest Windows Portable (v1.0.40)](https://github.com/wuhanwhite1979/baton-releases/releases/latest) · [🌐 Download & Subscribe Page](https://wuhanwhite1979.github.io/baton-releases/) · [💬 Community Discussions](https://github.com/wuhanwhite1979/baton-releases/discussions) · [🐛 Report Adapter Issue](https://github.com/wuhanwhite1979/baton-releases/issues)

---

## Why Baton?

- **No extra API bills**: Reuses your existing AI web sessions (direct attach to your Main Chrome or dedicated persistent Chrome profile) and local desktop/CLI agents.
- **Two Collaboration Modes**:
  - **Orchestrator Mode**: Pick any agent as conductor to break down tasks, dispatch to workers, review outputs, and report back cleanly.
  - **Group Chat / PK Mode**: Mention multiple agents at once (e.g. `@workbuddy @doubaowork debate and refine this poem across 3 rounds`) so they read each other's latest replies, critique, and iterate like peers in a group chat.
- **Seamless Upgrades**: All chat history, media attachments, and preferences live in `%LOCALAPPDATA%\Baton`. Upgrading to a new portable folder never loses your history.
- **Zero-Reinstall DOM Hot-Updates**: When AI web platforms redesign their UI, Baton can hot-sync updated `selectors.json` from this repository without losing your local toggles or ports.
- **100% Local Privacy**: Your chats, files, and cookies never leave your machine. Optional anonymous daily active count uses a random UUID only (zero IP, zero hardware ID, zero prompts) and can be turned off in **Settings → General**.

---

## 🔔 Never Miss an Adapter Fix or New Version ($0 Email Alerts)

Because Baton runs locally without forced account login, the best way to get notified when a new version or web-adapter fix drops is **GitHub's free native Release email alert**:

1. Click **Watch** (top-right of this page)
2. Select **Custom**
3. Check **Releases** → click **Apply**

You can also join our community channels for high-signal multi-AI prompts, adapter patches, and roadmap voting:
- **GitHub Discussions (Prompts & Q&A)**: https://github.com/wuhanwhite1979/baton-releases/discussions
- **Adapter Breakage / New Agent Requests**: https://github.com/wuhanwhite1979/baton-releases/issues
- **Discord Community**: Coming soon (link updates automatically via `manifest.json`)


---

## Quick Start (Windows 10 / 11)

1. Download `baton-win64-portable-v1.0.40.zip` from **[Releases](https://github.com/wuhanwhite1979/baton-releases/releases/latest)**.
2. Extract to any folder (do not run directly inside the zip).
3. Double-click **`一键启动Baton.bat`** — your browser opens the Baton console automatically.
4. Click **Settings → Agents & Connections** to connect your Main Chrome or launch your local AI apps.

---

## Supported Agents

| Agent | Type | Highlights |
| --- | --- | --- |
| **Gemini Web / Gemini Desktop** | Browser CDP / Native UIA | Orchestrator, model & thinking level control, media |
| **ChatGPT Web / ChatGPT Desktop** | Browser CDP / Electron CDP | Reasoning toggle, image capture & forwarding |
| **WorkBuddy (Global / CN)** | Desktop CDP | Local coding & automation worker |
| **Antigravity** | Desktop CDP | Model & effort switching, local coding worker |
| **DoubaoWork (豆包工作)** | Desktop CDP | Chinese & bilingual writing / research peer |
| **Muse Web** | Browser CDP | Web agent with remote permission approval card |
| **Grok Bot** | Desktop CDP | Fast research & ideation peer |
| **Codex CLI / Claude Code / Custom CLI** | Local CLI Subprocess | Extensible via `cli-agents.json` templates |

---

## Transparency & Licensing

Baton is distributed as **Freeware** (compiled runtime bundle) for personal use during public beta. This public repository hosts releases, static `manifest.json` / `selectors.json` hot-updates, community templates, and issue tracking. Built on MIT / Apache-2.0 open-source components (Node.js, Express, Playwright Core, ws).
