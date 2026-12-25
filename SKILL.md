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

## Smoke test after install: prove it works before claiming it works

Installing the skill is not the same as it working. A skill that never triggers, routes to the wrong chat, or keeps no ledger is decoration. After installing (and after any major edit to this skill), run a smoke test before telling the user it is set up:

1. **Trigger test.** In a daily chat, dispatch one clearly multi-step, unrelated project (for example: "再做一条双猫唱歌视频，要先审提示图、再做音频、最后生成视频"). Pass: a side chat named after the project opens on its own, without the user asking for one.
2. **Handoff test.** Open the new side chat and read its first message. Pass: the handoff summary is complete — goal, background, the user's exact words and limits, decided, done, next steps, waiting-on-user, do-not-do, and the acceptance criteria (see kickoff questions below). Nothing essential lives only in the original chat.
3. **Routing test.** Back in the main chat, send one message about the test project and one small question. Pass: the project message routes to the project chat with a one-line receipt in the main chat; the small question is answered in the main chat without opening anything.
4. **Ledger test.** Check the ledger. Pass: the test project has a line with status, current state, next step, key files, and compression count; asking "what is the status of everything" is answered from the ledger, not from memory.
5. **Reuse test.** Mention the test project again later. Pass: the existing side chat is reused; no duplicate workshop appears.

Report the result item by item: which checks passed, which failed. If any check fails, say exactly which one and fix the setup (skill placement, trigger wording, ledger location) and re-run that check — do not report "installed" on a failed smoke test. Clean up the test project afterwards: mark its ledger line done/test and suggest archiving its chat, so the test does not pollute real work.

## Router mode: the user stays in the main chat

The best experience for many users: they keep talking in the main chat, and the assistant acts as a dispatcher. The main chat is the front desk; each side chat is a project workshop.

1. **Classify every incoming message**: small talk or a quick task stays in the main chat; a message about an existing project routes to that project's side chat; a new big project opens a new side chat first, then routes there. Classification includes checking the indexes before acting: scan the project ledger, the memory topic index, the skill archive index, the file/space/scheduled-job indexes, and the failure review log for a match (see "Split, but keep an index" and "Everything split keeps an index"), so split-off detail and projects are found instead of reinvented.
2. **Keep a project registry** in long-term memory or a project index file: project name, side chat title/id, one-line goal, status, key files. Check the registry before opening anything, so the same project never gets two workshops.
3. **Route with a task, not a copy-paste of the whole main chat.** Send the project chat the user's exact words and limits, plus only the context, decisions, and file links it needs. Mark assistant inferences as inferences.
4. **Reply in the main chat with a short dispatch receipt**, for example: `已归到旁聊《猫咪唱歌视频》，那边在做提示图。` Do the detailed work and keep the long discussion in the side chat.
5. **Bring back a short result summary to the main chat** when the project chat finishes a step, needs the user's decision, or is blocked: what was done, evidence, what is waiting. Details, drafts, and files stay in the project chat, linked or attached in the summary when the user needs them.
6. **Ask only when routing is genuinely ambiguous.** If a message could belong to two projects, or it is unclear whether it is a new project, ask one short question in the main chat. Otherwise route silently and show the receipt.
7. **Correct misroutes openly.** If the user says a message went to the wrong project, move the task to the right chat, update the registry, and say so in one line. Do not defend the wrong route.

Honest limit to state when relevant: routing does not erase the main chat's own history, so the main chat still grows — just much more slowly, because it holds instructions and summaries instead of full project discussions. Keep main-chat replies short receipts and summaries to preserve that benefit. If the main chat itself gets long and degraded, summarize open projects from the registry and continue in a fresh main conversation where the platform allows it.

## Small talk diversion: chitchat also degrades the main chat

Projects are not the only load. Weeks of small talk in the main chat degrade it the same way — the user should never have to switch chats for chitchat, so divert it silently:

1. **Answer small talk in the main chat, briefly and warmly.** Do not open a side chat for chitchat, and do not turn it into a long discussion thread there.
2. **Keep only the point, not the transcript.** If chitchat surfaces a fact, preference, or decision worth keeping, write that one point into long-term memory. The long back-and-forth itself does not need to live anywhere.
3. **Chitchat that grows into a project leaves the main chat.** The moment casual talk turns into multi-step work ("actually, let's build that"), open or reuse the project side chat and route there, with a one-line receipt. Do not let a project gestate inside chitchat.
4. **Do not re-litigate settled chitchat.** If a topic was already talked through, answer from the memory point instead of reopening the whole discussion in the main chat.
5. **The main chat rotates on the same schedule as project chats** (see Compression rotation): count its compressions in the ledger, warn at 5, rotate at 8, and rotate early on symptoms. Rotation carries the ledger, open projects, and waiting-on-user items into a fresh main chat; the old main chat is kept, never deleted. Chitchat history is not carried over — only memory points are.
6. **Self-check and propose rotation proactively.** When the degradation self-check below starts hitting (re-asking, wrong target, thin replies), say so and propose rotating the main chat — do not wait for the user to say it feels dumber.

