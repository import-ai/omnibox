# OmniBox — Open-Source AI Knowledge Base

**OmniBox** is an open-source AI knowledge base and self-hosted second brain. Collect web pages, videos, PDFs, and notes in one place, summarize content, chat with citations, and self-host via Docker.

[Website](https://www.omnibox.pro/en/) · [Documentation](https://www.omnibox.pro/docs/) · [Downloads](https://www.omnibox.pro/en/download) · [Self-Host Guide](https://www.omnibox.pro/docs/deploy) · [简体中文](./README_zh.md)

[![omnibox-web](https://img.shields.io/github/v/release/import-ai/omnibox-web?color=brightgreen&label=Web&sort=semver)](https://github.com/import-ai/omnibox-web/releases)
[![omnibox-backend](https://img.shields.io/github/v/release/import-ai/omnibox-backend?color=blue&label=Backend&sort=semver)](https://github.com/import-ai/omnibox-backend/releases)
[![omnibox-wizard](https://img.shields.io/github/v/release/import-ai/omnibox-wizard?color=orange&label=Wizard&sort=semver)](https://github.com/import-ai/omnibox-wizard/releases)
[![omnibox-browser-extension](https://img.shields.io/github/v/release/import-ai/omnibox-browser-extension?color=yellow&label=Browser%20Extension&sort=semver)](https://github.com/import-ai/omnibox-browser-extension/releases)
[![License](https://img.shields.io/github/license/import-ai/omnibox)](./LICENSE)

<img width="923" height="620" alt="OmniBox open-source AI knowledge base interface" src="https://github.com/user-attachments/assets/35dad1b4-5652-4f2f-8eac-38c49da0545f" />

## Core Capabilities

OmniBox (小黑) serves as an open-source read-it-later alternative, web clipper, and RAG-powered personal knowledge management (PKM) hub. Collect first, then ask.

| Capability | What It Does | Self-Hosted (Open Source) | Cloud ([omnibox.pro](https://www.omnibox.pro/en/)) |
| --- | --- | :---: | :---: |
| **Web Clipper & Read-it-Later** | Save full web pages, selected regions, and public posts via Chrome, Edge, Firefox, and Safari extensions | ✅ | ✅ |
| **AI Summary & Citation Q&A (RAG)** | Vector search and AI Q&A grounded in your knowledge base and the web, with source citations | ✅ (OpenAI-compatible / Ollama offline) | ✅ (Managed models + Agent 2.1) |
| **Markdown Editor & PKM** | Rich Markdown editing and rendering: formulas, mind maps, flowcharts, sequence diagrams, Gantt charts, and music notation | ✅ | ✅ |
| **PDF, Document & Video Parsing** | End-to-end parsing, indexing, and AI summarization for PDF papers, Word, PPT, images, audio, and online videos | Planned (simplified) | ✅ |
| **Mobile & IM Capture** | iOS / Android apps (Flash voice & text capture, system share sheet) and WeChat / QQ / ClawBot assistants | Via [Open API](https://www.omnibox.pro/docs/open-api) | ✅ |
| **Team Spaces & Sharing** | Multi-tenancy, spaces, permissions, public sharing of docs/folders/agents, dark mode, i18n, and Open API | ✅ | ✅ |

See [Self-Hosted vs. Cloud](https://www.omnibox.pro/docs/deploy#deploy-diff) for detailed deployment differences.

## Quick Start

### Self-Host with Docker

Deploy the open-source stack on your own server with Docker Compose:

```shell
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/import-ai/omnibox.git
cd omnibox
cp example.env .env
docker compose -f compose.yaml -f compose/deps.yaml up -d
```

1. Open `http://<your-server-ip>:8080` to register your first account (local verification emails are viewable at `http://<your-server-ip>:8025`).
2. Configure your LLM, embedding model (OpenAI-compatible APIs or Ollama for offline use), and `OBB_S3_PUBLIC_ENDPOINT` in `.env`, then rerun `docker compose -f compose.yaml -f compose/deps.yaml up -d`.
3. Follow the full [Local Deployment Guide](https://www.omnibox.pro/docs/deploy) for production configuration.

### Managed Cloud Service

Prefer not to self-host? Start directly on [omnibox.pro](https://www.omnibox.pro/en/) with Email, Google, Apple, or WeChat sign-in.

## Clients & Downloads

| Platform | Entry |
| --- | --- |
| **Web & Desktop (PWA)** | [OmniBox Web](https://www.omnibox.pro/en/) (installable as a desktop/mobile PWA via Chrome, Edge, or Safari; see [Download Guide](https://www.omnibox.pro/docs/download)) |
| **Browser Extensions** | [Chrome](https://chromewebstore.google.com/detail/save-to-omnibox/gckiocdfdaofgabchobljcdimjieookl) · [Edge](https://microsoftedge.microsoft.com/addons/detail/save-to-omnibox/ogmfmoeombhahmccbbepdaopgopijpon) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/save-to-omnibox/) · [Safari (macOS)](https://apps.apple.com/app/id6755945587) ([Setup Docs](https://www.omnibox.pro/docs/browser-extension)) |
| **Mobile Apps** | [App Store (iOS)](https://apps.apple.com/app/id6758195223) · [Google Play (Android)](https://play.google.com/store/apps/details?id=pro.omnibox.omnibox) · [All Download Channels](https://www.omnibox.pro/en/download) |

## Repository Structure

This repository coordinates the open-source OmniBox services via Docker Compose and Git submodules:

- `web/` → [import-ai/omnibox-web](https://github.com/import-ai/omnibox-web) — Web frontend
- `backend/` → [import-ai/omnibox-backend](https://github.com/import-ai/omnibox-backend) — Core API & data service (NestJS)
- `wizard/` → [import-ai/omnibox-wizard](https://github.com/import-ai/omnibox-wizard) — Content parsing, vector indexing & RAG AI service (Python)
- `client/browser-extension/` → [import-ai/omnibox-browser-extension](https://github.com/import-ai/omnibox-browser-extension) — Cross-browser web clipper

## Local Development

```shell
git clone --recurse-submodules https://github.com/import-ai/omnibox.git
cd omnibox
cp example.env .env
bash scripts/dev.sh up -d --build
```

## Roadmap

- [x] Agent, folder, and document public sharing
- [x] WeChat Bot
- [x] Open API
- [x] Mobile APP
- [ ] RSS Subscription

## License

OmniBox is licensed under the [Apache License 2.0](./LICENSE).

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=import-ai/omnibox&type=date&legend=top-left)](https://star-history.dera.page/#import-ai/omnibox&type=date&legend=top-left)
