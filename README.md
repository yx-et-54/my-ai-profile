# 我的 AI 个人档案

一份给「任何 AI」看的个人说明书：我是谁、在做什么、希望你怎么回答，全部写成机器可读的 Markdown。

换到 ChatGPT、Claude、豆包、Cursor 或任何新工具，不用再从头解释一遍自己。

## 文件说明

| 文件 | 用途 |
| --- | --- |
| `profile.md` | 完整档案，唯一事实源。改内容只改这里 |
| `AGENTS.md` | 给编码类 AI（Cursor / Codex / Copilot / 其他 Agent）自动读取的精简指令 |
| `CLAUDE.md` | 给 Claude Code 的入口，指向 `profile.md` |
| `custom-instructions.md` | 可直接粘进 ChatGPT / 豆包「自定义指令」的精简版 |

## 四种用法

**1. 丢链接（最省事）**

把下面这个地址发给任意 AI，并说「先读这个，之后按里面的约定回答我」：

```
https://raw.githubusercontent.com/yx-et-54/my-ai-profile/main/profile.md
```

**2. 粘贴全文**

复制 `profile.md` 的内容，作为新对话的第一条消息。

**3. 写进自定义指令**

把 `custom-instructions.md` 的内容贴进 ChatGPT 的「自定义指令」或豆包的「个人设定」，以后每个新对话自动生效。

**4. 编码工具自动读**

- Cursor / Codex / Copilot 等会自动读取仓库根目录的 `AGENTS.md`
- Claude Code 会自动读取 `CLAUDE.md`
- 其他工具在系统提示里加一句「先读 AGENTS.md」即可

## 维护方式

- 身份、目标、项目有变化时，只改 `profile.md`
- `AGENTS.md`、`CLAUDE.md`、`custom-instructions.md` 是精简派生物，改完主文件后同步一下关键约束
- 建议每次改动都更新 `profile.md` 顶部的「最后更新」日期

## 关于隐私

本仓库是公开的，所以刻意不放：手机号、邮箱、身份证、住址、公司内部信息、任何密钥。

如果以后想放更私密的内容，把仓库改成 Private，或者另建一个私有仓库放敏感版本，公开这份只留通用信息。