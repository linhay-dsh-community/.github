# linhay-dsh-community

面向 DeepSeek Harness（DSH）的非官方社区插件索引。

在 DSH 的「插件 → 发现 → 添加索引源」添加 [JSON 索引地址](https://raw.githubusercontent.com/linhay-dsh-community/.github/refs/heads/main/index.json)。未看到「发现」时，先启用「实验性插件 → 自定义插件索引」。

| 插件 | 用途 |
| --- | --- |
| [生图 · dsh-image-gen](https://github.com/linhay-dsh-community/dsh-image-gen) | 用 OpenAI GPT Image 或 Grok Imagine 在 DSH 会话中生成、编辑和预览图片。 |
| [Codex 会话引用 · dsh-codex-session-reference](https://github.com/linhay-dsh-community/dsh-codex-session-reference) | 在当前 DSH 对话中用 `@` 引用本机 Codex 会话，不导入或修改原历史。 |
| [pstack for DSH · dsh-pstack](https://github.com/linhay-dsh-community/dsh-pstack) | Cursor pstack 的 DSH 移植版，用 `/poteto-mode` 启动工作流。 |
| [Codex Agent 模型适配 · dsh-codex-agent](https://github.com/linhay-dsh-community/dsh-codex-agent) | 把本机 Codex CLI（`codex app-server`）作为 DSH `LlmAdapter` 的 agent 调用层，以 DSH 的 system prompt/人设与工具/MCP 为唯一来源（dynamicTools 桥接回 DSH 工具），可选真实 Codex 模型与推理强度。 |
| [Dubias 降智检测 · dsh-dubias](https://github.com/linhay-dsh-community/dsh-dubias) | 用 Dubias 数字指纹评分已有回答，或检测一个 API 渠道可能接入的模型；在命令列表使用带图标的「降智检测」（`/dubias`）。 |
| [输入框预测 · dsh-composer-prediction](https://github.com/linhay-dsh-community/dsh-composer-prediction) | 社区维护版 `0.7.10` 支持 DSH `0.4.0-rc.1`。Tab 只填入草稿，Esc 忽略。索引保留[上游 npm 版 0.7.8](https://www.npmjs.com/package/dsh-composer-prediction/v/0.7.8)。 |

**输入框预测的数据说明：**启用插件后预测默认开启，默认使用最近不超过 10 条、合计不超过 6,000 字符的对话文本。正常情况下请求发往插件指定的模型或 DSH 部署默认模型；无法选择 DSH 路由且有可用凭据时，插件可回退到其配置的 HTTP 端点。无需预测时，可在「设置 → 预测」关闭。

安装方式、宿主兼容性和反馈入口见各插件仓库。本组织与 DeepSeek 官方无关。

## 上游项目（直接从官方来源安装）

在 DSH「发现」选中本索引，即可从上游 Git 的固定提交或 npm 的固定版本安装。本组织不镜像源码、不重发安装包。首次 Git 安装可能需要下载完整仓库归档，即使插件位于子目录。

| 项目 | 索引版本 | 上游入口 |
| --- | --- | --- |
| [HarmonyOS NEXT 技能包](https://github.com/linhay/harmony-next.skills) | `1.3.47` | [官方发布](https://github.com/linhay/harmony-next.skills/releases/tag/v1.3.47)；安装仓库根目录的 DSH 组合包。 |
| [TritonKit](https://github.com/NeptuneKit/TritonKit) | `0.1.4`（上游预览） | [DSH 插件预发布](https://github.com/NeptuneKit/TritonKit/releases/tag/dsh-tritonkit-host-v0.1.4)；安装 `DSH/`，需另装 macOS `triton` CLI。 |

版本、兼容性及后续维护见 [Issue #1](https://github.com/linhay-dsh-community/.github/issues/1)。
