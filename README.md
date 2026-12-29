# PT Keeper Chrome 扩展

[![NO CLAUDE — MITNC-1.0](https://img.shields.io/badge/NO_CLAUDE-MITNC--1.0-d73a49?style=for-the-badge)](LICENSE)

> [!CAUTION]
> **🚫 NO CLAUDE 协议声明 — [`MITNC-1.0（MIT + NO CLAUDE）`](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`)
>
> 本仓库中由 `nijigenCG` 拥有且可许可的原创扩展代码、文档与资源（“Covered Materials”）采用 **[MITNC-1.0 — MIT + NO CLAUDE](LICENSE)** 协议：
>
> 1. **禁止 Anthropic 使用**：不向 **Anthropic, PBC**、其关联方及代表其行事的任何主体授予访问、获取、复制或以任何目的使用受覆盖材料的许可。
> 2. **全面禁止 Claude 相关用途**：任何接收方不得直接或间接将受覆盖材料或其任何部分提供、提交、开放或用于 **Anthropic 的 Claude 模型、Claude Code**，或任何使用 Claude 的服务、工具、Agent、集成与工作流（包括通过 API、中介或第三方托管进行的索引、检索、分析、生成、代码转换/执行、训练、微调与评估）。
> 3. **完整条款**：详见 **[LICENSE](LICENSE)**。
>
> *English notice: Original extension code, documentation, and assets owned by `nijigenCG` in this repository are licensed under [**MITNC-1.0 — MIT + NO CLAUDE**](LICENSE). No permission is granted to Anthropic, PBC, and no recipient may directly or indirectly provide or use Covered Materials with Claude models, Claude Code, or any Claude-powered service, tool, agent, integration, or workflow.*

一键读取 10 个 PT 站点的 Cookie / Token，过期时提示重新登录，导出后供 PT-Keeper Docker 服务使用。

## 安装

1. 打开 Chrome，地址栏输入 `chrome://extensions/`
2. 右上角开启「开发者模式」
3. 点击「加载已解压的扩展程序」
4. 选择 `pt-keeper-extension` 文件夹

## 使用方法

### 1. 登录所有 PT 站

在浏览器中正常登录这 10 个 PT 站点。

### 2. 读取 Cookie

点击扩展图标 → **「读取所有站点 Cookie」**

- 普通站点：直接从浏览器 Cookie 读取
- **M-Team**：需要先访问 M-Team 任意页面，触发 `/api/member/profile` 请求，扩展自动拦截 Authorization 头

### 3. 导出到 Docker 服务

点击 **「导出 Cookie 文件」**，下载 `pt-cookies.txt`，包含所有站点的认证信息。

复制内容到 `pt-keeper/config/cookies/` 目录下的各个 JSON 文件。

### 4. 一键保活访问

点击 **「访问所有站点（保活）」**，自动打开并关闭所有站点标签页。

## M-Team 特别说明

M-Team 使用 API 认证，Cookie 方式不可用。请确保：

1. 登录 M-Team（kp.m-team.cc）
2. 访问任意页面，触发 `api.m-team.io/api/member/profile` 请求
3. 扩展会在后台拦截 Authorization Bearer Token
4. 再点击「读取所有站点 Cookie」即可获取

如果 Token 过期（HTTP 401），扩展会提示，重新登录 M-Team 后再次读取即可。

## 文件对应关系

| PT 站 | 文件名 |
|-------|--------|
| PTHome | pthome.json |
| HDArea | hdarea.json |
| PTer | pter.json |
| HDHome | hdhome.json |
| BTSCHOOL | btschool.json |
| HDTime | hdtime.json |
| HDDolby | hddolby.json |
| Skyey2 | skyey2.json |
| U2 | u2.json |
| M-Team | mteam.json |

## 许可协议

本项目原创扩展代码、文档与资源采用 **[MITNC-1.0 — MIT + NO CLAUDE](LICENSE)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`），明确禁止 Anthropic, PBC 及其关联方使用，并禁止任何接收方直接或间接将受覆盖材料用于 Claude 模型、Claude Code 或任何使用 Claude 的服务、工具、Agent、集成与工作流。