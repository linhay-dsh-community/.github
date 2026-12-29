# linhay-dsh-community

面向 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH）的非官方社区插件索引。

本仓库维护一份可由 DSH「发现」直接读取的 [index.json](index.json)。插件源码在各项目自己的仓库；本组织不镜像上游源码，安装来源固定在索引的版本记录中。

## 在 Codex 中使用

同一仓库也提供 Codex 原生 marketplace。Codex CLI 会从 `.agents/plugins/marketplace.json` 读取它，并按固定提交安装插件。

```sh
codex plugin marketplace add linhay-dsh-community/.github
codex plugin add codex-dubias@linhay-dsh-community
```

当前登记的 Codex 插件是 [codex-dubias](https://github.com/linhay-dsh-community/codex-dubias)，用于在 Codex 中运行 Dubias 数字指纹评分和 API 检测。

## 在 DSH 中使用

在「插件 → 发现 → 添加索引源」填入：

```text
https://raw.githubusercontent.com/linhay-dsh-community/.github/refs/heads/main/index.json
```

选中该索引后即可按条目安装。未看到「发现」时，先启用「实验性插件 → 自定义插件索引」。

## 收录的插件

| 插件 | 用途 | 版本 |
| --- | --- | --- |
| [Codex Agent 模型适配 · dsh-codex-agent](https://github.com/linhay-dsh-community/dsh-codex-agent) | 把本机 Codex CLI（`codex app-server`）作为 DSH `LlmAdapter` 的 agent 调用层，以 DSH 的 system prompt/人设与工具/MCP 为唯一来源（dynamicTools 桥接回 DSH 工具）；可选真实 Codex 模型与推理强度。需本机已安装 Codex CLI。 | `0.1.2` |
| [Dubias 降智检测 · dsh-dubias](https://github.com/linhay-dsh-community/dsh-dubias) | 用 Dubias 数字指纹评分已有回答，或检测 API 渠道的模型候选。命令列表使用带图标的「降智检测」（`/dubias`）。结果仅供参考，无法证明模型身份。 | `0.1.1` |
| [生图 · dsh-image-gen](https://github.com/linhay-dsh-community/dsh-image-gen) | 用 OpenAI GPT Image 或 Grok Imagine 在 DSH 会话中生成、编辑和预览图片。 | `0.2.2` |
| [Codex 会话引用 · dsh-codex-session-reference](https://github.com/linhay-dsh-community/dsh-codex-session-reference) | 在当前 DSH 对话中用 `@` 引用本机 Codex 会话，不导入或修改原历史。 | `0.1.0` |
| [pstack for DSH · dsh-pstack](https://github.com/linhay-dsh-community/dsh-pstack) | Cursor pstack 的 DSH 移植版，用 `/poteto-mode` 启动工作流。 | `0.2.3` |
| [HarmonyOS NEXT 技能包](https://github.com/linhay/harmony-next.skills) | 提供 `/harmony-next` 技能和随包离线参考资料（上游来源）。 | `1.3.47` |
| [TritonKit（上游预览）](https://github.com/NeptuneKit/TritonKit) | 复用本机 macOS `triton` CLI，需 Node.js 22+ 和 DSH Full access（上游来源，安装 `DSH/`）。 | `0.1.4` |
| [输入框预测 · dsh-composer-prediction](https://github.com/linhay-dsh-community/dsh-composer-prediction) | 助手回合结束后预测下一条消息。Tab 只填入草稿，Esc 忽略。社区维护版，保留[上游 npm 版 0.7.8](https://www.npmjs.com/package/dsh-composer-prediction/v/0.7.8)。 | `0.7.10` |

**DSH 0.4.0-rc.1 用户**若已安装旧提交 `67be355` 的 Dubias，刷新索引后请重新安装。兼容提交 `1f1b643` 沿用了 `0.1.1` 版本号，可能不会显示更新提示。

**输入框预测的数据说明：** 启用插件后预测默认开启，默认使用最近不超过 10 条、合计不超过 6,000 字符的对话文本。正常情况下请求发往插件指定的模型或 DSH 部署默认模型；无法选择 DSH 路由且有可用凭据时，插件可走配置的 HTTP 端点。无需预测时，可在「设置 → 预测」关闭。

版本、兼容性和后续维护记录见 [Issue #1](https://github.com/linhay-dsh-community/.github/issues/1)。安装方式与反馈入口见各插件仓库。本组织与 DeepSeek 官方无关。
