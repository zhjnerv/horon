---
name: horon-memory-audit
description: 审视和整理 Horon/AISoulKeeper 记忆时使用。协调事实校准、图谱可发现性和内容结构检查。
---

# Horon 记忆审计

记忆审计要同时看两件事：内容是否仍准确、能否在需要时被找到。诊断输出和数据年龄只用于挑选审查对象，不自动证明记忆应删除、拆分或降权。

## 入口选择

- 刚发生事实纠错、现实反例或判断分歧时，从相关概念开始，读全文及推荐节点，再做单节点校准。
- 旧概念可能彼此冲突时，使用 [horon-memory-audit-belief-duel](../horon-memory-audit-belief-duel/SKILL.md)。
- 内容可能没有行为价值或推断超出证据时，使用 [horon-memory-audit-dead-data-purge](../horon-memory-audit-dead-data-purge/SKILL.md)。
- 同类错误反复发生或多个节点重复同一模式时，使用 [horon-memory-audit-pattern-extraction](../horon-memory-audit-pattern-extraction/SKILL.md)。
- 名称、书腰、别名、Tag 或推荐让内容难以召回时，使用 [horon-memory-audit-discoverability](../horon-memory-audit-discoverability/SKILL.md)。
- 单个概念混装多件事或正文难以维护时，使用 [horon-memory-audit-node-decomposition](../horon-memory-audit-node-decomposition/SKILL.md)。

## Horon 命令入口

先将 `HORON_DIR` 设为当前机器上的 Horon 仓库目录。技能文件位于 Horon checkout 内，因此多个客户端可以链接到同一份技能：

```bash
export HORON_DIR="/path/to/your/horon"
cd "$HORON_DIR"
set -a
. ./.env
set +a
HORON="$HORON_DIR/.venv/bin/python"
CLI="$HORON_DIR/frontend/cli.py"
```

`HORON_REMOTE_KEY` 配置后，CLI 查询和写入会操作 AISoulKeeper 远端记忆；Hook 在本机运行。不要为审计直接编辑 SQLite。常用命令：

```bash
"$HORON" "$CLI" login
"$HORON" "$CLI" list_concepts
"$HORON" "$CLI" read_concept "概念名"
"$HORON" "$CLI" search_keyword "关键词"
"$HORON" "$CLI" audit
"$HORON" "$CLI" audit --concept "概念名"
"$HORON" "$CLI" suggest_name "概念名"
"$HORON" "$CLI" recent 30
```

`audit` 检查图谱/插件，`audit --concept` 检查指定概念的内容范围、体积和名称匹配。`suggest_name` 只给候选，不会替你改名。Horon 没有 Nocturne 的 `system://diagnostic`、随机抽样 URI、Memory ID 路径树或 priority/disclosure 字段；不要伪造这些能力。对应检查改用概念清单、Tag、`when_to_read`、别名及 `[ YOU MAY ALSO NEED ]` 推荐关系。

## 单节点先验校准

先读完整概念和相关推荐，再把记录分成外部事实、当时观察、解释/推断和当前做法。核查可取得的来源或当前运行状态。若结论已失效，用 Horon `update <概念> content --old-file <文件> --new-file <文件>` 修正正文，保留仍有价值的事实依据、时间和适用边界。不要把近期反馈直接泛化成永久规律。

修改前简短确定：旧判断基于什么、现在有什么新证据、修改会改变未来哪项行动。未形成稳定结论时保持只读并记录待核事实。

## 修改与验证

1. 保存待修改概念的 `read_concept` 完整输出到权限受限的临时文件，确保有可恢复的正文副本。批量操作前先从 AISoulKeeper 下载 SOUL.db 备份，或使用当前服务支持的备份入口；不确定备份是否完成时不做破坏性变更。
2. 一次聚焦一个根因和一小组概念。更名、正文更新、别名、推荐边和删除分别用对应的 Horon 命令。
3. 移动内容时先创建并验证目标，再从旧正文移除已迁移部分。别名指向同一概念，不等于重复正文。不同概念正文相似时先比较事实与用途。
4. 每次写入后 `read_concept` 回读，必要时 `audit --concept` 检查，并验证 Tag、别名、推荐和父主题仍可找到。检查修改是否让未来判断或召回发生实质改善。
5. 一批审计完成后用 `recent` 核对实际改动范围，并更新审计记录。

Horon 的正文超过 8 KiB 会提示，超过 12 KiB 后不能继续增加。体积是检查信号，不是拆分的充分理由。详情见 [horon-cli 中的节点超长说明](../horon-cli/SKILL.md)。

若同一概念在本次审计中已经改过两次，先暂停后续改写并重新核对证据，避免围绕措辞反复摇摆。
