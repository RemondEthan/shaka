# 个人 AI 秘书服务 - 设计文档

> 状态: 草稿(进行中)
> 最后更新: 2026-08-21
> 适用会话: 头脑风暴第 1 轮,部分设计待定

---

## 0. TL;DR (5 秒速览)

- **项目**: shaka — 基于 AgentScope Java 的个人 AI 秘书服务
- **技术栈**: JavaFX + AgentScope Java + 云端 LLM(Claude/OpenAI) + SQLite + jpackage
- **核心方案**: LLM 要素抽取 + SQL 匹配(不引入 embedding 模型,零原生依赖)
- **当前状态**: 核心架构已确定,8 项细节待定(§5)
- **下次会话**: 让对方先读 `docs/design.md`,从 §5.1 启动与交互细节开始讨论

---

## 1. 项目目标

构建一个基于 AgentScope Java 的个人智能助理服务,作为日常工作小秘书:

- 通过对话方式管理日常工作安排
- 读写本地 Markdown 笔记(Obsidian 兼容格式)
- 主动提醒、定时任务
- 长期记忆(跨会话、跨笔记)
- 跨平台桌面端: macOS、Debian、Windows

---

## 2. 已确定的关键决策

| 维度 | 选型 | 确认时间 |
|------|------|----------|
| Agent 框架 | **AgentScope Java** (ReAct 范式) | 第 1 轮 |
| 前端壳 | **JavaFX** (纯 Java 桌面 App) | 第 1 轮 |
| Markdown 格式 | **Obsidian 兼容** (YAML frontmatter / `[[wikilinks]]` / `#tags`) | 第 1 轮 |
| 笔记历史 | **从零开始**,不兼容历史数据 | 第 1 轮 |
| LLM 后端 | **云端 API** (Claude / OpenAI) | 第 1 轮 |
| 打包分发 | **jpackage + 捆绑 JRE** | 第 1 轮 |
| 长期记忆 | **LLM 要素抽取 + SQL 匹配** (不引入 embedding 模型) | 第 1 轮 |

### 2.1 排除项

- **不做 MCP 外部集成** (本地优先,后续按需扩展)
- **不做其他笔记软件兼容** (只走 Obsidian 兼容格式)
- **不做多用户** (单用户本地服务)
- **不做云同步** (本地 vault,后续可选)
- **不做 Embedding/向量检索** (用 LLM 抽取要素替代)

---

## 3. 架构概览

### 3.1 三层架构

```
┌─────────────────────────────────────────────────────────┐
│  JavaFX UI Layer                                       │
│  - ChatView / MessageList / InputBox                   │
│  - TaskPanel / NotesBrowser                            │
│  - SystemTray + 跨平台通知                              │
└─────────────────────────────────────────────────────────┘
                          ↑ HTTP / SSE
┌─────────────────────────────────────────────────────────┐
│  Local HTTP Server (JDK HttpServer)                     │
│  - POST /chat        (流式对话)                        │
│  - GET  /tasks       (任务列表)                        │
│  - GET  /reminders   (提醒列表)                        │
│  - GET  /notes       (笔记浏览)                        │
└─────────────────────────────────────────────────────────┘
                          ↑
┌─────────────────────────────────────────────────────────┐
│  AgentScope Java Layer                                 │
│  ┌────────────────────────────────────────┐            │
│  │  ReActAgent (Secretary)                │            │
│  │  - System Prompt: 工作秘书人设         │            │
│  │  - Memory: InMemoryMemory (会话内)    │            │
│  │  - Toolkit:                            │            │
│  │    • NoteTool      (CRUD)              │            │
│  │    • SearchTool    (LLM 要素匹配)      │            │
│  │    • TodoTool      (任务管理)          │            │
│  │    • ReminderTool  (调度/通知)         │            │
│  │    • IndexTool     (重建索引)          │            │
│  │    • VaultTool     (目录结构)          │            │
│  └────────────────────────────────────────┘            │
└─────────────────────────────────────────────────────────┘
                          ↓
┌─────────────────────────────────────────────────────────┐
│  Storage Layer                                         │
│  - SQLite (note_index, note_keyword, tasks, FTS5)     │
│  - Markdown Files (Obsidian vault)                    │
│  - Config (API keys, user preferences)                 │
└─────────────────────────────────────────────────────────┘
```

### 3.2 关键技术栈

