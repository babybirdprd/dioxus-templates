# Dioxus Templates Hub

Pre-configured [Dioxus](https://dioxuslabs.com/) templates with **Tailwind CSS** and **LLM prompts** for AI-assisted development.

## 🚀 Quick Start

1. Create a new repo from any template below
2. Copy the [Jules environment setup script](#jules-environment-setup) to your repo
3. Start coding with `dx serve`

---

## 📦 Templates

### Web (WASM Browser Apps)

| Template | Use Case | Create |
|----------|----------|--------|
| [dioxus-web-jumpstart](https://github.com/babybirdprd/dioxus-web-jumpstart) | Most web projects - routing, pages, styling included | [Use Template](https://github.com/babybirdprd/dioxus-web-jumpstart/generate) |
| [dioxus-web-barebones](https://github.com/babybirdprd/dioxus-web-barebones) | Minimal starter, learning, small experiments | [Use Template](https://github.com/babybirdprd/dioxus-web-barebones/generate) |
| [dioxus-web-workspace](https://github.com/babybirdprd/dioxus-web-workspace) | Large apps with shared component libraries | [Use Template](https://github.com/babybirdprd/dioxus-web-workspace/generate) |

**Ideas:** AI prompt library, code snippet manager, API playground, design token editor, regex tester

---

### Desktop (Native Apps)

| Template | Use Case | Create |
|----------|----------|--------|
| [dioxus-desktop-jumpstart](https://github.com/babybirdprd/dioxus-desktop-jumpstart) | Most desktop projects - full-featured native apps | [Use Template](https://github.com/babybirdprd/dioxus-desktop-jumpstart/generate) |
| [dioxus-desktop-barebones](https://github.com/babybirdprd/dioxus-desktop-barebones) | System tray apps, minimal utilities | [Use Template](https://github.com/babybirdprd/dioxus-desktop-barebones/generate) |
| [dioxus-desktop-workspace](https://github.com/babybirdprd/dioxus-desktop-workspace) | Large apps with plugin architecture | [Use Template](https://github.com/babybirdprd/dioxus-desktop-workspace/generate) |

**Ideas:** Local LLM chat interface, git repo manager, dotfiles manager, clipboard history, log viewer

---

### Fullstack (Server + Client)

| Template | Use Case | Create |
|----------|----------|--------|
| [dioxus-fullstack-jumpstart](https://github.com/babybirdprd/dioxus-fullstack-jumpstart) | Apps needing backend - auth, databases, APIs | [Use Template](https://github.com/babybirdprd/dioxus-fullstack-jumpstart/generate) |
| [dioxus-fullstack-barebones](https://github.com/babybirdprd/dioxus-fullstack-barebones) | Custom server structure | [Use Template](https://github.com/babybirdprd/dioxus-fullstack-barebones/generate) |
| [dioxus-fullstack-workspace](https://github.com/babybirdprd/dioxus-fullstack-workspace) | Large fullstack with shared types | [Use Template](https://github.com/babybirdprd/dioxus-fullstack-workspace/generate) |

**Ideas:** Personal CRM, waitlist page, webhook relay, short links, feature flags, uptime monitor

---

### Mobile (iOS/Android)

| Template | Use Case | Create |
|----------|----------|--------|
| [dioxus-mobile-jumpstart](https://github.com/babybirdprd/dioxus-mobile-jumpstart) | Most mobile projects | [Use Template](https://github.com/babybirdprd/dioxus-mobile-jumpstart/generate) |
| [dioxus-mobile-barebones](https://github.com/babybirdprd/dioxus-mobile-barebones) | Minimal mobile experiments | [Use Template](https://github.com/babybirdprd/dioxus-mobile-barebones/generate) |
| [dioxus-mobile-workspace](https://github.com/babybirdprd/dioxus-mobile-workspace) | Cross-platform shared code | [Use Template](https://github.com/babybirdprd/dioxus-mobile-workspace/generate) |

**Ideas:** Voice memo transcriber, workout logger, receipt scanner, grocery list, quick capture

---

## 🤖 Jules Environment Setup

Copy this script when using [Jules](https://jules.google.com/) to work on your Dioxus repos:

```bash
#!/bin/bash
# Jules Environment Setup for Dioxus Apps

rustup target add wasm32-unknown-unknown
cargo install dioxus-cli
npm install -g @tailwindcss/cli

# Verify
dx --version
```

---

## 📋 Template Selection Guide

| Sub-template | When to Use |
|--------------|-------------|
| **Jumpstart** | Most projects - includes routing, sample pages, styling |
| **Bare-Bones** | Learning, minimal experiments, quick utilities |
| **Workspace** | Large apps needing shared libraries between crates |

| Platform | When to Use |
|----------|-------------|
| **Web** | Browser apps - SPAs, dashboards, tools |
| **Desktop** | Native apps needing file system, system tray, local resources |
| **Fullstack** | Apps needing database, auth, server-side logic |
| **Mobile** | iOS/Android apps (requires Xcode/Android SDK) |

---

## 🛠️ All Templates Include

- ✅ Tailwind CSS pre-configured
- ✅ Dioxus Router
- ✅ LLM prompts (AGENTS.md) for AI coding assistants
- ✅ Git initialized

---

Made with 🦀 Rust + [Dioxus](https://dioxuslabs.com/)
