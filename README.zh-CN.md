<p align="center">
  <a href="README.md">English</a>　·　<strong>简体中文</strong>
</p>

![Astra Bridge 2.2.0 · Windows x64 · 连接 Codex 与 DeepSeek Harness](docs/astra-bridge.png)

<p align="center">
  <a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/AstraBridge-2.2.0-win-x64.exe"><strong>下载 Windows x64 版 · 2.2.0</strong></a>　·　<a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/Astra-DSH-Codex-2.2.0-Source%20Code.zip">下载源码 ZIP</a>　·　<a href="AstraBridge-Settings.json">默认设置</a>　·　<a href="#停用与开机启动">停用与开机启动</a>
</p>

**Astra Bridge 是在 Windows 本机运行的 Codex 协作插件。** 在 Astra Bridge 中接入项目，日常工作回到 Codex 中交代。Astra 负责规划和复核，DeepSeek Harness 执行获准委派的部分。一个 EXE 可以管理多个项目，每个项目独立保存设置、队列和执行记录。

> **哪些功能可以离线使用？**  
> 插件本身在本地运行。断网时仍可查看已保存的任务历史、打开证据目录、调整调度参数和导入导出设置。  
> Codex 云端推理、在线核对模型、完整兼容性检查和 DeepSeek 生成任务需要联网。选择「仅用 Astra」可禁止本次向 DeepSeek 委派，Codex 仍可能调用云端模型。

## 第一次接入项目

运行环境为 Windows 10 或 11 x64、.NET Framework 4.8。直接下载 EXE 即可使用，已内置 Python 3.13.17，无需单独安装 Python、Node.js 或 Git。

<details>
<summary><strong>运行前核对未签名 EXE 和源码包的 SHA-256</strong></summary>

