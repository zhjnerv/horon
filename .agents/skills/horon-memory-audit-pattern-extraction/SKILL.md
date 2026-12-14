---
name: horon-memory-audit-pattern-extraction
description: 当多条 Horon 概念重复记录同一教训，或旧教训建立后同类错误再次发生时使用。
---

# Horon 重复模式与复发审计

目标是找出重复记录和失效的召回/行动路径，不是机械地把相似文字合并成一句格言。

## 1. 汇集案例

```bash
cd "$HORON_DIR"
set -a; . ./.env; set +a
.venv/bin/python frontend/cli.py search_keyword "错误或情境关键词"
.venv/bin/python frontend/cli.py recent 50
.venv/bin/python frontend/cli.py read_concept "相关概念甲" "相关概念乙"
```

记下相关概念名称、时间线、实际行为/结果和当前推荐关系。区分同一事实的不同名称（alias）与不同概念正文之间的真正重复。核对旧“解法”写入时间是否早于复发案例。

## 2. 查明为什么旧记录没起作用

- 旧概念是否放在当时实际会走到的入口？在 Horon 中检查名称、`when_to_read`、Tag、关键词别名和推荐边。
- 触发条件是否足够具体，能在行动之前匹配？是否误依赖自我觉察？
- 旧记录是否过于抽象，没写清事实依据、适用边界和下一步动作？
- 这是否其实是工具/流程故障，需要修正技术资料，而非新增一条心理教训？
- 近期事实是否改变了旧规则的适用条件？

若需要在用户消息或工具调用事件到来时自动提醒，可评估把有效做法实现为 Horon sensor/guard，具体规则参照 [Horon circuit 技能](../horon-circuit/SKILL.md)。只有规则稳定、触发信号可验证且误触代价可接受时才建电路；普通知识保留为 plain 概念。

## 3. 提炼或保留案例

对重复事实合并前，确定一个承载当前判断、证据来源与边界的概念。用 `update` 修正承载概念；仍有独立案例价值的保留为单独概念，并用 Tag 或推荐关系连接。没有独立事实、案例或召回用途的重复内容，在确认已被承载概念覆盖且备份完成后才删除。

Horon 当前的推荐关系不是 Nocturne 的树状 parent/child，不能按父子 URI 规则批量搬动。更新后回读所有相关概念，并用原复发场景关键词测试搜索路径，确认新入口早于错误动作出现。
