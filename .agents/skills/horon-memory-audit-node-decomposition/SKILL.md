---
name: horon-memory-audit-node-decomposition
description: 当 Horon 单个概念混装独立主题、正文超长、或一个 when_to_read 无法覆盖内容时使用。
---

# Horon 概念拆分

体积只提供审查信号。Horon 正文超过 8 KiB 会提示，超过 12 KiB 后不能继续增长；即使达到阈值，也先判断概念是否真的包含独立主题。

## 1. 找出概念边界

```bash
cd "$HORON_DIR"
set -a; . ./.env; set +a
.venv/bin/python frontend/cli.py read_concept "概念名"
.venv/bin/python frontend/cli.py audit --concept "概念名"
```

通读完整正文，标出事实、判断、操作流程和案例。若不同段落需要不同的名称或 `when_to_read` 才能找回，可能是独立概念。若只是同一主题的一般规则与案例，不要仅为缩短文本而拆分。

## 2. 先建承接概念

1. 为每个独立主题起清楚的名称，写出独立正文和场景化 `when_to_read`。
2. 用 `create_concept <新名称> --content-file <内容文件> --when-to-read "触发场景"` 创建新概念。
3. `read_concept <新名称>` 回读确认后，再从原正文移除已经迁出的段落。
4. 若读者需要从原主题继续看到拆出的概念，用 `place <新概念> --in <原概念> --at <序号>` 建立推荐关系。推荐不是父子关系，正文应在需要时也说明关键关联。

## 3. 处理原概念并验证

如果原概念仍能独立提供一般情境下可用的事实或判断，就保留精炼后的正文。只有在正文已完整迁走、且原节点没有独立检索/关联用途时，才评估删除。删除前检查 Tag、推荐边、别名和其他概念的文字引用，保存原文副本。

拆分后分别执行 `read_concept`、`audit --concept` 和 `search_keyword`。用旧名称/关键词及新场景验证入口，确认事实依据没有丢失、推荐关系有效、各概念边界清楚。父概念不能只剩目录文字；如果它不再能独立处理一般情况，应继续收敛或改为有实际用途的概念。
