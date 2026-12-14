---
name: horon-memory-audit-belief-duel
description: 当 Horon 中两条都仍被采用的判断互相冲突，或子概念的证据挑战父概念时使用。
---

# Horon 判断冲突审计

本技能用于检查真实的判断冲突，不要求制造冲突。Horon 没有 Nocturne 的父子 URI 树；判断关联来自相同主题、Tag、别名、推荐关系及正文中的概念引用。

## 1. 找出冲突双方

```bash
cd "$HORON_DIR"
set -a; . ./.env; set +a
.venv/bin/python frontend/cli.py search_keyword "主题关键词"
.venv/bin/python frontend/cli.py read_concept "概念甲" "概念乙"
```

分别写明两条判断、支持它们的观察/来源、形成时间和适用条件。检查它们是否实际互斥，还是适用于不同时间、对象或条件。

## 2. 核查事实与边界

- 先核对外部事实和原始记录，不以记忆之间的语气或新旧决定真伪。
- 查找能同时保留两条判断的明确边界。若无法表达而必须额外添加例外才能维持旧判断，评估旧判断是否已被反例击穿。
- 区分事实错误、推断错误、策略变化和不同作用范围。不要把真实观察随错误推论一起删除。

## 3. 收敛正文

确定稳定结论后，使用 `update <概念> content` 修正失效正文。可把文件写好并先保存原始读取结果：

```bash
.venv/bin/python frontend/cli.py update "概念名" content \
  --old-file /path/to/old-section.txt \
  --new-file /path/to/revised-section.txt
```

若冲突概念各自仍有独立用途，就保留两者并写明适用边界。若旧概念已无独立行为或事实价值，先确认其推荐边、Tag、别名和引用均已迁移，再考虑删除。不要仅靠降低检索优先级掩盖内容矛盾，Horon 没有 Nocturne 的 priority 字段。

## 4. 回读

对修改过的概念执行 `read_concept`，核对依据、边界、名称、书腰和推荐。对关键概念执行 `audit --concept`。如果新结论依赖外部状态，再检查该状态当前仍成立。
