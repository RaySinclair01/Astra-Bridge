<p align="center">
  <strong>English</strong>　·　<a href="README.zh-CN.md">简体中文</a>
</p>

![Astra Bridge 2.1.0 for Windows x64 — Codex × DeepSeek Harness](docs/astra-bridge.png)

<p align="center">
  <a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/AstraBridge-2.1.0-win-x64.exe"><strong>Download for Windows x64</strong></a>　·　<a href="SHA256.txt">SHA-256</a>　·　<a href="AstraBridge-Settings.json">Default settings</a>　·　<a href="使用说明.txt">Guide in Chinese</a>
</p>

**Astra Bridge** connects Codex and DeepSeek Harness on Windows. Codex defines each task and reviews the result. The bridge manages the queue, limits file access and keeps a local record of every attempt. Each project has its own settings, tasks and output files.

## How a task moves through the queue

![Codex sends a task over MCP. Astra Bridge schedules it through ACP. DeepSeek Harness returns candidate files for local review.](docs/workflow-en.png)

In the inventory example below, four of six tasks have passed review. `ReviewRows` is waiting for a check, while `Summarize` remains in the queue. Select a row and open its evidence folder to inspect the files behind the result.

[![Tasks and usage for a sample inventory project, showing review status, attempts, corrections and reported tokens](docs/usage.png)](docs/usage.png)

*The desktop interface is in Simplified Chinese. The screenshots use sample paths, tasks and usage figures.*

| Control | What it does |
| --- | --- |
| **File access** | Each worker gets named inputs and can write only to approved outputs. Shell and web tools are disabled. Short text batches can run without file tools. |
| **Scheduling** | Priorities and dependencies determine which tasks run next. Independent tasks can run in parallel. Tasks sharing a resource run one at a time. |
| **Review and recovery** | Compare candidate files, changes and checks before accepting a result. Request a correction or recover an interrupted task from a verified checkpoint. Dependent tasks wait for acceptance. |
| **Usage** | View the 80 most recently updated tasks, request counts and reported tokens. Refreshing this read-only view starts no new work. |
| **Migration** | Export ten numeric settings without credentials, paths or history. Rebind a moved project or restore the previous configuration from a Windows-protected backup. |

## Get started

Windows 10 or 11 x64 and .NET Framework 4.8 are required. Install Codex and the official DeepSeek Harness desktop app separately. The EXE includes Python 3.13.17 and is unsigned. Check the [SHA-256 manifest](SHA256.txt) before running it.

1. **Prepare the clients.** Select GPT-6.3 Astra in Codex and configure API access in DeepSeek Harness. In **项目接入** (Project), use **在线核对模型** to check the official model catalog.
2. **Connect a project.** Select a trusted, writable project folder. Click **预览并接入** to review the changes, then confirm and reopen the project in Codex.
3. **Inspect a run.** Start with a small sample in Codex. Open **任务与用量** (Tasks and usage) to inspect the output. The settings window can close while the project's MCP service runs.

[![Project setup showing the project folder, Codex, Harness and execution policy](docs/project.png)](docs/project.png)

| Scheduling · 调度参数 | Migration and recovery · 迁移与恢复 |
| :---: | :---: |
| [![Concurrency, timeouts, request budgets and token limits](docs/settings.png)](docs/settings.png) | [![Export preferences, restore a backup or rebind a project](docs/migration.png)](docs/migration.png) |

## Defaults and data handling

By default, **two workers** can run at once. A turn allows **five minutes** and **eight requests**. Longer tasks can run for up to **15 minutes**. The default limit is **two correction rounds**.

Queue records and files stay under `astra_bridge/runtime/` in the project. Delegated content goes to the official DeepSeek API. Share only public, synthetic or explicitly authorized material. Scheduling limits depend on reported usage. Check the DeepSeek billing dashboard for actual charges.

[MIT License](LICENSE)　·　[Python license](Python-LICENSE.txt)
