<div align="center">

# Compare Solution Paths
### 从结果倒推方案

**如果从没听过最初提到的工具，你会怎样解决这个问题？**  
*If the first tool had never come up, how would you solve the problem?*

[简体中文](#中文)　·　[English](#english)　·　[SKILL.md](./SKILL.md)　·　[MIT License](./LICENSE)

</div>

---

## 中文

一个给编程助手用的轻量 Skill。它从对话里找出真正要完成的操作，比较从不同工具出发的代价，再用一个小测试决定先走哪条路。只有 Markdown 指令和可选的 Codex 显示配置，无需运行脚本。

### 一支麦克风，三条路

假设你想坐在一台电脑前，给几台远程电脑上的 AI **说话、贴截图、传文件**。你先问了「能给远程桌面 A 加麦克风吗？」

| 从哪里开始 | 需要补什么 | 先验证什么 |
| :--- | :--- | :--- |
| A 已经能传截图和文件 | 网络音频和虚拟麦克风 | 远端应用能否识别录音设备？ |
| B 已经能映射麦克风 | 跨设备剪贴板 | 截图能否贴进目标应用，又不会同步给其他电脑？ |
| 只需要说话输入文字 | 本地听写，再传文字 | 用户是否还需要保留原始声音？ |

第三条路省掉了音频传输。只要原始声音是硬要求，就可以立即排除它。前两条路谁更合适，取决于目标机器上的实测结果。

### 什么时候用

- **越改越复杂时**，从验收结果往回推，逐步检查哪些依赖可以去掉。
- **两个工具各有短板时**，反过来补一次，看看哪项能力更难替代。
- **搜索被产品名限制时**，把缺口写成独立需求，去相邻领域找现成做法。

如果你已经选定路线，只需要执行，Skill 会尊重这个决定。默认回答只保留建议、关键理由和能改变选择的验证。

### 安装与试用

将仓库克隆到助手的技能目录下，保留文件夹名 `compare-solution-paths`。以下是项目级安装示例，按所用工具选一条，在项目根目录运行。

```sh
# Codex / DeepSeek Harness / Antigravity
git clone https://github.com/saerdodus/compare-solution-paths.git .agents/skills/compare-solution-paths

# Claude Code
git clone https://github.com/saerdodus/compare-solution-paths.git .claude/skills/compare-solution-paths
```

也可以手动复制 [SKILL.md](./SKILL.md) 到对应的同名文件夹。Codex 的 [界面配置](./agents/openai.yaml) 可选。各客户端的自动发现方式可能不同。

> 试试这样问  
> 我想给文件管理器开发备份插件。结合我已有的 NAS，从恢复文件这个目标倒推，哪条路最省维护？先验证什么？

---

## English

A small skill for coding agents making technical decisions. It picks up clues across a conversation, works backward from a successful outcome, and identifies a quick test that could change the recommendation. The instructions are in Chinese. The only extra file needed for Codex display customization is optional.

### One microphone, three paths

Imagine you want to **dictate, paste screenshots, and transfer files** to AI apps on several remote PCs. Your first question is “Can we add microphone support to remote desktop A?”

| Starting point | Missing capability | First useful test |
| :--- | :--- | :--- |
| A already handles screenshots and files | Network audio and a virtual microphone | Can the remote app see the recording device? |
| B already forwards the microphone | Cross-device clipboard sync | Can you paste into the intended app without sharing the screenshot with other machines? |
| You only need dictated text | Local dictation followed by text transfer | Does the app need to receive the original audio? |

Local dictation removes the audio transport step. A requirement to preserve the original voice rules it out immediately. The choice between A and B depends on what works on the target machines.

### When to use it

- **A workaround keeps growing.** Start at the acceptance test and remove unnecessary dependencies.
- **Two tools have different strengths.** Try filling the opposite gap. Which capability is harder to replace?
- **Search results all point to the same product.** Describe the missing function on its own and look for other fields that already solve it.

An explicit implementation choice stays in place. By default, expect a recommendation, the deciding reason, and one check that could change the decision.

### Install and try

Run one of the [project-level commands above](#安装与试用) from your project root. Alternatively, copy [SKILL.md](./SKILL.md) into a folder named `compare-solution-paths` under your agent’s skills directory. The [Codex UI metadata](./agents/openai.yaml) is optional. Discovery behavior varies by client.

> Try this prompt  
> I’m about to build a backup plugin for my file manager. I already have a NAS. Working backward from restoring a lost file, which option would take the least maintenance? What should I test first?

---

<div align="center">

[Codex](https://developers.openai.com/codex/skills/) · [Claude Code](https://code.claude.com/docs/en/skills) · [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness/blob/HEAD/docs/subsystems/skills.md) · [Antigravity](https://antigravity.google/docs/skills)

[MIT](./LICENSE) · [saerdodus](https://github.com/saerdodus)

</div>
