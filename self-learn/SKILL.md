---
name: self-learn
description: Use when the user wants to autonomously learn from the internet — GitHub, tech blogs, forums, papers. Supports timed sessions (10m/30m/1h/2h), auto-loop mode, and topic-based learning. Triggers on "learn about X", "self-learn", "自主学习", "学习一下".
---

# Self-Learn

Autonomous web learning skill. Fetches content from multiple sources, extracts actionable knowledge, and saves to memory + knowledge base.

**MANDATORY RULES:**
1. **时间达标（强制）**：学习时间必须达到用户指定的目标，没有任何例外。每轮结束必须检查时间，未达标自动继续。遇到网络问题、浏览器卡死、搜索无结果等情况，必须使用降级策略继续学习。
2. **防卡死（强制）**：浏览器卡在 404、同一 URL 重复出现、网络请求失败，必须立即切换策略，不能重试已失败的资源。
3. **学习后总结**：学习完成后必须输出总结报告
4. **生成技能（可选）**：学习完成后询问用户是否生成技能文件

## Quick Reference

| Command | Action |
|---------|--------|
| `/self-learn` | Auto-pick topic, standard 30m session |
| `/self-learn [主题]` | Learn specific topic, 30m |
| `/self-learn --time 10m` | Quick 10-minute session |
| `/self-learn --time 1h` | Deep 1-hour session |
| `/self-learn --loop 30m` | Auto-loop every 30m |
| `/self-learn stop` | Stop auto-loop |
| `/self-learn status` | Show learning progress |

## Learning Flow

```
0. Record Start Time
   └── START_TIME = current timestamp
   └── TARGET_TIME = user-specified duration (default 30m)

1. Select Topic
   ├── Manual: use user-specified topic
   └── Auto: pick from knowledge/progress.md "pending" topics

2. Search (parallel)
   ├── WebSearch: "[topic] latest 2026"
   ├── WebSearch: "github [topic] trending"
   └── WebSearch: "[topic] best practices"

3. Filter Top 3 Results
   └── WebFetch each → extract: core ideas, code, key concepts

4. Extract & Store
   ├── Summary (≤100 chars) → memory file
   └── Details (bullets + links + code) → knowledge/topics/[topic].md

5. Update Progress
   └── Record: what learned, source, timestamp, next steps

6. Time Compliance Check (MANDATORY)
   ├── ELAPSED = current timestamp - START_TIME
   ├── IF ELAPSED < TARGET_TIME:
   │   ├── Log: "已学习 X 分钟，目标 Y 分钟，继续..."
   │   ├── Pick next topic from progress.md
   │   └── Go to step 2
   └── IF ELAPSED >= TARGET_TIME:
       ├── Log: "学习时间达标：X 分钟 >= Y 分钟"
       └── Go to step 7

7. Post-Learning (学习完成必须执行)
   ├── 7a. 生成学习总结报告（必须）
   └── 7b. 生成新技能文件（可选，学习完成后询问）
```

## Time Compliance Rules

**核心规则：学习时间必须达标，不能提前结束。没有任何例外。**

### 强制要求（不可跳过）

1. **开始时**：记录 `START_TIME`，解析用户指定的 `TARGET_TIME`
2. **每轮结束时**：必须检查 `ELAPSED = now - START_TIME`
3. **未达标**：自动选择下一个主题，继续学习，直到时间达标
4. **达标后**：输出时间统计，结束会话
5. **禁止提前结束**：即使没有新内容可学，也必须继续尝试其他来源

### 时间解析
- `--time 10m` → 10 分钟
- `--time 1h` → 60 分钟
- `--time 2h` → 120 分钟
- 未指定 → 默认 30 分钟

### 防卡死机制（必须执行）

**问题**：浏览器可能卡在 404 页面、网络请求可能失败、搜索可能无结果。

**解决方案**：

1. **URL 有效性检查**：
   - 每次导航后检查 HTTP 状态码
   - 如果返回 404/500/timeout，立即跳过该 URL
   - 不要重试已失败的 URL

2. **浏览器卡死检测**：
   - 如果同一 URL 连续出现 2 次，立即切换到新 URL
   - 如果浏览器无响应，执行 `browse restart` 重启浏览器

3. **多源降级策略**（按优先级）：
   ```
   WebSearch → WebFetch → curl → browse → 已有知识库整理
   ```
   - 任一方法失败，立即尝试下一种
   - 所有网络方法都失败时，整理已有知识库内容也算学习

