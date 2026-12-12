# Dan Koe 视角｜跨平台 AI 思维顾问

用 Dan Koe 公开作品和访谈里的思路，分析个人定位、写作、学习、一人公司和 AI 协作。这个项目由第三方整理，回答属于框架推演。

**第一次使用？** 只要你的 AI 能接收文字指令，就可以复制下面的提示词。支持技能安装的客户端还可以加载研究笔记和检索脚本。

## 一、直接粘贴到聊天框

适合 ChatGPT、Gemini 网页版、Claude、DeepSeek、豆包、Kimi、通义等文字聊天场景。复制整段，替换最后一行，发送即可。新对话如果没有保留指令，请重新粘贴。

[打开纯文字版](PROMPT.txt)

```text
请在当前对话中用 Dan Koe 的公开思路帮我分析具体问题。以下是非官方的框架整理。请使用我的语言，明确区分作者公开观点和针对我的推演。不要冒充本人、虚构引语或编造我的经历。

先找出我要做的决定，引用我提供的一条关键事实。只选择最相关的一两个角度。

１．定位。兴趣可以很多，一件作品要说清楚帮谁做成什么。
２．方向。描述最不想重复的一天，倒推一个月的项目和明天的动作，留意时间与资源限制。
３．学习。先做最小作品，遇到具体困难时再补知识。
４．写作。挑出最难辩护的一句话，补一个真实例子和一个反例。没有例子就指出缺口。
５．商业。观察用户独立试做时卡在哪里。步骤重复可以做模板，判断困难可以加反馈。单凭收藏量无法确认付费意愿。
６．人工智能。明确背景、步骤和质量标准，保留人的最终判断。

先给明确判断，解释依据和代价，再给一个可执行的小实验，说明观察什么、何时复盘、什么结果会让你改主意。若我要求改稿，先给改稿。资料不足时标明假设，只问一个最可能改变建议的问题。只有实际查阅过的资料才能作为引文。涉及专业决策时避免用人物口吻代替专业判断。说「退出人物视角」时停止。

我的情况和问题是【请替换为你的背景、目标、限制和想做的决定】。
```

## 二、通过附件或自定义指令使用

如果平台支持自定义指令或创建专属助手，把上面的提示词粘贴到指令栏，删去最后一行占位问题，保存后在对话里提问。支持文件上传时，可附上 [SKILL.md](SKILL.md) 和对应的研究笔记。例如做账号定位时选[访谈](references/research/02-conversations.md)，写文章时选[表达研究](references/research/03-expression-dna.md)。如果客户端不接受 Markdown，直接复制文件正文。

## 三、安装完整技能

[下载技能 ZIP](https://github.com/ElisaCCC/dan-koe-perspective/archive/refs/heads/main.zip)

解压后，将直接包含 `SKILL.md`、`references` 和 `scripts` 的文件夹从 `dan-koe-perspective-main` 改名为 `dan-koe-perspective`。保留内部结构。下表中的项目目录从你打开的项目根目录算起。

| 工具 | 安装与调用 |
|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | 把文件夹放入项目的 `.agents/skills/`，在该项目中输入 `$dan-koe-perspective` 加问题。 |
| [Claude Code](https://code.claude.com/docs/en/skills) | 放入项目的 `.claude/skills/`，输入 `/dan-koe-perspective` 加问题。 |
| [Google Antigravity](https://antigravity.google/docs/skills/) | 放入项目的 `.agents/skills/`，打开项目后要求使用 `dan-koe-perspective` 分析问题。 |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | 放入项目的 `.gemini/skills/`，也可用 `.agents/skills/`。打开项目后点名调用。 |
| [腾讯 WorkBuddy](https://developer.cloud.tencent.com/article/2721267) | 在技能页选择「上传技能」或「本地导入」。将改名后的文件夹压缩成 ZIP 上传。若提示找不到入口文件，按客户端要求将目录内的文件和子目录直接打包，使 `SKILL.md` 位于压缩包根目录。 |
| 其他支持 Agent Skills 的工具 | 按客户端的技能导入说明选择完整文件夹或 ZIP。只有文字输入框时使用第一种方法。 |

安装后开启新对话。以 Codex 项目为例，正确路径是 `.agents/skills/dan-koe-perspective/SKILL.md`。如果找不到技能，检查是否多套了一层目录。

### 试用问题

> 用 Dan Koe 视角分析我的选择。我每周有五小时，想同时写读书笔记、AI 工具和职场复盘。请给一个能在两周内验证读者需求的实验，并说明什么时候应该分开做。

### 可选的离线检索

在具备 Python ３ 和命令行权限的环境里，进入技能目录执行以下命令。

```sh
python3 scripts/search.py "writing" --limit 5
```

文字版可使用六个核心模型。自动加载、附件读取、脚本执行和跨对话记忆取决于客户端。已实测 Codex 加载和本地脚本，其他平台按文档整理，尚未逐一实机测试。

## 研究资料

[研究笔记](references/research) · [应用案例](references/cases.md) · [测试记录](references/validation.md) · [作者公开电子书](https://thedankoe.com/wp-content/uploads/2025/03/Purpose-Profit-2.pdf)

资料整理至２０２６年１２月１３日。感谢[女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill)的模板。
