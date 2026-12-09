# linhay-dsh-community

面向 DeepSeek Harness（DSH）的非官方社区插件索引。

在 DSH 的「插件 → 发现 → 添加索引源」添加 [JSON 索引地址](https://raw.githubusercontent.com/linhay-dsh-community/.github/refs/heads/main/index.json)。未看到「发现」时，先启用「实验性插件 → 自定义插件索引」。

| 插件 | 用途 |
| --- | --- |
| [生图 · dsh-image-gen](https://github.com/linhay-dsh-community/dsh-image-gen) | 用 OpenAI GPT Image 或 Grok Imagine 在 DSH 会话中生成、编辑和预览图片。 |
| [Codex 会话引用 · dsh-codex-session-reference](https://github.com/linhay-dsh-community/dsh-codex-session-reference) | 在当前 DSH 对话中用 `@` 引用本机 Codex 会话，不导入或修改原历史。 |
| [pstack for DSH · dsh-pstack](https://github.com/linhay-dsh-community/dsh-pstack) | Cursor pstack 的 DSH 移植版，用 `/poteto-mode` 启动工作流。 |

安装方式、宿主兼容性和反馈入口见各插件仓库。本组织与 DeepSeek 官方无关。

## 上游项目（仅链接）

这两项由各自的上游仓库维护。本索引不镜像源码、不重发安装包，也不把它们添加为 DSH「发现」中的可安装条目。

| 项目 | 上游入口 |
| --- | --- |
| [HarmonyOS NEXT 技能包](https://github.com/linhay/harmony-next.skills) | [技能发布与下载](https://github.com/linhay/harmony-next.skills/releases/latest) |
| [TritonKit](https://github.com/NeptuneKit/TritonKit) | [DSH 插件预发布](https://github.com/NeptuneKit/TritonKit/releases/tag/dsh-tritonkit-host-v0.1.4) |

版本、兼容性及后续收录进度见 [Issue #1](https://github.com/linhay-dsh-community/.github/issues/1)。
