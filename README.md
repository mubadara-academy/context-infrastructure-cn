# Context Infrastructure

[English](https://github.com/mubadara-academy/context-infrastructure-en) | [العربية](https://github.com/mubadara-academy/context-infrastructure-ar) | 中文

## 一个文件夹，告诉 AI 你是谁、怎么做事

AI 对你一无所知时，只能给出笼统的回答。这里准备了一组普通的文本文件：你是谁、身边有哪些名字、你喜欢怎么做事、怎么下判断。写一次，边用边改，以后每个新对话都能读到。

没有技术背景也能开始。

## 十分钟开始用

1. 点 **Code**，再点 **Download ZIP**，下载后解压。
2. 把文件夹放到你记得住的地方，改成喜欢的名字。这就是你的工作区。
3. 用你的 AI 工具打开这个文件夹，比如 Codex、Claude Code 或 Grok Build。
4. 对它说：「读 AGENTS.md，然后问我几个问题，和我一起填好 USER.md。」
5. 做 [example/README.md](example/README.md) 里的两个练习，再和 [answers.md](answers.md) 对照。

用的是别的 AI 工具？只要能打开文件夹，先让它读 `AGENTS.md` 就行。

## 里面有什么

| 部分 | 用来做什么 |
|---|---|
| `USER.md`、`names.md`、`perspectives.md` | 你自己、你身边的名字、你怎么下判断。由你来填 |
| `BEHAVIOR.md` | AI 该怎么和你一起做事 |
| `skills/` | 35 份常见任务的简短指南，先用其中 4 份 |
| `principles/` | 44 条工作原则，分 5 组 |
| `jobs/` | 5 段可以按时间表运行的要求 |
| `tools/` | 3 个小程序，分别用于定时任务、统计和发帖 |
| `example/` | 用一家虚构的利雅得配送公司做练习 |

第一天不需要全部用上。先填好 `USER.md`，用最开始的 4 份技能，其他的需要时再加。

## 保护隐私

- 填好的工作区是你自己的，不要传到公开的地方。
- AI 服务能看到它读过的文件。不要写密码、密钥、证件号码和别人的私人信息。
- AI 会出错。重要的内容发出去之前要检查。

## 想继续学

这个项目配合 [Mubadara AI 学院](https://mubadara.ai/zh)的 [AI Builders](https://mubadara.ai/zh/courses/ai-builders) 课程使用，单独用也可以。

它是我们在 [grapeot/context-infrastructure](https://github.com/grapeot/context-infrastructure) 的基础上，为自己的学员重写的版本。每一部分的来历见 [SOURCES.md](SOURCES.md)。两个项目都采用 [MIT 许可](LICENSE)。