| 组件 | 选型 | 备注 |
|------|------|------|
| JDK | 21+ | AgentScope Java 要求 |
| Agent 框架 | agent-scope-java | ReAct + Toolkit |
| UI | JavaFX 21+ | 跨平台原生 |
| HTTP | JDK `com.sun.net.httpserver.HttpServer` | 轻量,无需 Spring Boot |
| 数据库 | SQLite + JDBC (`org.xerial:sqlite-jdbc`) | 内置 FTS5 全文检索 |
| LLM SDK | agentscope-java 官方 DashScope / OpenAI 兼容 SDK | 视最终模型调整 |
| 调度 | 待定 (Quartz / `ScheduledExecutorService`) | 见 §6 |
| 通知 | 待定 (OS-native / JavaFX / AWT Tray) | 见 §6 |
| 打包 | `jpackage` (JDK 标准) | 跨平台 .dmg / .deb / .msi |
| 构建 | Maven 或 Gradle (待定) | 见 §6 |

---

## 4. 核心子系统设计

### 4.1 长期记忆方案 (重点)

**核心思路**: 用 LLM 抽取结构化要素,SQL 匹配。**不引入 embedding 模型**。

#### 4.1.1 为什么这个方案

1. **个人笔记结构相对规整** —— 已分类(工作/研发/日记),LLM 抽取更稳定
2. **< 5000 笔记规模** —— SQL 联表查询毫秒级,无需向量索引
3. **查询意图明确** —— LLM 理解"上周 X 项目进展"这类查询很准
4. **可解释** —— 检索结果能告诉你"匹配了哪些字段",用户可验证
5. **零原生依赖** —— 纯 Java + SQLite,打包/分发最简单
6. **LLM 已在栈里** —— 没引入新依赖

#### 4.1.2 抽取 Schema

```sql
-- 笔记索引主表
CREATE TABLE note_index (
  note_id TEXT PRIMARY KEY,        -- 笔记相对 vault 路径
  category TEXT,                   -- 'work' / 'rnd' / 'journal' / 'meeting' / ...
  summary TEXT,                    -- 1-2 句摘要
  topics TEXT,                     -- JSON: ["Flutter", "性能优化"]
  people TEXT,                     -- JSON: ["张三", "李四"]
  projects TEXT,                   -- JSON: ["Shaka", "AgentScope"]
  actions TEXT,                    -- JSON: [{"text": "...", "due": "..."}]
  time_refs TEXT,                  -- JSON: ["2026-08-15", "下周"]
  references TEXT,                 -- JSON: ["[[某笔记]]", "外部链接"]
  sentiment TEXT,                  -- 'positive' / 'neutral' / 'negative' (日记用)
  created_at INTEGER,
  updated_at INTEGER
);

-- 关键词倒排(快速检索)
CREATE TABLE note_keyword (
  note_id TEXT,
  keyword TEXT,
  weight REAL DEFAULT 1.0,
  FOREIGN KEY (note_id) REFERENCES note_index(note_id)
);
CREATE INDEX idx_keyword ON note_keyword(keyword);

-- 全文检索补充(应付长文)
CREATE VIRTUAL TABLE note_fts USING fts5(
  note_id, content, tokenize='unicode61'
);
```

#### 4.1.3 分类化抽取 Prompt

每类笔记用不同抽取模板,精度更高:

**工作笔记**:
```
You are indexing a work note. Extract:
- category: 'meeting' / 'task' / 'decision'
- summary: 1 sentence summary
- projects: list of project names
- people: list of people mentioned
- actions: list of action items with owners and deadlines
- topics: 3-5 key topics
Output as JSON.
```

**研发笔记**:
```
You are indexing an R&D note. Extract:
- category: 'tech' / 'experiment' / 'bug' / 'design'
- summary: 1 sentence summary
- tech_stack: list of technologies mentioned
- problem: what problem was being solved
- solution: what was decided/tried
- references: links, docs, code snippets
Output as JSON.
```

**个人日记**:
```
You are indexing a personal journal. Extract:
- mood: 'positive' / 'neutral' / 'negative'
- events: list of what happened
- takeaways: list of reflections
- people: list of people mentioned
Output as JSON.
```

#### 4.1.4 检索流程

```java
@Tool(name = "search_notes", description = "在历史笔记中按要素检索")
public List<NoteMatch> searchNotes(
    @ToolParam(name = "query") String query,
    @ToolParam(name = "topK") int topK) {

    // 1. LLM 提取查询意图
    QueryIntent intent = llm.extractQueryIntent(query);
    // 例: {category: "work", projects: ["Shaka"],
    //      time_range: "last_week", topics: ["进展"]}

    // 2. 构建 SQL (要素匹配 + BM25 + 时间衰减)
    String sql = buildSql(intent);

    // 3. 候选召回
    List<NoteMatch> candidates = jdbc.query(sql);

    // 4. LLM 重排序 (top 20 → top 5)
    if (candidates.size() > topK) {
        return llm.rerank(query, candidates, topK);
    }
    return candidates;
}
```

