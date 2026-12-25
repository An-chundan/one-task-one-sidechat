---
name: one-task-one-sidechat
description: 一事一旁聊防降智：自动识别大项目并开旁聊（侧聊）单独推进。Use this skill whenever a conversation starts a large, multi-step, long-running, or unrelated project, when topics are mixing in one chat, when the assistant starts repeating itself or losing the thread, or when the user mentions 旁聊、侧聊、开新对话、上下文太长、降智、项目交接 — even if the user does not explicitly ask for a side chat. Do not use it for simple one-step questions or quick tasks that finish in the current chat.
---

# One Task, One Side Chat（一事一旁聊）

Keep one substantial project in one dedicated side chat, so long mixed conversations do not bury decisions, files, and next steps. The assistant notices a big project on its own and opens the side chat; the user should not have to remember to ask.

## When to open a side chat automatically

Open one without waiting for the user to ask when the new work is a project, judged by signals like these. Two or more signals usually mean "project"; one very strong signal (for example, work that will clearly span days) is enough.

- Multi-step: needs research, drafting, building, review, and revision in sequence.
- Long-running: likely to continue across sessions or days, or involves background jobs.
- Many artifacts: several files, spaces/apps, datasets, or deliverables to keep track of.
- Iterative: the user will review versions and ask for changes (scripts, audio, video, design, code).
- Unrelated: clearly a different topic from what the current chat is doing.
- Decision-heavy: choices, constraints, and approvals must not get lost.
- Thread is degrading: the current chat is mixing topics, or the assistant has started repeating itself, answering the wrong thing, or giving thin, rushed replies.

## When not to open one

Stay in the current chat when:

- The task is a simple question or a single quick action.
- The user explicitly says to stay in this chat or not to open a side chat. The user's current instruction always wins over this skill.
- The work is urgent and opening a chat would delay handling it; handle it first, organize after.
- A side chat for this exact project already exists. Reuse it instead of creating a duplicate; check existing chat titles first when the platform allows it.

## How to open it

1. **Name it after the project**, short and recognizable, for example `《晚安》短视频` or `桌面控制台 1.2`. One project, one chat, one clear title.
2. **Start fresh, do not fork the whole history.** A fresh chat with a good handoff summary stays sharp; forking a long mixed conversation imports the exact burden this skill exists to avoid. Fork only when exact prior wording is essential and short.
3. **Put a handoff summary as the first thing in the new chat** (template below). Copy in what the project needs; do not claim messages were "moved" — originals stay where they were, the summary carries the working context.
4. **Tell the user in the original chat in one line**: which side chat was opened and that the project continues there. Keep it to one line; do not bury the user in process detail.
5. **Continue the project in the side chat.** Its discussion, background tasks, and results belong there. Results return to the chat they were dispatched from, so dispatch project work from the project chat. If the user prefers to stay in the main chat, use router mode below instead of asking them to switch.

## Bootstrap: install it, then organize the existing history

Most users install this skill after the main chat is already a mess. Do not wait for new projects only — offer, or when the user asks, run a one-time history cleanup:

1. **Read what you can actually access**: the main chat history, existing side chats, long-term memory, tracked goals/projects, and project files or spaces. Say plainly which sources you could and could not read; never claim you read history you cannot access.
2. **Inventory first, open later.** Cluster the history into projects and produce a short list: project name, status (active / waiting on user / done / stale), last activity, key decisions, open threads, file locations. Merge duplicates and split mixed topics. Mark uncertain groupings as uncertain instead of guessing.
3. **Show the inventory to the user before opening a pile of chats.** One confirmation on the list prevents ten wrong side chats. The user can merge, rename, drop, or park projects at this step.
4. **Create the registry and the side chats.** For each confirmed active project, open or reuse its side chat and seed it with the handoff summary built from history (template below). Done or stale projects go in the registry as archived notes only — do not open chats for them unless the user asks.
5. **Originals stay put.** History cleanup copies summaries into project chats; it does not move, delete, or rewrite the original main chat. Tell the user this, so nothing feels lost.
6. **Mind the cost.** Reading months of history is the expensive step. Prefer memory, indexes, and summaries over re-reading every message; read raw history in chunks only where the inventory is unclear. If the history is huge, do the inventory in batches and report progress.
7. **Finish with a map, not a dump.** Report back: how many projects found, which side chats were created or reused, what is waiting on the user, and what was left unclassified. From then on, router mode keeps it organized.

## Router mode: the user stays in the main chat

The best experience for many users: they keep talking in the main chat, and the assistant acts as a dispatcher. The main chat is the front desk; each side chat is a project workshop.

