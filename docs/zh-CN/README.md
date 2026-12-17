# saita-kun-feeder（简体中文摘要）

[日本語](../../README.md) | [English](../../README.en.md)

## 这是什么

saita-kun-feeder 是一个免费的开源工具（Apache-2.0）。它会自动比对日本新发布的补助金信息和贵公司的条件，把可能符合条件的信息发送到您平时使用的渠道，例如 Slack、电子邮件或 LINE。

它使用日本补助金信息服务“サイタくん（Saita-kun）”免费公开的数据。数据涵盖日本全国的补助金、助成金、融资等信息，共 12,000 条以上，每日更新。工具在 GitHub Actions 或您自己的 cron 上运行，不需要服务器、数据库或 API 密钥。如果只需要数据，[可以不使用本工具，直接下载](#只使用补助金数据)。

比对全部在您自己的环境中进行。公司信息不会发送给开发者，本工具也不收集使用情况。

姐妹项目 [saita-kun-planner](https://github.com/saita-kun/saita-kun-planner) 用来起草申请补助金所需的商业计划书（日语称“事業計画書”）。feeder 负责“发现并送达”，planner 负责“申请”。

## 适合谁

- 在日本经营、想为自己的公司获取补助金信息的中小企业或个体经营者
- 有 GitHub 账号，并使用 AI 编程助手（Claude Code、Codex CLI、Cursor 等）的人

补助金信息、推送内容、本工具的文档和官方的公募要领（相当于申请指南）都是日语。操作步骤可以请 AI 用中文说明。

## 运行环境

- macOS、Linux 或 WSL2（不支持 Windows 自带的 PowerShell 和命令提示符）
- bash、Git、Node.js 22 或更高版本。从 `/setup-channel` 这一步开始还需要 Python 3
- GitHub 账号。用本模板创建的仓库**必须设为私有（private）**，因为其中包含贵公司的信息

## 开始使用

请把下面这段话原样粘贴给您的 AI 助手（Claude Code、Claude、ChatGPT 等）：

```
我想在自己的环境里接收适合我们公司的最新日本补助金信息。
请阅读 https://raw.githubusercontent.com/saita-kun/saita-kun-feeder/main/docs/ai-agent-guide.md
并按照其中的步骤，用中文引导我完成设置。
```

AI 会引导您确认运行环境、创建自己的私有仓库，并执行最开始的几个命令（`/setup`，然后是 `/setup-channel` 和 `/deliver`）。

如果 AI 无法打开上面的网址，请您在浏览器中打开，把显示的内容粘贴到对话里。

## 只使用补助金数据

不使用本工具，也可以直接下载 JSON 格式的补助金数据。数据免费公开，无需注册，也不需要 API 密钥。除了研究、AI 智能体和搜索，也可以用于商业服务。

| 数据 | 内容 | 获取地址 |
|---|---|---|
| 公开数据集 | 正在受理申请的补助金、助成金、融资等约 9,200 条（截至 2026 年 12 月）。有全部数据的文件，也有按都道府县划分的文件 | [说明页面](https://www.subsidy-support.tech/data)、[全部数据（JSON）](https://www.subsidy-support.tech/data/subsidies/all)、[索引（JSON）](https://www.subsidy-support.tech/data/subsidies) |
| 公开数据 Feed | 本工具使用的数据，12,000 条以上。还包括公开数据集没有收录的制度列表、申请表格、报告等页面 | [meta.json](https://www.subsidy-support.tech/feed/v1/meta.json)、[规格说明](../design/feed-contract-v1.md) |

两种数据都每日更新，许可证为 CDLA-Permissive-2.0，内容为日语。使用时请注明出处“サイタくん（www.subsidy-support.tech）”。再分发数据时，需要附上[许可证全文](https://cdla.dev/permissive-2-0/)。

## 使用条件（重要）

- **本工具仅限使用者为自己的公司使用。**[TERMS.md](../../TERMS.md) 禁止支援机构、代办机构和咨询顾问用它向客户发送或转发信息。这项限制只针对本工具的使用方式，不适用于[补助金数据本身](#只使用补助金数据)。
- 一个仓库只对应一家公司，并且必须设为私有。
- 您收到的只是“可能匹配的候选项目”，并不是对申请资格的判定。能否申请、是否符合资格，请务必查阅官方的公募要领进行最终确认。

## 许可证

- 代码和文档：[Apache-2.0](../../LICENSE)（另见 [NOTICE](../../NOTICE) 和 [TRADEMARK.md](../../TRADEMARK.md)）
- 公开数据 Feed：CDLA-Permissive-2.0（见[规格说明](../design/feed-contract-v1.md)）
- 使用条件：[TERMS.md](../../TERMS.md)
