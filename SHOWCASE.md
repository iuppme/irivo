# irivo — technical showcase

**From self to everywhere.**

irivo is a personal browser project focused on a quiet, frameless browsing experience, organized tabs and folders, Chromium-compatible extensions, and independently configurable AI agent cards.

## Preview availability

| Platform | Current development status |
| --- | --- |
| macOS | B160 personal-preview development build. Current-page reading has worked in a real user session; multi-page tasks, inline media and tool installation are experimental. |
| Windows x64 | W020 personal-preview prototype. A newer dual-engine candidate is under development; it is not a completed public installer. |

The B160 macOS technical preview is available in [this release](https://github.com/iuppme/irivo/releases/tag/v1.0-b160). The Windows W020 portable attachment is being uploaded to the same release. Earlier previews remain in the [release archive](https://github.com/iuppme/irivo/releases).

## Experimental agent

The agent is an experimental feature. Its behavior depends on the permission level and model provider you choose. It can make mistakes. Do not rely on it for sensitive accounts, payments, or irreversible actions. Review important results yourself.

The browser uses official Chromium/CEF and, on macOS, system WebKit. Extension compatibility varies by engine and extension. The Windows dual-engine implementation is still under development. Not all websites, media streams, passkeys or agent actions are supported. Current preview builds have known upstream security-update gaps and are not intended for use as a primary browser; macOS builds are not notarized.

## 中文

irivo 是个人技术展示项目：无界浏览体验、可整理的网页和文件夹、Chromium 扩展兼容，以及可自由配置模型的独立 AI 卡片。

AI 卡片目前属于实验功能，执行效果依赖用户选择的权限与模型，可能出现错误。请勿用于敏感账号、支付或不可逆操作，并自行核查重要结果。Mac B160 与 Windows 原型的功能和验证进度不同，不能视为相同完成度的正式发行版。[B160 macOS 技术预览版已公开](https://github.com/iuppme/irivo/releases/tag/v1.0-b160)，Windows W020 便携预览包正在上传到同一发布页。

本仓库目前提供项目文档和开发历史，并非完整源代码。第三方组件保留各自许可证，新的分发材料仍在整理中。

[Version history](README.md) · [Release archive](https://github.com/iuppme/irivo/releases)
