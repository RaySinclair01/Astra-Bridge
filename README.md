<p align="center">
  <strong>English</strong>　·　<a href="README.zh-CN.md">简体中文</a>
</p>

![Astra Bridge for Windows x64 · Codex × DeepSeek Harness](docs/astra-bridge.png)

<p align="center">
  <a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/AstraBridge-2.3.1-win-x64.exe"><strong>Download Windows x64 · 2.3.1</strong></a>　·　<a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/Astra-DSH-Codex-2.3.1-Source%20Code.zip">Source ZIP</a>　·　<a href="AstraBridge-Settings.json">Default settings</a>　·　<a href="#disable-astra-bridge">Disable &amp; startup</a>
</p>

**Astra Bridge is a local Windows plugin for Codex.** Connect a project once in the desktop app, then work in Codex. Astra plans the work and reviews the results. DeepSeek Harness handles the parts approved for delegation. One EXE manages multiple projects, each with its own queue, settings and records.

> **What works offline**  
> Astra Bridge runs on your PC. You can read saved task history, open evidence folders, adjust scheduling limits and transfer settings while offline.  
> Cloud inference in Codex, model catalog lookups, full compatibility checks and DeepSeek generation require internet access. An Astra-only instruction prevents delegation to DeepSeek for that task. Codex may still use cloud services.

## Connect your first project

Use Windows 10 or 11 x64 with .NET Framework 4.8. The standalone EXE includes Python 3.13.17. The interface is in Simplified Chinese. The steps below include the exact labels to look for.

<details>
<summary><strong>Verify the unsigned EXE and source ZIP · SHA-256</strong></summary>

