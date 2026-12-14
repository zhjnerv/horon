---
name: horon-memory-audit-discoverability
description: 当 Horon 概念难以检索、名称或 when_to_read 不准确、别名/Tag/推荐关系缺失时使用。
---

# Horon 可发现性审计

Horon 的召回入口包括概念名称、别名、`when_to_read`（书腰）、Tag、关键词检索和 `[ YOU MAY ALSO NEED ]` 推荐。Horon 不使用 Nocturne 的 parent URI、disclosure、priority 或全局 trigger 机制，不能把这些字段原样搬来。

## 1. 从实际找不到的场景开始

先记录读者当时会输入什么词、处于什么操作/问题场景，以及第一次实际找到概念的路径：

```bash
cd "$HORON_DIR"
set -a; . ./.env; set +a
.venv/bin/python frontend/cli.py search_keyword "用户会想到的关键词"
.venv/bin/python frontend/cli.py read_concept "概念名"
.venv/bin/python frontend/cli.py list_concepts --tag "相关Tag"
```

## 2. 按证据修复召回入口

- **名称**：应能让不了解图谱的人看出概念主体和用途。先读正文，再按需运行 `suggest_name`；人工决定是否执行 `set <概念> name <新名称>`。Horon 改名会保留旧名作为 alias，回读确认。
- **别名**：只为真实使用的同义称呼或路径词添加 `add <概念> name <别名>`。别名是同一概念的额外名称，不创建第二份正文。用 `search_keyword` 验证实际命中。
- **when_to_read**：用 `set <概念> when_to_read "在什么场景下打开它"` 描述未来场景，不写成正文摘要。以具体输入、任务或行动为触发，避免“当我意识到……”这类依赖自我觉察的条件。
- **Tag**：多个概念需要共同筛选或维护时再用 Tag；检查 Tag 源概念及成员范围，不为了树形整齐强行分类。
- **推荐关系**：当读 A 时确实应立即看到 B，使用 `place B --in A --at 1` 调整推荐。用 `cut B --from A` 只移除确认无关的推荐边，改前先读取两端概念。

## 3. 测试路径

修改后用用户原本会想到的关键词运行 `search_keyword`，用场景描述运行 `search_semantic`（需要可用的 embedding 服务），并回读概念核对名称、书腰、Tag、别名和推荐。若向量服务不可用，明确记录语义检索未测，不以关键词命中代替。

不要把子节点数量、树形整齐程度或“别名归零”当目标。Horon 的推荐关系是注意力链接，不等于 Nocturne 父子路径。
