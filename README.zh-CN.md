<p align="center">
  <a href="README.md">English</a>　·　<strong>简体中文</strong>
</p>

![Astra Bridge 2.1.0，连接 Windows x64 上的 Codex 与 DeepSeek Harness](docs/astra-bridge.png)

<p align="center">
  <a href="https://github.com/RaySinclair01/Astra-Bridge/raw/refs/heads/main/AstraBridge-2.1.0-win-x64.exe"><strong>下载 Windows x64 版</strong></a>　·　<a href="SHA256.txt">SHA-256 校验</a>　·　<a href="AstraBridge-Settings.json">默认设置</a>　·　<a href="使用说明.txt">使用说明</a>
</p>

**Astra Bridge** 在 Windows 上连接 Codex 与 DeepSeek Harness。Codex 负责拆解任务、制定验收标准并复核结果。Astra Bridge 管理队列，限定文件读写范围，在本地保留每轮执行记录。不同项目的设置、任务和输出文件独立保存。

## 一项任务如何完成

![Codex 通过 MCP 提交任务，Astra Bridge 通过 ACP 调度 DeepSeek Harness，候选文件返回本地复核](docs/workflow-zh.png)

以图中的库存汇总为例，6 项任务中已有 4 项通过验收。`ReviewRows` 正等待复核，`Summarize` 仍在排队。选中一行，点击「打开证据目录」，即可查看该任务生成的文件，核对处理结果。

[![库存项目的任务与用量面板，展示各项任务的状态、执行轮次、纠错次数和已记录的 Token 数](docs/usage.png)](docs/usage.png)

*桌面程序使用简体中文。截图中的路径、任务和用量均为示例。*

| 功能 | 工作方式 |
| --- | --- |
| **文件权限** | 每项任务单独指定输入文件，执行端只能写入获准的输出文件。终端和网页工具均已禁用。短文本可批量处理，无需文件工具。 |
| **队列调度** | 按优先级和依赖关系安排执行顺序。独立任务可并行，使用同一资源的任务依次执行。 |
| **复核与恢复** | 验收前核对候选文件、改动差异和检查结果。发现问题可要求修订，中断后可从已核实的检查点恢复。前置任务通过验收后，依赖它的任务才能执行。 |
| **用量统计** | 查看最近更新的 80 项任务、请求次数和已记录的 Token 数。刷新只读面板不会启动队列或派发新任务。 |
| **迁移与备份** | 导出 10 项数值参数，账号、密钥、路径和任务历史留在原机。移动项目后可以重新绑定，也可从 Windows 保护的备份中恢复上次配置。 |

## 快速开始

运行环境为 Windows 10 或 11 x64、.NET Framework 4.8。Codex 与官方 DeepSeek Harness 桌面版需单独安装。EXE 已内置 Python 3.13.17，程序未签名，运行前请核对 [SHA-256 校验清单](SHA256.txt)。

1. **准备客户端。** 在 Codex 选择 GPT-6.3 Astra，在 DeepSeek Harness 配置官方 API 凭据。进入「项目接入」，点击「在线核对模型」检查官方目录。
2. **接入项目。** 选择可信且可写的项目根目录，点击「预览并接入」。核对变更后确认，在 Codex 中重新打开项目。
3. **查看结果。** 在 Codex 中先用一份小样本试运行，再到「任务与用量」核对输出。执行期间保持项目 MCP 服务运行，设置窗口可以关闭。

[![项目接入页面，展示项目路径、Codex、DeepSeek Harness 和执行策略](docs/project.png)](docs/project.png)

| 调度参数 | 迁移与恢复 |
| :---: | :---: |
| [![设置并行数量、执行时限、请求预算与 Token 阈值](docs/settings.png)](docs/settings.png) | [![导出参数、恢复配置备份或重新绑定项目](docs/migration.png)](docs/migration.png) |

## 默认参数与数据处理

默认允许 **2 个执行者并行**，常规任务**每轮 5 分钟**，每轮最多 **8 次请求**。长任务上限为 **15 分钟**，默认最多纠错 **2 轮**。

队列和执行记录保存在项目的 `astra_bridge/runtime/` 目录。派发的内容会发送至 DeepSeek 官方 API。仅提交公开、虚构或已明确授权的必要材料。调度器依据已返回的用量检查阈值，实际费用以 DeepSeek 开放平台账单为准。

[MIT 许可证](LICENSE)　·　[Python 许可证](Python-LICENSE.txt)