4. **主题切换规则**：
   - 当前主题搜索无结果 → 切换到 progress.md 中的下一个 pending 主题
   - 所有主题都搜不到 → 搜索相关但不同的主题
   - 网络完全不可用 → 整理已有学习笔记，补充待深入内容

5. **时间检查频率**：
   - 每完成一次搜索/抓取操作后检查时间
   - 每切换一次主题后检查时间
   - 每次遇到错误后检查时间

### 强制输出格式（每轮结束时）

```
⏱️ 时间检查：已学习 {elapsed}min / 目标 {target}min ({percent}%)
📊 本轮收获：{items} 条知识
➡️ 继续学习下一个主题：{next_topic}
```

### 最终输出格式（达标时）

```
✅ 学习完成！
⏱️ 总学习时间：{elapsed}min（目标 {target}min）
📚 学习主题：{topics}
📝 知识条目：{total_items} 条
🔧 技能生成：{skipped/generated}
```

### 违规处理

如果因为任何原因提前结束学习：
1. 记录实际学习时间
2. 说明提前结束的原因
3. 在下次学习时优先补足时间差

## Time-to-Content Mapping

| Duration | Search Rounds | Topics | Knowledge Items |
|----------|---------------|--------|-----------------|
| 10m | 1 | 1 | 2-3 |
| 30m | 2 | 1-2 | 5-8 |
| 1h | 3-4 | 2-3 | 10-15 |
| 2h | 6-8 | 4-5 | 20-30 |

**注意：这些是预估值。实际以时间达标为准，不以内容数量为准。如果一轮搜索很快完成，必须继续下一个主题直到时间达标。**

## Extraction Rules

**Record ONLY actionable knowledge:**
- Code patterns you can copy-paste
- Decision criteria (when to use X vs Y)
- Concrete commands, configs, APIs
- Real-world gotchas and workarounds

**Do NOT record:**
- Generic concept explanations
- Marketing/promotional content
- Things already well-known
- Speculation without evidence

**Always preserve:** original URL for traceability.

## Storage Structure

### Memory (summary, cross-session)

Path: `~/.claude/projects/C--Users-bai/memory/self-learn-[topic].md`

```markdown
---
name: self-learn-[topic]
description: [topic] direction learning summary and key findings
type: reference
---

## Recent Learning
- [YYYY-MM-DD] Learned X, source: url
- [YYYY-MM-DD] Discovered Y best practice, source: url

## Key Knowledge
- Point 1: brief description
- Point 2: brief description

## To Explore
- Need to learn Z
```

### Knowledge Base (details)

Path: `~/.claude/skills/self-learn/knowledge/topics/[topic].md`

Full notes with code examples, detailed explanations, all source links.

### Progress Tracking

Path: `~/.claude/skills/self-learn/knowledge/progress.md`

```markdown
# Learning Progress

| Topic | Last Learned | Status | Items |
|-------|-------------|--------|-------|
| AI/LLM | 2026-05-05 | in-progress | 12 |
| Rust | 2026-05-04 | explore-more | 5 |
| React | - | pending | 0 |
```

## Auto-Loop Mode

When user requests loop mode:

1. Use CronCreate with the specified interval
2. Each firing runs one learning round
3. Tasks auto-expire after 7 days (CronCreate limit)
4. User can stop anytime with `/self-learn stop`

**Implementation:**
```
CronCreate:
  cron: "*/30 * * * *"  # every 30 min (adjust to user interval)
  prompt: "Use /self-learn to run a learning session. Pick topic from progress.md pending list."
  recurring: true
```

## Topic Selection (Auto Mode)

When no topic specified:

1. Read `knowledge/progress.md`
2. Priority order:
   - "in-progress" topics (continue learning)
   - "pending" topics (start new)
   - "explore-more" topics (deepen existing)
3. If progress.md is empty or all topics completed, ask user for direction

## Sources

Default search queries per source:

| Source | Query Pattern |
|--------|---------------|
| GitHub | "github [topic] trending stars:>100" |
| Tech Blogs | "[topic] tutorial guide 2026" |
| HN/Reddit | "site:news.ycombinator.com [topic]" |
| Papers | "arxiv [topic] latest" |

User can specify custom sources in the command: `/self-learn [topic] from:github,arxiv`

## Error Handling

- WebFetch fails → skip that source, continue with others
- No results found → broaden search query, try English
- Rate limited → wait and retry once, then move on
- Topic too broad → split into subtopics, learn one at a time

## Post-Learning: 总结与技能生成

