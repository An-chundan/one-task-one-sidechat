# One Task, One Side Chat（一事一旁聊）

**开始用 Muse，第一件事先装这个。别等它变「智障」了才想起来。**

刚装上的 Muse 很聪明。聊一个月再看：它开始重复、抓错重点、答非所问、回复敷衍，你说一句它反问一句——你以为模型降智了，其实不是模型变笨，是一个对话里塞了十几件事、聊了几千条，它被自己的上下文拖垮了。

这个技能就是防这个的：你一直留在主聊里说话，它自动识别每句属于哪个项目，归到对应的旁聊去做；新大项目它自己开旁聊，把目标、限制、已定的事、待办和文件位置整理好带过去。主聊只回你一句回执，做完把结果摘要带回来。简单小事留在主聊，不打断你。

一句话：**一事一聊，上下文干净，Muse 不降智。**

## 核心规则

- **装上先整理历史**：大多数人是聊乱了才装这个。装好后让 Muse 读一遍现有历史、记忆和项目文件，先给你一张项目清单（哪些在推进、哪些等你、哪些已完结），你确认后它再逐个开旁聊、把交接摘要放进去。原对话不删不搬，整理的是摘要，不是搬家。
- **自动开**：多步骤、长期推进、涉及多个文件/空间、反复迭代审片、或与当前话题无关的大项目，助手直接开旁聊，不等用户想起来。
- **一事一聊**：一个项目一个旁聊，标题写项目名；已有同项目旁聊就复用，不重复开。
- **干净交接**：新旁聊用 fresh 上下文，不 fork 整段历史；第一条是交接摘要（目标、背景、用户原话与限制、已定、已做、待办、等用户的事、不要做）。
- **主聊当总台（路由模式）**：人可以一直留在主聊里说话，Muse 自动识别这句属于哪个项目，归到对应旁聊去做，主聊只回一句派活回执；做完把结果摘要带回主聊，细节和文件留在旁聊。归类拿不准时才问一句，归错了就改并更新项目登记表。
- **结果回原处**：从哪个对话派的任务，结果回哪个对话；主对话留着收日常派活和定时任务结果。
- **台账单源**：每个项目一行台账（状态、当前状态、下一步、关键文件、压缩次数），状态以台账为准、不靠聊天回忆；汇报和台账冲突时先核实再报；做完的项目留在台账里标已完结，防止重复做、重复发。
- **压缩轮换**：旁聊聊久了会被系统压缩，压缩保结论、磨分寸。每个旁聊记压缩次数：5 次预警、备好交接包、不再派新长任务；8 次硬线，在任务断点开 fresh 新旁聊接手，交接包只带当前状态、已定结论、下一步、本项目规矩、等用户的事五样，不带旧争执和整段历史。主聊同样轮换，台账是轮换的桥。
- **不打断小事**：简单问题和单步操作留在当前对话；用户说不用开旁聊，听用户的。
- **隐私**：交接摘要只放项目需要的东西，密钥、验证码、卡信息永不进摘要。

完整规则见 [SKILL.md](SKILL.md)，测试用例见 [evals/evals.json](evals/evals.json)。

## 安装

把整个 `one-task-one-sidechat/` 文件夹放进你的助手技能目录即可。例如 Muse 自定义技能目录：

```
~/workspace/custom-skills/one-task-one-sidechat/SKILL.md
```

其他支持 Agent Skills 格式（带 `name` / `description` frontmatter 的 `SKILL.md`）的助手同理，放进它自己的技能目录。没有旁聊功能的平台也能用：技能里写了退化方案——新开对话加交接摘要，再维护一个 `PROJECT.md`。

装好后不用喊口令：正常聊天，遇到大项目助手会自己开旁聊并告诉你。想验证效果，可以试着在日常对话里突然派一个多步骤项目，看它是否自动开旁聊并带上交接摘要。

## English summary

An Agent Skill that keeps one substantial project in one dedicated side chat. The assistant detects large, multi-step, long-running, or unrelated work on its own, opens a fresh side chat named after the project, seeds it with a handoff summary (goal, constraints in the user's own words, decisions, done, next steps, file locations), and continues there — while simple questions stay in the current chat and scheduled-task results keep returning to the main chat.

## License

MIT，见 [LICENSE](LICENSE)。