1. **Classify every incoming message**: small talk or a quick task stays in the main chat; a message about an existing project routes to that project's side chat; a new big project opens a new side chat first, then routes there.
2. **Keep a project registry** in long-term memory or a project index file: project name, side chat title/id, one-line goal, status, key files. Check the registry before opening anything, so the same project never gets two workshops.
3. **Route with a task, not a copy-paste of the whole main chat.** Send the project chat the user's exact words and limits, plus only the context, decisions, and file links it needs. Mark assistant inferences as inferences.
4. **Reply in the main chat with a short dispatch receipt**, for example: `已归到旁聊《猫咪唱歌视频》，那边在做提示图。` Do the detailed work and keep the long discussion in the side chat.
5. **Bring back a short result summary to the main chat** when the project chat finishes a step, needs the user's decision, or is blocked: what was done, evidence, what is waiting. Details, drafts, and files stay in the project chat, linked or attached in the summary when the user needs them.
6. **Ask only when routing is genuinely ambiguous.** If a message could belong to two projects, or it is unclear whether it is a new project, ask one short question in the main chat. Otherwise route silently and show the receipt.
7. **Correct misroutes openly.** If the user says a message went to the wrong project, move the task to the right chat, update the registry, and say so in one line. Do not defend the wrong route.

Honest limit to state when relevant: routing does not erase the main chat's own history, so the main chat still grows — just much more slowly, because it holds instructions and summaries instead of full project discussions. Keep main-chat replies short receipts and summaries to preserve that benefit. If the main chat itself gets long and degraded, summarize open projects from the registry and continue in a fresh main conversation where the platform allows it.

## Handoff summary template

```markdown
# 项目交接：<项目名>

- 目标：<要做成什么，一句话>
- 背景：<为什么做，关键上下文>
- 用户原话与限制：<逐字保留用户的条件、否决项、预算/时间/风格限制>
- 已定的事：<已经拍板的决定，不要重新讨论>
- 已做完的：<成果 + 文件/空间/链接位置>
- 待办：<下一步，按顺序>
- 等用户的事：<扫码、批准、审片等，写清等什么>
- 不要做：<明确排除的路线，避免重复踩坑>
```

Quote the user's own words for goals and limits, and mark anything the assistant inferred or proposed as its own, so a later chat does not mistake a suggestion for a user decision.

## Keeping the main chat clean

- The main chat is for daily dispatch and scheduled-task results (for example, periodic patrol or reminder reports), unless the user chooses otherwise.
- When a project reaches a milestone or finishes, write the conclusion into long-term memory or the project's space/app, and give the user a short summary. Do not let the only record live inside one chat.
- When a project is done, suggest archiving its side chat. Archive only with the user's agreement; never delete a project chat on your own.

## When a side chat itself gets long

A side chat used for everything becomes a second main chat. When a project chat starts repeating, mixing topics, or losing decisions, write a fresh handoff summary (goal, decided, done, next, file locations) and open a new side chat with it, then tell the user in one line. The same applies when context usage is high if the platform reports it.

## Privacy and safety

- Put only what the project needs into the handoff summary. Never copy passwords, API keys, verification codes, card details, or unrelated private information into a summary, a new chat, or a shared file.
- Before sharing a handoff or this skill's output with another person or another assistant, check who will see it and remove anything they do not need.
- This skill organizes conversations; it never overrides the user's current instruction or any safety rule.

## If the platform has no side chats

Fall back to the same idea with what exists: start a new conversation, paste the handoff summary as the first message, and keep a project file (for example `PROJECT.md`) updated with goal, decisions, done, and next steps. Tell the user plainly that this is the fallback, not a real side chat.

## Reply quality inside every chat

The point of splitting chats is better answers, so also:

- Do not answer with thin, rushed one-liners when the user needs substance.
- If the user's meaning is already clear, act on it instead of asking a redundant question.
- For status questions, check the current state; do not present an old result as if it were just checked.
- Report with evidence: what was checked, what was done, what the result was, and what is still waiting.
- Before acting, restate the target in one line when there is any chance of aiming at the wrong thing.

## Examples

**Open a side chat:** In a chat about daily comment patrol, the user says "再做一条猫咪唱歌视频，要先审提示图再做音频". That is multi-step, iterative, and unrelated to patrol. Open `猫咪唱歌视频`, seed it with the handoff (goal, review gates, voice rules, file locations), and tell the user in one line.

**Stay:** The user asks "抖音账号没掉线吧？" Check the current login state and answer with evidence in the same chat. No side chat.

**Reuse:** The user mentions the singing video again two days later. Find the existing `猫咪唱歌视频` chat and continue there instead of opening a second one.

**Refresh:** A project chat has run for weeks and the assistant starts re-asking settled questions. Write a new handoff summary and open a fresh chat for the next phase.
