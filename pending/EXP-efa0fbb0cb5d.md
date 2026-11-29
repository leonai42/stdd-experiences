---
adoption_count: 0
category: runtime_deviation
community_votes_unuseful: 0
community_votes_useful: 0
confidence: 0.5
detection_trigger: 浏览器实测：切换分支后 title 仍为旧分支名；自动播放停止后按钮仍显示「暂停」
experience_id: EXP-efa0fbb0cb5d
first_seen: '2026-11-29'
fix_template: 把派生标签改为刷新函数（refreshTitle/stopAuto 持按钮引用），状态迁移处显式调用；E2E 回归点固化进 integration-test
language: javascript
last_seen: '2026-11-29'
lifecycle_state: discovered
occurrences: 1
pattern: UI 组件状态切换后，标题/按钮文字等派生标签停留在旧状态
project_type: null
provenance: ai-inferred
provenance_weight: 0.6
root_cause: title/按钮文字在初始化时一次性赋值，状态迁移分支里只重建数据不刷新派生 DOM 文本；功能正确但显示误导
severity: medium
source_change: 2026-11-29-c1-contract-sample-chapter
source_file: ''
tags:
- 状态标签
- 回归
---