在下载目录打开 PowerShell，按实际下载的文件选择命令，再将结果与下方对应的校验值比对。

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\AstraBridge-2.2.0-win-x64.exe'
Get-FileHash -Algorithm SHA256 -LiteralPath '.\Astra-DSH-Codex-2.2.0-Source Code.zip'
```

```text
c1e6ab0393c65335cb3fcdf4c29c4789e73c7601dc5ed53291a6c9ee960a4db2  AstraBridge-2.2.0-win-x64.exe
793cbe4462773928669e9597d972f8d42ad3f96c9fb8f062e5aa67be1a455ed9  Astra-DSH-Codex-2.2.0-Source Code.zip
```

</details>

1. **准备客户端。** 安装 Codex 和官方 DeepSeek Harness 桌面版。在 Codex 中选择已有使用权限的 GPT-6.3 Astra，在 Harness 中配置官方 DeepSeek API 凭据。
2. **选择工作目录。** 运行 EXE，进入「项目接入」→「选择文件夹」，选择可信且可写的项目根目录。显示「待接入」时点击「预览并接入」，核对变更后确认。显示「已接入」时无需重复保存。
3. **回到 Codex。** 打开**同一个项目根目录**，新建对话。设置窗口可以关闭。执行协作任务期间，保持 Codex 中的对应项目打开，让项目的 MCP 服务继续运行。

例如，EXE 可以放在 `D:\Tools\AstraBridge`。如果工作文件在 `D:\Projects\Inventory`，Astra Bridge 和 Codex 都应选择后一个目录。换项目时单独接入一次即可，无需复制 EXE。

[![项目接入页面，核对工作目录、Codex、DeepSeek Harness 和执行策略](docs/project.png)](docs/project.png)

## 在 Codex 中开始工作

「已接入」表示项目具备协作能力。「模式 A」表示质量优先。按照默认项目规则，即使没有明确提到 DeepSeek，Astra 也可能委派合适且已获授权的工作。以下指令可以直接复制到 Codex。

### 用三条记录试一次

这个练习只使用虚构记录。实际调用 DeepSeek API 可能产生费用。

```text
启用协作。本次通过 Astra Bridge 只把下面三条虚构库存记录交给 DeepSeek，按品名汇总数量。
铅笔 2 支、橡皮 1 块、铅笔 3 支。
由 Astra 独立复核结果，列出任务编号、实际执行模型和已记录的 Token 用量。缺失项标为未知。
```

预期结果为 **铅笔 5 支、橡皮 1 块**。打开「任务与历史」→「刷新记录」，按编号核对状态和执行轮次。新项目初次派发前没有历史记录是正常的。只看到「排队」还不能确认模型已被调用。

### 控制是否协作

**本次只用 Astra**

```text
本次仅由 Astra 独立完成，不调用 DeepSeek Harness，不向 DeepSeek 发送任何资料。
```

**当前对话默认独立，需要时明确启用**

```text
本对话默认由 Astra 独立完成。只有我明确说“启用协作”时，才允许将该次任务中获准的部分交给 DeepSeek。
该次任务结束后恢复独立工作。
```

换对话后需重新说明。这条指令只约束当前对话的后续委派，项目长期配置和已提交的任务不受影响。

**只查进度**

```text
列出本项目的任务编号、当前状态、待复核事项和已记录的 DeepSeek 用量。
不新建、不继续、不恢复任务。
```

如果只想查看记录，又不希望排队中的任务开始执行，请先在 EXE 中查看历史。启动项目的 MCP 服务后，调度器可能领取此前已获授权的排队任务。

## 查看结果、暂停与接续

![Codex 通过 MCP 提交任务，Astra Bridge 通过 ACP 调度 DeepSeek Harness，候选文件返回本地复核](docs/workflow-zh.png)

每项任务单独指定输入文件，执行端只能写入获准的输出文件，不能使用终端或网页工具。独立任务可以并行，共用同一资源的任务依次执行。Astra 核对候选文件、差异和测试结果，验收后才放行依赖任务。

进入「任务与历史」，按任务编号、计划编号或名称查询。双击一行查看各轮结果，或点击「证据目录」核对文件。下图的 `Summarize` 已暂停，`ReviewRows` 待复核。截图中的路径、任务和用量均为示例。

[![库存示例的任务历史，包含一项已暂停、一项待复核和三项已验收的任务](docs/history.png)](docs/history.png)

<table>
<thead><tr><th width="168">当前状态</th><th>下一步</th></tr></thead>
<tbody>
<tr><td><strong>排队、执行中</strong></td><td>选中任务，点击「暂停」。等状态变为「已暂停」再关机。「正在暂停」表示请求仍在处理，已产生的用量可能计费。</td></tr>
<tr><td><strong>已暂停</strong></td><td>核对文件、计划、模型和授权后点击「继续」。未保存的部分可能需要重新生成。</td></tr>
<tr><td><strong>中断、超时、失败</strong></td><td>检查原因和已保存的成果，确认检查点有效后再使用「故障恢复」。</td></tr>
<tr><td><strong>待复核、待修订</strong></td><td>先检查已有结果，再决定验收或纠错。已验收任务如需追加工作，请新建后续任务。</td></tr>
</tbody>
</table>

<details>
<summary><strong>可复制的暂停、继续和恢复指令</strong></summary>

将 `TaskA` 替换为实际任务编号，每次选用一条。

```text
暂停 TaskA，记录检查点。等状态确认为“已暂停”后再报告。
```

```text
核对 TaskA 的文件、模型、计划和授权。若均未变化，继续已暂停的任务。
```

```text
检查 TaskA 的中断原因、已保存成果和最近的检查点。说明能否安全恢复，暂不执行。
```

```text
从已核实的检查点恢复 TaskA，只补做未完成的部分。发现文件或计划变化时停止并说明。
```

</details>

**换对话继续。** 在「任务与历史」选中任务，点击「复制到 Codex」。此操作只将提示复制到剪贴板。在同一项目的新对话中粘贴并发送，核对进度后再决定是否继续。「查看历史」还可导出 Markdown 摘要。

## 停用与开机启动

**停用设置在重启电脑后仍然有效。** Astra Bridge 2.2.0 不会把设置 EXE 注册为 Windows 开机启动项。按默认配置，开机登录时 EXE 不会自行打开，Codex 重新打开已停用的项目时也不会启动该项目的桥接服务。

关闭设置窗口只会退出 EXE，已接入的项目仍可调度任务。要停用插件，请按以下步骤操作。

1. **确认项目和任务。** 在「项目接入」选中要停用的项目根目录。进入「任务与历史」并点击「刷新记录」。如有排队、准备中或执行中的任务，先等待完成，或逐项暂停并确认显示「已暂停」。
2. **停用当前项目。** 打开[「迁移与恢复」](docs/migration.png)，在「连接与维护」下点击「停用此项目」。核对项目路径和变更清单，确认后检查右上角是否显示「已停用」。
3. **让配置生效。** 如果 Codex 已打开这个项目，请关闭该项目再重新打开，以加载停用设置。无需重启电脑。

停用会保留任务历史、成果和配置备份，其他项目不受影响。要全部停用，请对每个已接入项目重复上述操作。需要恢复时，选回原项目，点击「预览并启用」并确认，再在 Codex 中重新打开项目。

如果曾手动为 EXE 添加 Windows 启动项或计划任务，请另行停用该条目。

## 调度、升级与迁移

默认允许 **2 个执行者并行**，常规任务每轮 **5 分钟**，长任务上限 **15 分钟**，每轮最多 **8 次请求**，最多纠错 **2 轮**。第一次使用可保留默认设置，再按项目需要调整。

| 调度参数 | 迁移与恢复 |
| :---: | :---: |
| [![调整并发数、时限、请求预算和 Token 阈值](docs/settings.png)](docs/settings.png) | [![导出设置、恢复配置或重新绑定项目](docs/migration.png)](docs/migration.png) |

<details>
<summary><strong>客户端升级后检查模型与兼容性</strong></summary>

进入「模型与兼容」→「刷新官方目录」，核对型号、版本标记和 Max 档位，再点击「运行兼容性检查」。默认执行模型为 DeepSeek V4.1 Flash，目录标记 1214。检查会访问官方服务，不提交生成任务。若检查失败，先「导出诊断报告」排查差异，再决定是否切换模型。

[![模型与兼容页面，核对官方目录、MCP 工具和 ACP 会话恢复](docs/compatibility.png)](docs/compatibility.png)

</details>

**更换电脑。** 在「迁移与恢复」导出设置。在新电脑重新配置两端客户端，选择项目，导入设置并预览确认。JSON 仅携带 10 项数值参数，不含账号、密钥、模型选择、路径或任务历史。项目位置改变后可使用「重新绑定本机」。

**保存记录。** 项目下的 `astra_bridge/runtime/queue.sqlite` 保存任务状态，`astra_bridge/runtime/jobs/` 保存各轮文件和证据。需要备份时，先确认任务已停稳并关闭相关调度进程，再备份完整项目。跨设备恢复原会话可能受路径和客户端版本影响。

**数据与费用。** 仅向 DeepSeek 官方 API 发送公开、虚构或已获明确授权的必要内容。请勿在指令中粘贴密钥或受限资料。面板只统计执行端已返回的用量，预算阈值无法保证最终扣费上限。实际费用以 DeepSeek 开放平台账单为准。

[MIT 许可证](LICENSE)　·　[Python 许可证](Python-LICENSE.txt)
