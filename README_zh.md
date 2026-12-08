# 小黑 OmniBox — 开源 AI 知识库

**小黑 OmniBox** 是一款开源 AI 知识库与跨平台个人知识管理（PKM）工具：一站式收藏网页、微信、小红书、B 站长视频、PDF 论文与文档，用 AI 自动总结并支持带原文溯源的智能问答，支持 Docker 开源自部署。

[官方网站](https://www.omnibox.pro/zh-cn/) · [帮助文档](https://www.omnibox.pro/docs/zh-cn/) · [客户端下载](https://www.omnibox.pro/zh-cn/download) · [本地部署指南](https://www.omnibox.pro/docs/zh-cn/deploy) · [English](./README.md)

[![omnibox-web](https://img.shields.io/github/v/release/import-ai/omnibox-web?color=brightgreen&label=Web&sort=semver)](https://github.com/import-ai/omnibox-web/releases)
[![omnibox-backend](https://img.shields.io/github/v/release/import-ai/omnibox-backend?color=blue&label=Backend&sort=semver)](https://github.com/import-ai/omnibox-backend/releases)
[![omnibox-wizard](https://img.shields.io/github/v/release/import-ai/omnibox-wizard?color=orange&label=Wizard&sort=semver)](https://github.com/import-ai/omnibox-wizard/releases)
[![omnibox-browser-extension](https://img.shields.io/github/v/release/import-ai/omnibox-browser-extension?color=yellow&label=Browser%20Extension&sort=semver)](https://github.com/import-ai/omnibox-browser-extension/releases)
[![License](https://img.shields.io/github/license/import-ai/omnibox)](./LICENSE)

<img width="923" height="620" alt="小黑 OmniBox 开源 AI 知识库界面预览" src="https://github.com/user-attachments/assets/35dad1b4-5652-4f2f-8eac-38c49da0545f" />

> “小黑”取自《爱情公寓》中的“楼下小黑”。

## 核心能力对比

小黑 OmniBox 面向跨平台收藏夹整理、个人知识管理与私有化部署场景，把分散在各平台的内容统一沉淀为可检索、可问答的个人知识库。

| 能力模块 | 核心功能 | 开源自部署 | 云端服务（[omnibox.pro](https://www.omnibox.pro/zh-cn/)） |
| --- | --- | :---: | :---: |
| **跨平台网页剪藏** | 通过 Chrome、Edge、Firefox、Safari 浏览器扩展一键收藏网页正文、选中区域与公开内容 | ✅ | ✅ |
| **AI 总结与溯源问答（RAG）** | 基于个人知识库与互联网检索进行智能问答和写作，回答附带原文引用溯源 | ✅（支持 OpenAI 兼容接口 / Ollama 离线） | ✅（托管模型 + Agent 2.1） |
| **Markdown 编辑与知识整理** | 支持公式、脑图、流程图、时序图、甘特图、五线谱等富文本渲染，以及目录与标签管理 | ✅ | ✅ |
| **PDF 论文解析与长视频 AI 总结** | 支持 PDF 论文、Word、PPT、图片、音频及 B 站 / 小红书 / YouTube 长视频解析与 AI 总结 | 规划简化版 | ✅ |
| **移动端与微信文件防过期** | iOS / Android 客户端（闪记语音与文字、系统分享直存）及微信助手 / QQ 助手 / ClawBot，避免聊天文件过期 | 可通过 [Open API](https://www.omnibox.pro/docs/zh-cn/open-api) 对接 | ✅ |
| **团队空间与权限分享** | 多租户、团队空间、权限管理、文档 / 文件夹 / Agent 公开分享、暗色模式、多语言与 Open API | ✅ | ✅ |

详细差异请查看 [本地部署与云端服务差异说明](https://www.omnibox.pro/docs/zh-cn/deploy#deploy-diff)。

## 快速开始

### Docker 一键自部署

使用 Docker Compose 在自己的服务器或私有云中部署小黑 OmniBox 开源版：

```shell
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/import-ai/omnibox.git
cd omnibox
cp example.env .env
docker compose -f compose.yaml -f compose/deps.yaml up -d
```

1. 访问 `http://<服务器 IP>:8080` 注册首个账号（本地测试验证码可在 `http://<服务器 IP>:8025` 查看）。
2. 按需在 `.env` 中配置向量模型、对话模型（支持 OpenAI 兼容接口或 Ollama 完全离线运行）与 `OBB_S3_PUBLIC_ENDPOINT`，修改后重新执行 `docker compose -f compose.yaml -f compose/deps.yaml up -d`。
3. 完整步骤与参数说明见 [本地部署文档](https://www.omnibox.pro/docs/zh-cn/deploy)。

### 在线云端服务

无需部署，直接访问 [小黑 OmniBox 官网](https://www.omnibox.pro/zh-cn/)，支持邮箱、微信、Google 与 Apple 账号登录。

## 全端下载入口

| 平台 | 获取方式 |
| --- | --- |
| **Web 与桌面端（PWA）** | [小黑 OmniBox Web](https://www.omnibox.pro/zh-cn/)（支持通过 Chrome、Edge、Safari 安装为桌面 / 移动端 PWA，见 [下载与安装说明](https://www.omnibox.pro/docs/zh-cn/download)） |
| **浏览器扩展** | [Chrome](https://chromewebstore.google.com/detail/save-to-omnibox/gckiocdfdaofgabchobljcdimjieookl) · [Edge](https://microsoftedge.microsoft.com/addons/detail/save-to-omnibox/ogmfmoeombhahmccbbepdaopgopijpon) · [Firefox](https://addons.mozilla.org/en-US/firefox/addon/save-to-omnibox/) · [Safari（macOS）](https://apps.apple.com/cn/app/%E5%B0%8F%E9%BB%91-omnibox-for-safari/id6755945587)（[安装文档](https://www.omnibox.pro/docs/zh-cn/browser-extension)） |
| **移动端 App** | [App Store（iOS）](https://apps.apple.com/cn/app/id6758195223) · [Google Play](https://play.google.com/store/apps/details?id=pro.omnibox.omnibox) · [各应用商店下载页（华为 / 小米 / vivo / 应用宝等）](https://www.omnibox.pro/zh-cn/download) |

## 仓库结构

本仓库通过 Docker Compose 与 Git 子模块汇总小黑 OmniBox 开源服务：

- `web/` → [import-ai/omnibox-web](https://github.com/import-ai/omnibox-web) — Web 前端
- `backend/` → [import-ai/omnibox-backend](https://github.com/import-ai/omnibox-backend) — 核心后端与权限服务（NestJS）
- `wizard/` → [import-ai/omnibox-wizard](https://github.com/import-ai/omnibox-wizard) — 内容解析、向量索引与 RAG 问答服务（Python）
- `client/browser-extension/` → [import-ai/omnibox-browser-extension](https://github.com/import-ai/omnibox-browser-extension) — 多浏览器剪藏扩展

## 本地开发

```shell
git clone --recurse-submodules https://github.com/import-ai/omnibox.git
cd omnibox
cp example.env .env
bash scripts/dev.sh up -d --build
```

## 迭代计划

- [x] Agent、文件夹、文档公开分享
- [x] 微信助手
- [x] Open API
- [x] 移动端 APP
- [ ] 订阅

## 开源协议

小黑 OmniBox 基于 [Apache License 2.0](./LICENSE) 开源。

## Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=import-ai/omnibox&type=date&legend=top-left)](https://star-history.dera.page/#import-ai/omnibox&type=date&legend=top-left)