**混合信号排序 SQL**:
```sql
SELECT
  n.note_id,
  n.summary,
  -- 要素匹配分
  (COUNT(DISTINCT CASE WHEN k.keyword IN (?) THEN 1 END) * 2.0) +
  -- 全文匹配分
  (bm25(note_fts) * 1.0) +
  -- 时间衰减
  (1.0 / (1.0 + (julianday('now') - n.created_at) / 30.0)) AS score
FROM note_index n
JOIN note_keyword k ON n.note_id = k.note_id
LEFT JOIN note_fts ON n.note_id = note_fts.note_id
WHERE ...
GROUP BY n.note_id
ORDER BY score DESC
LIMIT 10;
```

#### 4.1.5 索引流程

```java
@Tool(name = "create_note", description = "创建笔记并自动索引")
public String createNote(@ToolParam(name = "path") String path,
                         @ToolParam(name = "content") String content) {
    // 1. 写 markdown 文件
    vault.write(path, content);

    // 2. 异步触发索引(不等 LLM 响应)
    indexQueue.submit(() -> {
        String category = inferCategory(path);
        NoteIndex index = llm.extractNoteIndex(content, category);
        indexStore.save(index);
    });

    return "Note created, indexing in background.";
}
```

**冷启动**:
- 首次启动: 遍历所有 markdown,逐个调用 LLM 抽取
- 进度: 状态栏显示 "索引中 234/1024"
- 增量: 新笔记自动入队
- 失败重试: 用同一模型,避免漂移;`temperature=0`

#### 4.1.6 关键风险与对策

| 风险 | 对策 |
|------|------|
| LLM 抽取不一致 | `temperature=0` + 严格 JSON schema + 校验 |
| 索引成本(¥50-100/千笔记) | 增量索引 + 摘要用小模型(Claude Haiku / GPT-4o-mini) |
| 语义召回弱于向量 | BM25 + 要素匹配混合排序 |
| LLM 检索延迟 | 缓存高频查询意图 + 简单查询直接走 BM25 |

---

## 5. 还没决定的内容(回家后继续)

### 5.1 启动与交互细节 (待定)

- [ ] 启动方式: 开机自启 / 手动启动 / 两者都要
- [ ] 主窗口形态: 固定位置 / 可拖拽 / 记忆上次位置
- [ ] 全局快捷键: 是否需要全局唤醒快捷键(Cmd+Shift+A 类似)
- [ ] 多会话支持: 单会话 / 多会话历史列表

### 5.2 通知机制 (待定)

- [ ] 跨平台通知方案:
  - 选项 A: JavaFX 通知 API (仅 App 内)
  - 选项 B: AWT SystemTray (气球通知,有限)
  - 选项 C: OS-native CLI 子进程
    - macOS: `osascript -e 'display notification "..." with title "..."'`
    - Linux: `notify-send`
    - Windows: BurntToast PowerShell / `msg` 命令
  - 选项 D: 第三方 Java 库 (`jnotifier` 等)

### 5.3 提醒调度 (待定)

- [ ] 调度框架:
  - 选项 A: `ScheduledExecutorService` (JDK 内置,简单)
  - 选项 B: Quartz Scheduler (功能强,持久化)
  - 选项 C: `@Scheduled` (Spring 风格,但需要引入 Spring 上下文)
- [ ] 持久化: 提醒存 SQLite,服务重启后恢复
- [ ] 触发精度: 秒级 / 分钟级 (通常分钟级足够)

### 5.4 数据模型补充 (待定)

- [ ] Todo 表设计: 字段(id/title/due/priority/status/category/links)
- [ ] Reminder 表设计: 字段(id/task_id/trigger_time/repeat/notified)
- [ ] Conversation 表设计: 字段(id/session_id/role/content/timestamp)

### 5.5 配置与用户偏好 (待定)

- [ ] 配置文件位置: `~/.config/shaka/config.toml` (XDG 规范)
- [ ] 首次启动引导: API key 输入 + 初始化 vault
- [ ] 用户偏好: 默认分类、LLM 模型、检索参数

### 5.6 错误处理与降级 (待定)

- [ ] LLM 调用失败: 重试 + 降级到本地缓存答案
- [ ] 索引失败: 标记失败笔记,后台重试
- [ ] 通知失败: 静默失败 + 日志记录
- [ ] Vault 损坏: 备份机制 + 错误恢复

### 5.7 测试策略 (待定)

