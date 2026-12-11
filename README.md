# memory-curator · 记忆整理 skill

给 AI 助手用的长期记忆整理规矩：把杂乱的记忆统一成「时间戳 + 一句话事实」，按「下次在什么场景下会用到」分类存放，失效的先标记留观、再进垃圾桶，最后在定期整理中经主人确认才删除。

A skill that teaches an AI assistant to organize its long-term memory: one timestamped fact per entry, filed by future use, stale entries marked and observed for 7 days, then held in a trash file for 7 more days, and deleted only during the periodic tidy after the owner confirms.

## 它解决什么

AI 助手的记忆只进不出，用久了必然出问题：旧说法当现行、问过的事重复问、办完的事还当待办。这个 skill 给它立一套整理规矩，让记忆越用越清楚，而不是越攒越乱。

## 五条核心规矩

1. **一条记忆，只准一个格式**：时间 + 一句话事实。没有时间就分不清新旧，一句装两件事必然漏一半。
2. **先记流水账，定期再归类**：新记忆先随手记下，不当场分类；攒一批再集中整理。
3. **分类只看一个标准**：下次在什么场景下会用到它。默认七大类（用户 / 规矩 / 方法 / 信息 / 事项 / 决策 / 收藏）+ 可自定义的领域类。
4. **失效 ≠ 马上删除**：被新事实推翻的，原地标「已过时」和标记日期，注明现行说法，留观 7 天（建议一星期，可改）；期间 AI 不再按它办事，被推翻就恢复。
5. **垃圾桶 7 天，确认后才删**：留观期满移入 `垃圾桶.md`，在里面留满 7 天，主人随时可捞回。每 7 天一次的定期整理，把满 7 天的条目列清单，逐条写明标记日期、已失效多少天、删除原因，主人确认后才删。没有任何条目可以跳过垃圾桶直接删；记错、重复的记忆和「用户」类被新值取代的旧值只是跳过留观，同样要进垃圾桶。

整理每 7 天才跑一次，进出垃圾桶都在整理时发生，所以从标记到提请删除实际是 14～21 天（直接进垃圾桶的 7～14 天）。细则和时长表见 `references/失效判断逻辑.md`。

## 文件结构

```
memory-curator/
├── SKILL.md                  # 正文：架构、格式、判断机制、整理流程
├── SKILL.ja.md               # 日文版
└── references/
    ├── 失效判断逻辑.md        # 附件：失效信号、A/B/C 三档处置、垃圾桶规则、实际时长
    └── 失效判断逻辑.ja.md     # 日文版
```

⚠️ SKILL 和附件是一套（中文用 `SKILL.md` + `失效判断逻辑.md`，日文用两个 `.ja.md`），`references/失效判断逻辑.md` 不要漏，它要放在 SKILL.md 同目录的 `references/` 文件夹里。

## 怎么用

**方法一（支持 skill 的环境）**：把整个 `memory-curator` 文件夹放进你的 AI 的 skills 目录（如 `~/.claude/skills/` 或你的 Agent 的技能目录），然后对它说「整理记忆」即可触发。

**方法二（任意 AI）**：把 `SKILL.md` 和 `references/失效判断逻辑.md` 一起发给你的 AI，并对它说：

> 请阅读这个 memory-curator skill，按它的步骤，先判断我现在的记忆是什么状态，然后帮我把记忆整理成它规定的结构。失效的先标记留观，删除任何记忆之前，先列清单（失效多久、删除原因）等我确认。

## License

MIT