In the download folder, run these PowerShell commands for the files you downloaded. Compare each result with the corresponding value below.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AstraBridge-2.3.1-win-x64.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Astra-DSH-Codex-2.3.1-Source Code.zip'
```

```text
85f8d6a62df92488e766c5e3ece4c5eebb28eb9d3af7859418a868bc9cf5db05  AstraBridge-2.3.1-win-x64.exe
9a5c17a9b7f7c2645e7b56bb4419ce577042112a21bab646b3e34e5bd945b3b1  Astra-DSH-Codex-2.3.1-Source Code.zip
```

</details>

1. **Prepare the clients.** Install Codex and the official DeepSeek Harness desktop app. Select GPT-6.3 Astra in Codex if your account has access. Configure your DeepSeek API credentials in Harness.
2. **Select the project.** Run the EXE and open **项目接入 → 选择文件夹**. Select a trusted, writable project root. For **待接入**, click **预览并接入**, review the changes and confirm. If the status is **已接入**, the project is already connected.
3. **Start in Codex.** Open **the same project root** and start a new conversation. You can close the settings window. Keep the project open in Codex while its MCP service runs delegated tasks.

For example, keep the EXE in `D:\Tools\AstraBridge`. If your work is in `D:\Projects\Inventory`, select that folder in both applications. Connect each new project once. You can reuse the same EXE.

[![Select a project and check the detected Codex and Harness installations](docs/project.png)](docs/project.png)

## Starting version 2.3.1

The EXE is unsigned. Verify the download and its SHA-256 before use. SmartScreen may display an unknown publisher. Use a trusted local application folder such as `%LOCALAPPDATA%\Programs\Astra Bridge`. Astra checks that its default per-user package and diagnostics directories are writable. A low-integrity launch location can limit access even for an account with full folder permissions.

If the default location denies writes, the app tries a separate private data directory beside the EXE. The **本机便携模式** label indicates this fallback. Native sessions still need access to the Windows user's DSH profile and local connector. Do not distribute the local data folder. [Windows guide in Chinese](使用说明.txt)

## Native desktop sessions in 2.3.1

The original ACP queue and batch runner remain available. The four new tools let Codex send an authorized task to a specific DeepSeek Harness (DSH) desktop conversation. This optional connector uses DSH's own session controller and local files. It needs no Whale-Talk package or HTTP listener.

1. **Upgrade an existing project.** Finish active work. In **迁移与恢复**, choose **重新绑定本机** to use the new embedded engine. Open a new conversation in Codex after applying the changes. Source installations can also update their full source tree.
2. **Connect DSH.** Open **原生会话 → 安装或更新连接器**. The installer backs up the desktop profile. Quit DSH from its application menu, then reopen it. Click **刷新会话**. Pick a trusted conversation or create a dedicated blank one with **新建专用会话**. Confirm its ID and directory with **绑定所选会话**.
3. **Delegate explicitly.** Select your model and reasoning settings in each client. Ask Codex to use the bound DSH desktop conversation for the approved task. For example, “Use the bound native session for this synthetic test only. Calculate 47 + 28 − 9. Report the task ID and verify the reply.” You can supervise and stop work in DSH.
4. **Collect the result.** Use **任务与历史 → 刷新记录**. Select an unresolved native row and choose **回收状态** after a restart. The connector checks the originating conversation, task, session, request and turn. A completed turn awaits independent review. If the status is uncertain, inspect the existing turn. Never resend automatically. Codex collects updates on request and cannot wake an idle chat.

[![Native session settings in the Chinese Windows app](docs/native.png)](docs/native.png)

Use **字号** at bottom left for 85%, 93% (default), 100%, 110% or 120%. The choice persists for this Windows account. Rows show local update time and duration. Hover for creation time. ACP time sums execution rounds. Native elapsed time includes queuing and any delay before the completion receipt. Screenshots use sample tasks and anonymized paths.

**Trust and costs.** Native sessions retain their own context, model, file and tool permissions. ACP limits and usage totals apply only to the original workflow. Only connect trusted projects and sessions. The local connector stores bindings, requests and replies under %LOCALAPPDATA%\AstraBridge\NativeV1. A conversation ID is a correlation field, not a security credential. Use **解除绑定** to disconnect a project or **停用连接器** and restart DSH to disable the desktop extension. Neither action cancels tasks already delivered.

Tested with Windows 11 x64 and DSH 0.3.0-rc.4. The desktop session API may change. [Download the portable bundle](AstraBridge-2.3.1-Windows-Portable.zip) · [Checksums](SHA256.txt) · [Previous 2.2.0 EXE](AstraBridge-2.2.0-win-x64.exe)

## Try a task in Codex

**已接入** means the project is connected. **Mode A** prioritizes quality. Under the default project rules, Astra may delegate eligible, authorized work even when a request does not mention DeepSeek. Use the following instructions in Codex to control each task.

### Run a small example

This example uses fictional records. Calling the DeepSeek API may incur charges.

```text
Enable collaboration through Astra Bridge for this task.
Send only these fictional inventory records to DeepSeek for totals by item.
2 pencils, 1 eraser, 3 pencils.
Have Astra verify the totals independently. Report the task ID, actual worker model
and recorded token usage. Mark any unavailable values as unknown.
```

Expect **5 pencils and 1 eraser**. Open **任务与历史 → 刷新记录** (Tasks & history → Refresh) and find the task ID. Check its status and attempts. A new project starts with an empty history. A queued task alone does not confirm an API call.

### Control delegation

**Use Astra alone for one task**

```text
Have Astra complete this task independently. Do not call DeepSeek Harness
or send any material to DeepSeek.
```

**Require explicit approval in this conversation**

```text
Use Astra alone by default in this chat. Only when I say “Enable collaboration”
may you delegate the approved parts of that task to DeepSeek.
Return to Astra alone when that task ends.
```

Repeat this instruction in a new conversation. It applies to future delegation in the current chat and leaves project settings and previously submitted tasks unchanged.

**Check progress only**

```text
List task IDs, current states, pending reviews and recorded DeepSeek usage
for this project. Do not create, continue or recover any tasks.
```

To inspect records without starting queued work, use the desktop history view first. Starting the project's MCP service can dispatch previously authorized tasks.

## Review, pause and resume

![Codex assigns work via MCP. Astra Bridge schedules tasks over ACP. Local review comes before dependent work.](docs/workflow-en.png)

Each worker receives named inputs and may write only approved outputs. Shell and web tools are disabled. Independent tasks can run in parallel. Tasks sharing a resource run in sequence. Astra checks the files, changes and tests before dependent tasks can proceed.

In **任务与历史**, search by task ID, plan ID or name. Double-click a row to inspect its attempts, or open **证据目录** to see the files. In this example, `Summarize` is paused and `ReviewRows` awaits review. Paths, tasks and usage figures are illustrative.

[![Sample task history with native receipts, update times and durations](docs/history.png)](docs/history.png)

| Status in the app | Next action |
| --- | --- |
| **排队 · 执行中** | Select **暂停** (Pause). Wait for **已暂停** before shutting down. **正在暂停** means the request is still pending. Work already performed may be billed. |
| **已暂停** | Check files, plan, model and authorization, then select **继续** (Continue). Unsaved work may need to be regenerated. |
| **中断 · 超时 · 失败** | Inspect the cause and saved output. Use **故障恢复** (Recover) only after verifying the checkpoint. |
| **待复核 · 待修订** | Review existing output before accepting it or requesting a revision. For additional work on an accepted task, create a follow-up task. |

<details>
<summary><strong>Copyable instructions for pause, continuation and recovery</strong></summary>

Replace `TaskA` with the actual task ID. Choose one instruction at a time.

```text
Pause TaskA and record a checkpoint. Confirm only after its status is Paused.
```

```text
Check the files, model, plan and authorization for TaskA.
If they are unchanged, continue the paused task.
```

```text
Inspect why TaskA stopped, its saved output and the latest checkpoint.
Report whether recovery is safe without restarting anything.
```

```text
Recover TaskA from the verified checkpoint. Complete only unfinished work.
Stop and report any changes to the files or plan.
```

</details>

**Switch conversations.** Select the task and click **复制到 Codex**. This copies a handoff message to the clipboard. Paste and send it in a new conversation in the same project. Review progress before continuing. **查看历史** also lets you export a Markdown summary.

## Disable Astra Bridge

**A disabled project stays disabled after a reboot.** Astra Bridge 2.3.1 does not register the settings EXE to start with Windows. By default, the EXE stays closed at sign-in, and reopening a disabled project in Codex does not start its bridge service.

Closing the settings window exits the EXE. Connected projects can still run tasks. To disable the plugin for a project, follow these steps.

1. **Check the project and its tasks.** Select the project root in **项目接入** (Project). Open **任务与历史 → 刷新记录** (Tasks & history → Refresh). Let queued, preparing or running tasks finish, or pause each one and wait for **已暂停** (Paused).
2. **Disable the project.** Open [**迁移与恢复** (Migration and recovery)](docs/migration.png). Under **连接与维护** (Connection and maintenance), click **停用此项目** (Disable this project). Review the path and proposed changes, confirm, then check for **已停用** (Disabled) in the upper right.
3. **Reload the configuration.** If the project is open in Codex, close and reopen it to load the new settings. No Windows restart is required.

Task history, output files and configuration backups are preserved. Other projects are unaffected. To disable the plugin everywhere, repeat these steps for each connected project. To reconnect, select the same project, click **预览并启用** (Preview and enable), confirm and reopen the project in Codex.

If you manually added a Windows startup entry or scheduled task for the EXE, disable that entry separately.

## Settings, upgrades and migration

Defaults allow **2 concurrent workers**, **5 minutes per turn**, up to **15 minutes for long tasks**, **8 requests per turn** and **2 correction rounds**. Start with these limits and adjust them per project.

| Scheduling · 调度参数 | Migration and recovery · 迁移与恢复 |
| :---: | :---: |
| [![Concurrency, timeouts, request budgets and token limits](docs/settings.png)](docs/settings.png) | [![Transfer preferences, restore a configuration or rebind a moved project](docs/migration.png)](docs/migration.png) |

<details>
<summary><strong>Check compatibility after a client upgrade</strong></summary>

Open **模型与兼容 → 刷新官方目录**. Verify the model, version badge and Max support, then select **运行兼容性检查**. The default worker uses DeepSeek V4.1 Flash, badge 1214. These checks contact official services without submitting a generation task. If a check fails, use **导出诊断报告** to investigate before changing models.

[![Compatibility checks for the model catalog, MCP tools and ACP session recovery](docs/compatibility.png)](docs/compatibility.png)

</details>

**Move to another PC.** Export settings under **迁移与恢复**. Set up both clients on the new PC, select the project, import the settings and preview the changes. The JSON carries ten numeric preferences. Credentials, model selection, paths and history stay behind. Use **重新绑定本机** if the project moved.

**Keep your records.** Project state lives in `astra_bridge/runtime/queue.sqlite` and per-attempt files in `astra_bridge/runtime/jobs/`. Before a full backup, confirm that work has stopped and close the project's scheduler. Session recovery across machines depends on paths and client versions.

**ACP privacy and billing.** Send only public, synthetic or explicitly authorized material to the official DeepSeek API. Keep credentials and restricted data out of prompts. The panel reports usage returned by the worker. Scheduling thresholds cannot guarantee a spending cap. Check the DeepSeek billing dashboard for actual charges.

[MIT License](LICENSE)　·　[Python license](Python-LICENSE.txt)
