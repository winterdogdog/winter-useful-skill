# winter-useful-skill

`https://github.com/winterdogdog/winter-useful-skill.git` 是四节点（`winterrich` / `nas-ops` / `home-win10` / `mac-air`）所有好用 Skill 的**唯一统一维护仓库**（Winter 正式指令，父任务 WIN-5）。

---

## 一、仓库定位与维护原则

1. **唯一权威源**：以后任何节点新写或修改好的 Skill，都必须同步上传到本仓库统一维护，不得散落在节点本地。
2. **目录规范**：每个 Skill 独立一个一级目录 `<skill-name>/`，至少包含：
   - `SKILL.md`：Skill 权威正文（必须完整保留 YAML frontmatter 与条款内容）
   - `README.md`：配套说明文档（写清来源、适用场景、维护方式与变更记录）
3. **Commit Message 规范**：每次提交必须明确写清**来源（节点/出处）**与**用途**，推荐使用约定式前缀（如 `feat(skills):`、`fix(skills):`、`docs(skills):`），正文显式标注：
   ```text
   来源：<节点/出处>
   用途：<本次新增或修改的目的与影响范围>
   ```
4. **四节点协作规则**：
   - `winterrich`：唯一调度者，负责拆任务、路由、验收与审批；
   - `nas-ops` / `home-win10` / `mac-air`：按分派执行；写入本仓库时严格遵循**单写入者**与**先拉后推（`git pull --rebase` 后再 `git push`）**原则，避免并发冲突；
   - 每次同步完成后，回报仓库链接与完整 commit SHA。

---

## 二、核心 Skill 索引

| Skill 目录 | 用途简介 | 来源 | 文档入口 |
| :--- | :--- | :--- | :--- |
| `design-principles/` | 决策与拆任务长期设计原则：硬不变式、取舍默认、多节点分工判断 | Paperclip 公司技能库（Winter / 西西整理） | [SKILL.md](./design-principles/SKILL.md) / [README.md](./design-principles/README.md) |
| `project-goals/` | 成功衡量与子系统验收标准及优先级顺序 | Paperclip 公司技能库（Winter / 西西整理） | [SKILL.md](./project-goals/SKILL.md) / [README.md](./project-goals/README.md) |
| `empirical-research/` | 新需求与新想法的实证研究判断原则、一手来源规范与停损线 | Paperclip 公司技能库（Winter / 西西整理） | [SKILL.md](./empirical-research/SKILL.md) / [README.md](./empirical-research/README.md) |
| `google-video-pipeline/` | Google 会员额度池 AI 视频流水线判断、选档策略、五种搭法与 Paperclip 落地规范 | leaf_sanren 实测帖（Winter / 西西整理） | [SKILL.md](./google-video-pipeline/SKILL.md) / [README.md](./google-video-pipeline/README.md) |
| `lure-pokedex-video-pipeline/` | 60 秒 16-bit 像素科普短视频（《路亚图鉴》系列）端到端配置驱动制作流水线与质检交付规范 | 实战沉淀（WIN-4 / WIN-24 / WIN-26，winterrich 整理） | [SKILL.md](./lure-pokedex-video-pipeline/SKILL.md) / [README.md](./lure-pokedex-video-pipeline/README.md) |

---

## 三、目录结构

```text
winter-useful-skill/
├── README.md
├── design-principles/
│   ├── README.md
│   └── SKILL.md
├── empirical-research/
│   ├── README.md
│   └── SKILL.md
├── google-video-pipeline/
│   ├── README.md
│   └── SKILL.md
├── lure-pokedex-video-pipeline/
│   ├── README.md
│   └── SKILL.md
└── project-goals/
    ├── README.md
    └── SKILL.md
```
