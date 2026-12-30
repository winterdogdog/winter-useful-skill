# design-principles

## 来源
- **出处**：Paperclip 公司技能库（Winter / 西西整理）
- **首次入库**：由 `nas-ops` 节点按父任务 WIN-5 规范初始化同步

## 适用场景
- `winterrich` 拆解多节点任务、控制单批派发规模（≤3）与指定单写入者时；
- 各执行节点在本地/云端选型、机械校验与风险边界之间做技术取舍时；
- 涉及对外发布（X、视频号）或跨节点职责边界判定时。

## 维护方式
- 权威正文见 [SKILL.md](./SKILL.md)，修改时需保留完整 YAML frontmatter；
- 原则变更需经 Winter 确认，由指定单写入者先拉后推更新本仓库，并在 commit message 中注明来源与用途。