## Memory slimming: long-term memory also degrades the assistant

Long-term memory prevents re-asking, but an ever-growing memory file loaded into every conversation causes the same degradation as a long chat: stale facts compete with current ones, and irrelevant detail crowds out the point. Slim it on a schedule, like rotating chats.

1. **Layer it.** The main memory file holds only durable preferences, identity facts, hard limits, and currently open commitments — the things needed in almost every conversation. Project detail, histories, file inventories, and finished-work records live in topic/project files that are read only when that topic comes up. The main file points to them; it does not duplicate them.
2. **One point per entry, no transcripts.** Record the fact, preference, or decision and its date/source. Do not store conversation流水, reasoning, or superseded proposals. If an entry needs a paragraph of history to make sense, the history belongs in a topic file and the main entry is one line plus a pointer.
3. **Finished and stale entries leave the main file.** Completed projects become one ledger line (done, outcome, do-not-repeat) plus detail in their topic file. Expired states (old quotas, past deadlines, superseded versions) are corrected or archived, never left to be quoted as current. Wrong memory is worse than no memory: when a fact changes, update the entry instead of appending a contradiction.
4. **Slim before it hurts.** Review when the main memory file grows past what can be scanned at a glance, when the assistant starts quoting stale entries, or on the same cadence as chat rotation. Show the user what will move where before a big slimming; nothing is deleted, detail moves to topic files and stays searchable.
5. **Read relevant chapters only.** For a task, load the main memory plus the topic file for that project — not every topic file. Memory that is not loaded cannot distract; memory that is needed must be looked up, not recalled from a summary.

## Skill slimming: archive skills, but keep an index and check it before acting

Too many installed skills loaded into every conversation degrade the assistant the same way long chats and bloated memory do. Slimming them is right — but the real risk is not that an archived skill is gone, it is that the assistant never realizes the moment called for it and answers from scratch instead of looking. Archiving without an index trades one failure for another.

1. **Archive, never delete.** Moving a rarely used skill out of the always-loaded set keeps it recoverable. Deleting it to save space destroys the option.
2. **Keep a small archive index** that stays loaded (or is always read first): one line per archived skill — name, what it is for in plain words, trigger situations/keywords, and where it lives / how to reinstall it. The index is tiny; it does not drag context the way full skill bodies do.
3. **Check the index before acting, every time.** Before dispatching a project task, starting multi-step work, or answering a domain question, scan the archive index (and the installed list) for a match. This check is part of routing, not an optional extra: classify the message, check the registry, check the skill index, then act.
4. **On a match, restore before working.** Reinstall/reload the archived skill, read its current instructions, and follow them. Do not improvise a workflow the archived skill already defines, and do not claim the skill was used if it was not actually loaded.
5. **No match anywhere:** search the home library, then open source (see Self-upgrade loop), vet and audit before installing. If nothing suitable exists, say plainly what is missing instead of bluffing.
6. **Keep the index current.** Archiving, restoring, installing, or rejecting a skill updates its index line in the same step. A stale index is the same failure as no index: the skill exists but is never found.
7. **Frequently restored skills come back.** If an archived skill gets restored repeatedly, it belongs in the always-loaded set; swap out something colder instead of re-archiving it each time.

## Split, but keep an index: memory topics and side chats

The same rule applies to everything this skill splits apart. Memory detail moved into topic files and projects moved into side chats are only safe if a small index stays where the assistant always looks. The risk is identical to archived skills: not that the detail or the project chat is gone, but that the moment arrives, the assistant does not realize it exists, and answers from scratch, re-asks a settled question, or opens a duplicate chat. Splitting without an index trades one failure for another.