**学习完成后必须执行以下两步，不能跳过。**

### 7a. 学习总结报告

输出格式：
```
📋 学习总结报告
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⏱️ 总学习时间：{elapsed}min（目标 {target}min）
📚 学习主题：{topic1}, {topic2}, ...
📝 知识条目：{total_items} 条

🔍 关键发现：
1. {finding_1}
2. {finding_2}
3. {finding_3}

💡 可操作的知识：
- {actionable_item_1}
- {actionable_item_2}

🔗 重要来源：
- {url_1}
- {url_2}

📖 待深入学习：
- {next_topic_1}
- {next_topic_2}
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

### 7b. 生成新技能（可选）

**触发条件：** 学习完成后（任何时长），询问用户是否生成技能文件。

**交互流程：**
```
学习完成
└── AskUserQuestion: "学习完成，是否将所学内容生成为技能文件？"
    ├── 是 → 执行技能生成流程
    └── 否 → 跳过，结束
```

**技能生成流程：**

1. **分析学习内容**，提取可复用的模式：
   - 命令/工具用法 → 速查表
   - 最佳实践 → 检查清单
   - 项目架构 → 设计模式
   - 常见问题 → 解决方案

2. **检查是否已存在技能文件**：`~/.claude/skills/learned-[topic]/SKILL.md`
   - **已存在** → 执行合并流程（见下方"技能合并规则"）
   - **不存在** → 创建新技能文件

```markdown
---
name: learned-[topic]
description: [从学习内容中提取的触发条件描述]
---

# [Topic] 速查手册

## 来源
- 学习日期：YYYY-MM-DD
- 学习时长：Xmin
- 知识条目：N 条

## 速查表
| 命令/模式 | 用途 | 示例 |
|-----------|------|------|
| ... | ... | ... |

## 最佳实践
1. ...
2. ...

## 常见问题
| 问题 | 解决方案 |
|------|----------|
| ... | ... |

## 重要资源
- [链接1](url) — 描述
- [链接2](url) — 描述
```

3. **技能命名规则**：
   - 格式：`learned-{主题小写连字符}`
   - 示例：`learned-c-language`、`learned-github-trending`、`learned-esp32`

4. **技能质量要求**：
   - description 必须是触发条件，不总结流程
   - 速查表必须可直接复制使用
   - 保留原始来源链接
   - 不超过 500 行

5. **自动注册**：技能文件生成后自动生效，无需额外操作

### 技能合并规则（同主题多次学习）

**核心原则：同一主题的技能文件只保留一个，多次学习的内容合并到已有文件中。**

**合并流程：**

1. **检测已有技能**：检查 `~/.claude/skills/learned-[topic]/SKILL.md` 是否存在
2. **读取已有内容**：加载现有技能文件的全部内容
3. **识别可合并区域**：
   - `## 来源` → 追加新的学习记录（日期、时长、条目数）
   - `## 速查表` → 追加新行，去重（相同命令/模式不重复）
   - `## 最佳实践` → 追加新条目，去重
   - `## 常见问题` → 追加新问题，去重
   - `## 重要资源` → 追加新链接，去重
4. **执行合并**：
   - 新内容追加到对应区域的末尾
   - 相同内容（命令、链接、问题）不重复添加
   - 更新 `description` 字段，合并两次学习的触发条件
5. **更新元数据**：
   - `## 来源` 区域记录所有学习历史
   - 总知识条目数累加

**合并示例：**

```
早上学习 C 语言（30min，5 条知识）→ 生成 learned-c-language/SKILL.md
晚上学习 C 语言（1h，8 条知识）→ 合并到已有 learned-c-language/SKILL.md
```

合并后的来源区域：
```markdown
## 来源
- [2026-05-05 08:00] 学习时长：30min，知识条目：5 条
- [2026-05-05 22:00] 学习时长：60min，知识条目：8 条
```

**去重规则：**
- 命令/模式：按功能去重，同一命令不同写法保留最完整的
- 链接：按 URL 去重，同一资源不同描述保留最新的
- 最佳实践：按内容去重，相同观点保留表述最好的
- 常见问题：按问题去重，同一问题不同解决方案都保留

### 技能生成示例

学习 "C 语言" 后自动生成：
```
~/.claude/skills/learned-c-language/SKILL.md
```

内容包含：
- sokol 单头文件库用法
- esp-idf 常用命令
- C 编译警告标志速查
- chibicc 编译器学习路径
- 嵌入式 RTOS 对比表