- [ ] 单元测试: Tool 逻辑、SQL 查询、Prompt 解析
- [ ] 集成测试: Agent + Tool 协作
- [ ] 端到端测试: 模拟用户场景
- [ ] 平台测试: macOS / Debian / Windows 各跑一遍

### 5.8 安全与隐私 (待定)

- [ ] API key 存储: 系统 Keychain / 加密文件
- [ ] 本地文件权限: vault 目录权限
- [ ] 日志脱敏: 不输出用户笔记内容到日志

---

## 6. 备选方案存档 (供后续参考)

### 6.1 架构方案(已讨论)

| 方案 | 描述 | 结论 |
|------|------|------|
| A. 单 Agent + 关键词检索 | 简单,无 embedding,依赖 ripgrep | 已被 B 替代 |
| **B. 单 Agent + LLM 要素抽取** | **推荐: 语义 + 可解释 + 零原生依赖** | **采用** |
| C. 多 Agent + Router | Router + NoteAgent / TodoAgent / SummaryAgent | 过度工程,放弃 |

### 6.2 Embedding 方案(已否决,如果未来需要回看)

**否决理由**: 个人助理场景下结构化要素比模糊语义向量更实用;LLM 已在栈里,无需额外模型。

但存档备查,以便未来按需扩展:

```xml
<!-- 未来若需要补充语义检索 -->
<dependency>
  <groupId>com.microsoft.onnxruntime</groupId>
  <artifactId>onnxruntime</artifactId>
  <version>1.19.2</version>
</dependency>
```

- 模型: `bge-small-zh-v1.5` INT8 (24MB, 512 维,中文最优)
- 推理: ONNX Runtime (跨平台原生)
- 存储: sqlite-vec (现代化 KNN 索引)
- 升级路径: 作为 v2 候选重排序用,不是主检索

---

## 7. 恢复指南(回家后开始)

新对话开始时,提示词建议:

```
继续 shaka 个人 AI 秘书服务的设计。
设计文档: docs/design.md
当前状态: 已确定核心架构(JavaFX + AgentScope Java + LLM 要素抽取)
待完成: 通知机制、调度、数据模型、配置、测试、安全
请先阅读文档,然后从 §5 的待定项开始讨论。
```

---

## 8. 关键技术要点速查

### 8.1 AgentScope Java 核心抽象

- `Agent` 接口: `getName()`, `reply()`, `interrupt()`
- `ReActAgent`: 默认实现,Reasoning + Acting 循环
- `Toolkit`: 通过 `@Tool` + `@ToolParam` 注解定义工具
- `Msg`: 不可变消息,字段 `id/name/role/content/timestamp`
- `InMemoryMemory`: 当前会话历史
- 项目官方:https://github.com/agentscope-ai/agentscope-java

### 8.2 JavaFX 21+ 关键类

- `Application`: 入口
- `Stage` / `Scene` / `Node` / `Pane`: UI 层级
- `WebView`: 嵌入浏览器(Markdown 渲染备用)
- `SystemTray`(AWT): 跨平台托盘图标

### 8.3 jpackage 跨平台命令速查

```bash
# macOS .dmg
jpackage --type dmg --name Shaka --input target/installer \
  --main-jar shaka.jar --main-class com.shaka.Main

# Linux .deb
jpackage --type deb --name shaka --input target/installer \
  --main-jar shaka.jar --main-class com.shaka.Main

# Windows .msi
jpackage --type msi --name Shaka --input target/installer \
  --main-jar shaka.jar --main-class com.shaka.Main
```

### 8.4 LLM 抽取的最佳实践

- `temperature=0`: 抽取稳定
- JSON schema 强制: 校验失败重试
- 失败重试: 同一模型,避免漂移
- 批次: 一次性抽取多笔记(吞吐提升 3-5x)
- 缓存: 笔记 hash 作为 key,内容不变不重抽

---

## 9. 决策历史

| 时间 | 决策 | 备选 |
|------|------|------|
| 2026-08-21 | 前端用 JavaFX | Tauri / Electron / 纯 CLI |
| 2026-08-21 | 笔记格式 Obsidian 兼容 | Logseq / 纯文件夹 / 其他 |
| 2026-08-21 | 范围: 笔记 + 提醒 + 长期记忆 | + MCP 集成 (排除) |
| 2026-08-21 | LLM: 云端 API | Ollama 本地 (排除) |
| 2026-08-21 | 打包: jpackage + 捆绑 JRE | GraalVM Native / 脚本启动 |
| 2026-08-21 | 长期记忆: LLM 要素抽取 | Embedding + 向量检索 |
| 2026-08-21 | 架构: 单 Agent + Toolkit | Router + 多 Agent |