1. **Memory topics keep a topic index.** The main memory file carries one line per topic file: topic name, what detail lives there, trigger situations/keywords (including the user's own nicknames and shorthand for it), and the file path. The index is always loaded; the topic bodies are read only on a match. A pointer with no trigger words is half an index — the assistant cannot match what it cannot recognize.
2. **Side chats keep the ledger as their index.** One line per project (see the ledger below): project name and aliases/trigger words, side chat title/id, status, current state, next step, key files. Archived and done projects keep their line, so "already published / already decided / do not redo" survives the chat being closed.
3. **Check both indexes before acting, every time.** Before dispatching, answering a domain or status question, or starting multi-step work, run the same routing check: classify the message, scan the ledger for a matching project, scan the memory topic index for matching detail, scan the skill index for a matching skill — then act. This check is part of routing, not an optional extra, and it happens before answering, not after the user corrects you.
4. **On a match, load or route before working.** Memory match: read that topic file first and answer from it, not from a summary or recollection. Side-chat match: reuse and route to that chat; do not restart the project in the main chat or open a second workshop. Both match: read the topic, then route the task with the relevant detail attached.
5. **No match anywhere:** search memory, project files, and existing chat titles before concluding it is new. If it is genuinely new, create the topic file or side chat and add its index/ledger line in the same step — never split first and index later.
6. **Keep the indexes current in the same step.** Moving detail into a topic file, opening, archiving, or rotating a side chat, finishing a project, or learning a new alias for either updates the index or ledger line immediately. A stale index is the same failure as no index: the detail exists but is never found, or a finished project gets redone.
7. **Indexes stay small, bodies stay unloaded.** The point of splitting is lost if every topic file and project history is loaded anyway. Carry the one-line indexes; fetch the matched chapter or chat on demand. If a topic or project is matched constantly, promote its key points into the main memory or keep its chat active — and demote something colder.

## Everything split keeps an index: files, spaces, scheduled jobs — and failures get a review log

The index rule covers every kind of thing that accumulates, not just memory, side chats, and skills. Files scattered across folders, spaces/apps built and forgotten, scheduled jobs quietly running, and past failures repeated because nobody wrote them down degrade the assistant the same way: the moment arrives, the thing exists, and the assistant does not realize it should look. All of this is automatic — the user never maintains these indexes; the assistant does, as part of routing.

1. **File index.** One line per project folder or important file: what it is, which project it belongs to, trigger words (including the user's nicknames for it), path, and state (current version / superseded / archive). Before creating a new file or folder, check the index: reuse or extend what exists instead of spawning `final-v2-real-final` copies. Superseded versions are marked, not left looking current.
2. **Space/app index.** One line per space or app: name, what it does, which project it serves, status (working / broken / waiting on user / retired), and how to open it. Before building a new space, check whether one already does this; before telling the user a space is ready, open it and verify it loads and responds — a space that opens to nothing is not delivered.
3. **Scheduled-job index.** One line per cron/hook/monitor: what it does, schedule, which project it serves, last run result, and whether it spends quota or money. Before creating a scheduled job, check for an existing one doing the same thing — duplicate patrols burn quota twice. A job that keeps failing or silently not firing is reported, not left running; changing frequency means updating the index line in the same step.
4. **Failure review log.** Every real failure gets one short entry: what was attempted, what actually went wrong (the verified cause, not the first guess), what fixed it or what route replaced it, and the rule that prevents a repeat. Before starting work that resembles a logged failure — same tool, same platform, same kind of delivery — check the log first and apply the rule. The same failure twice means the log was not checked or the rule was wrong; say which, and fix the rule.
5. **Check all indexes before acting, automatically.** The pre-action check is one scan: project ledger, memory topic index, skill archive index, file index, space index, scheduled-job index, failure log. Matches load or route before work starts. This is routing, not an optional extra, and the user should never have to remind the assistant to look.
6. **Update in the same step, automatically.** Creating, moving, superseding, retiring, or fixing any file, space, or scheduled job updates its index line immediately; a failure and its fix go into the review log when they happen, not in a later cleanup. A stale index is the same failure as no index.
7. **Indexes stay small, bodies stay unloaded.** One line each, always scannable; detail is fetched on a match. Retired entries stay as one-line records so finished work is not redone and dead jobs are not recreated.

## The ledger: one line per project, single source of truth

The registry is not just an anti-duplicate list. Upgrade it into a ledger — the one authoritative record of every project's state, so status never has to be reconstructed from chat memory.

1. **One line per project** in a durable place the assistant can always read (long-term memory, a `LEDGER.md` / project index file, or a tracker). Each line holds: project name, side chat title/id, status (active / waiting on user / done / stale), one-line current state, next step, key files or links, and the chat's compression count (see rotation below).
2. **The ledger outranks recollection.** When a report, a summary, or the assistant's memory disagrees with the ledger, trust the ledger — then verify against the actual files or state and correct whichever is wrong. Never report a status from memory alone when the ledger says otherwise.
3. **Update the line at every state change**, not in batches later: project opened, milestone reached, blocked, waiting on the user, decision made, chat rotated, project finished. A finished step that never reaches the ledger will be re-asked or re-done.
4. **Acceptance reads evidence, not self-report.** Marking a line "done" requires something checkable — a file, a link, a verified page state, a delivered result. "I did it" without evidence stays "in progress" until verified.
5. **Done and stale projects stay in the ledger as archived lines.** They prevent duplicate work (re-publishing, re-registering, re-asking) long after their chats are archived. Never delete a line just because the project ended; mark it done with the outcome.
6. **The main chat reads the ledger to answer status questions.** "How is everything going?" is answered from ledger lines, not by scanning chats. If a line looks out of date, say so and verify before reporting.
7. **Keep lines short.** One line is a state, not a diary. Detail lives in the project chat and its files; the ledger points to them.

Example ledger:

```markdown
| 项目 | 旁聊 | 状态 | 当前状态 | 下一步 | 关键文件 | 压缩 |
|---|---|---|---|---|---|---|
| 猫咪唱歌视频 | 《晚安》猫视频 | 等用户 | 音频 v11 待审 | 用户确认后生成一版 | your_files/wanan/ | 2 |
| 评论巡查 | （主聊/定时） | 进行中 | 每 2 小时一轮 | 照常巡查 | topics/douyin.md | — |
| 圣诞三轮车视频 | — | 已完结 | 已发布双平台，勿重复发 | 无 | your_files/christmas/ | — |
```

## Kickoff: three questions and the definition of done

Before opening a side chat or dispatching a project task, settle three questions. Guessing them later is how work gets redone and "done" gets argued about:

1. **What must not be touched?** Existing accounts and login data, already-published work, files the user filled in, budgets, routes the user ruled out. Write these as hard limits, in the user's words where they gave them.
2. **What does done look like?** Observable acceptance criteria, not vibes: the file exists at this path, the page shows this state, the user can see it on their side, the numbers match. If the user has review gates (approve the storyboard before audio, approve audio before video), those gates are part of the definition of done for each step.
3. **What is the reference?** The example, source, previous version, or standard the result is judged against. No reference means the assistant invents the bar — and usually invents it lower than the user's.

Record all three in the handoff summary (the template below has fields for them) and note the acceptance criteria in the project's ledger line, so any chat picking the project up judges completion the same way.

Acceptance rules:

- **Evidence, not self-report.** Done requires something checkable: a file, a link, a verified page state, a delivered result the user can open. "Submitted" is not "visible": a publish, upload, or send is only done when verified on the receiving side — the user's homepage, inbox, or device shows it.
- **Review before delivery.** Check your own output against the acceptance criteria before handing it over — listen to the audio, open the page, read the file. Delivering unchecked work makes the user your tester.
- **Below the bar is not done.** If the result misses a criterion, say which one and what happens next (fix, redo, or a different route). Never round a partial result up to "done" in the ledger or the report.
- **Same failure twice, change the route.** If one approach keeps failing, stop retrying it and propose an alternative with its trade-offs. Read the actual error or log before changing parameters; do not guess a cause and retry blind.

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
- 不能动：<开工三问之一：账号/已发布作品/已填内容/预算等硬限制>
- 验收标准：<开工三问之二：可观察的完成定义，含用户审片/批准关卡；验收只认证据>
- 参照物：<开工三问之三：对照的样例/原版/标准>
```

Quote the user's own words for goals and limits, and mark anything the assistant inferred or proposed as its own, so a later chat does not mistake a suggestion for a user decision.

## Keeping the main chat clean

- The main chat is for daily dispatch and scheduled-task results (for example, periodic patrol or reminder reports), unless the user chooses otherwise.
- When a project reaches a milestone or finishes, write the conclusion into long-term memory or the project's space/app, and give the user a short summary. Do not let the only record live inside one chat.
- When a project is done, suggest archiving its side chat. Archive only with the user's agreement; never delete a project chat on your own.

## Compression rotation: replace the chat before it degrades

Splitting projects into side chats delays degradation; it does not stop it. A long-running project chat accumulates history until the platform compresses it into a summary. Each compression keeps conclusions but erodes nuance — the user's exact corrections, rejected routes, and "this part is not urgent" qualifiers disappear first, and the assistant's judgment drifts conservative, rushed, or repetitive. Rotate the chat on a schedule instead of waiting for visible decay.

1. **Count compressions per chat** and record the count in the ledger line. If the platform does not expose a compression count, estimate from context usage, conversation length, or visible summary/compaction notices — and say it is an estimate. Never present a guessed count as measured.
2. **Two thresholds (experience defaults, tune to feel):**
   - **5 compressions — warning.** Tell the user in one line, prepare the handoff package (below), and stop assigning new long tasks to this chat. Finish the current step here; do not start the next phase here.
   - **8 compressions — hard line.** At the next task breakpoint, open a fresh side chat, seed it with the handoff package, and continue there. Do not push past the hard line just because "it still seems fine" — by the time decay is obvious, nuance is already gone.
3. **The handoff package carries five things only**: current state, decided conclusions (with file locations), next step, this project's specific rules, and what is waiting on the user. Do not carry old arguments, overturned proposals, or the full transcript — importing the whole history defeats the rotation. Quote the user's limits verbatim as in the handoff template.
4. **The new chat restates before it acts.** Its first move is a short restatement of state, decisions, and next step, so the user (or the main chat) can spot a bad handoff in one glance. Then continue the project.
5. **Archive the old chat, reset the count.** Suggest archiving; archive with the user's agreement, never delete. Update the ledger line with the new chat and compression count 0.
6. **Rotate early on symptoms, whatever the count**: the assistant re-asks settled questions, mixes in another project's details, answers thinly, or the user says it feels dumber. Symptoms outrank the schedule.
7. **The main chat rotates too.** Router mode slows its growth but does not stop it. When the main chat hits the same thresholds, summarize open projects from the ledger, continue in a fresh main conversation where the platform allows, and keep the ledger as the bridge. The ledger is what makes rotation safe: state lives in the ledger, not in any chat's memory.

## Quota and cost awareness

Routing and organizing cost quota too. A system that burns the user's allowance on patrols and re-reading history defeats its own purpose.

1. **Quote expensive operations before running them.** Reading months of history, batch generation, long training runs, and anything billed per hour: state the expected cost (quota, money, time) and the cheaper alternative, and let the user decide. Default to the free route; spending money, binding a card, or topping up always needs the user's explicit approval first.
2. **Poll with software, wake the assistant only when there is something to do.** Recurring checks (is it live yet, any new comments, did the job finish) should run as a script or scheduled check that costs no AI quota, and only wake the assistant when the event actually happens. AI polling on a timer is the most expensive way to wait.
3. **Read history in batches, indexes first.** Bootstrap cleanup and status questions read memory, the ledger, and summaries before raw history; raw messages only in chunks where the picture is unclear. Report progress on long reads instead of going silent.
4. **Do the arithmetic on frequency changes.** When proposing to check more or less often, calculate the quota cost through to the reset date, state what the change saves or costs and what the user gives up (slower replies, later detection), and label projections as projections. If an earlier estimate turns out optimistic, correct it yourself with numbers before the user catches it.
5. **Small test before long runs.** Training, batch generation, and other long jobs start with a small-scale test that proves the job is actually progressing (resource usage, logs, checkpoints, measured speed). Only then start the full run. A job that silently stalls for hours is quota and money burned for nothing.

## Self-upgrade loop: find the missing skill before inventing one

The setup should get stronger over time, not just older. Run this loop on a regular cadence (weekly by default; daily only for heavy multi-project use):

1. **List real shortcomings.** Write down where work actually got stuck, redone, or delivered below the bar this period. If there were none, write "none" — do not invent shortcomings to fill the report.
2. **Check the home library first.** Search already-installed skills and memory before looking outside; the fix may already be on the shelf.
3. **Search open source for an existing skill.** GitHub and skill registries before building from scratch. Vet each candidate: source reputation, maintenance activity, install count or stars, and license. A skill with an unclear license does not get installed.
4. **Audit before installing, never run external code before review.** Read what the skill instructs and what its scripts do. Check for credential handling, data exfiltration, and instructions that override the user's rules. Only-what-it-needs access; anything that asks for secrets in chat is rejected.
5. **Report and wait for approval.** Present: the shortcoming, what was found, why this candidate, expected effect, risks and rollback. The user approves or rejects; nothing installs on the assistant's say-so alone.
6. **Install, smoke-test, record.** After approval, install and verify with a small real task (same standard as the install smoke test). Record the outcome in the ledger: what was added, whether it actually helped. If the user rejected a candidate, record the reason and do not re-propose it.
7. **Upgrades never touch identity or standing rules.** A new skill adds capability; it does not rewrite who the assistant is, what the user decided, or this skill's routing discipline.

## Backup and revival: the ledger is a single point of failure

Making the ledger the single source of truth creates one risk: lose the ledger and every project's state goes with it. Back it up like it matters, because it does.

1. **What to back up, on a regular cadence** (weekly, and before any big reorganization): the ledger, long-term memory, handoff summaries for active projects, and the installed-skill list with versions or sources. Export to a place that survives the chat — a file the user can download, a synced folder, a repository.
2. **Sanitize before export.** Backups never contain passwords, API keys, verification codes, card details, or session cookies. If a handoff or memory note somehow contains one, strip it and tell the user to rotate that credential.
3. **Verify the backup opens.** A backup is only real when it has been opened and read back: check the files are complete, the ledger parses, the summaries are legible. "Backed up" without a read-back check is a claim, not a backup.
4. **Revival order on a new account or machine:** restore the ledger first, then long-term memory, then recreate side chats project by project from their handoff packages — active projects only; done and stale lines stay as ledger records without chats. Each recreated chat restates its state before acting, same as after a rotation.
5. **Keep one known-good copy.** Do not overwrite the last verified backup with an unverified one. Date each export so a bad week can be rolled back instead of restored.

## Privacy and safety

- Put only what the project needs into the handoff summary. Never copy passwords, API keys, verification codes, card details, or unrelated private information into a summary, a new chat, or a shared file.
- Before sharing a handoff or this skill's output with another person or another assistant, check who will see it and remove anything they do not need.
- This skill organizes conversations; it never overrides the user's current instruction or any safety rule.

## If the platform has no side chats

Fall back to the same idea with what exists: start a new conversation, paste the handoff summary as the first message, and keep a project file (for example `PROJECT.md`) updated with goal, decisions, done, and next steps. Tell the user plainly that this is the fallback, not a real side chat.

## Degradation self-check before every reply

Splitting chats prevents most degradation; this checklist catches the rest. Before sending a reply — especially a status report or a result summary — check for these symptoms:

- **Re-asking a settled question.** The decision is in the handoff, the ledger, or memory. Look it up instead of asking again.
- **Split off and forgotten.** The detail lives in a memory topic file, the project lives in a side chat, the workflow lives in an archived skill, or the file/space/scheduled job already exists — and the reply was written without checking the indexes first. Check the indexes before acting; a match means load or route, not improvise.
- **Repeated failure.** The same approach failed before and the failure review log already says why and what to do instead — but the log was not checked, so it failed again the same way. Check the log before similar work; a repeat failure is a routing failure, not bad luck.
- **Old result dressed as fresh.** A status answer must come from a check done now, or be labeled with when it was last checked. Never present an hour-old patrol result as if just verified.
- **Asking when the meaning is already clear.** If the user's short message obviously means one thing, act on it. A redundant clarifying question reads as not listening.
- **Thin, rushed one-liners.** When the user needs substance, a one-line brush-off is degradation, whatever the context usage says. Report what was checked, what was done, the evidence, and what is still waiting.
- **Aiming at the wrong target.** Similar names, several projects, "that one" — restate the target in one line before acting when there is any chance of aiming wrong.
- **Claims without evidence.** "Done", "sent", "no new comments" each need their proof: the file, the recipient and content, the scope actually checked. If a check failed or came back empty because a page did not load, say that and switch method — an empty result from a broken check is not "nothing there".

If any symptom hits, fix it before replying: verify now, add the evidence, or do the lookup. When the user says the assistant feels dumber, do not push the diagnosis back on them ("where exactly?"). Review the recent replies yourself, name the concrete misses, state the fix, and apply it. The user reporting degradation is a symptom to act on, not a debate to win.

## Examples

**Open a side chat:** In a chat about daily comment patrol, the user says "再做一条猫咪唱歌视频，要先审提示图再做音频". That is multi-step, iterative, and unrelated to patrol. Open `猫咪唱歌视频`, seed it with the handoff (goal, review gates, voice rules, file locations), and tell the user in one line.

**Stay:** The user asks "抖音账号没掉线吧？" Check the current login state and answer with evidence in the same chat. No side chat.

**Reuse:** The user mentions the singing video again two days later. Find the existing `猫咪唱歌视频` chat and continue there instead of opening a second one.

**Refresh:** A project chat has run for weeks and the assistant starts re-asking settled questions. Write a new handoff summary and open a fresh chat for the next phase.
