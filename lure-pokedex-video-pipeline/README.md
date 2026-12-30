# lure-pokedex-video-pipeline

## 来源
- **出处**：从《路亚图鉴》系列实战沉淀（NO.001 翘嘴样片 WIN-4 → 通用模板引擎重构 WIN-24/25 → NO.002 大口黑鲈首秀 WIN-26），由 `winterrich` 整理并同步至 Paperclip 公司技能库与本仓库
- **首次入库**：由 `nas-ops` 节点按 `winter-useful-skill` 统一规范同步提交

## 适用场景
- 批量制作《路亚图鉴》系列后续各期（NO.003 及以后）60 秒 16-bit 像素科普短视频；
- 复用 9 镜 RPG 像素图鉴结构，快速迁移到其他垂类（钓鱼装备、生物图鉴、数码/硬件科普等）60 秒像素科普短视频；
- 多节点协同（总管调度 + 24h 本地渲染节点 + 本地 GPU 配音节点）落地 0 点纯代码高清出片或 Veo 混合动效热插拔流程。

## 配套工程与依赖
- 通用引擎：`/data/workspace/lure-pokedex-engine/`（30 项只读公共素材、7 个配置驱动脚本、`run_pipeline.py`、`tts_pronunciation_dict.json`）
- 本地 GPU 配音包：`/workspaces/lure_pokedex_tts_kit/`（`Qwen3-TTS-12Hz-1.7B-CustomVoice` + `Dylan` + `-16.0 LUFS` 两遍响度规范化）
- 上游判断原则：配合 [google-video-pipeline](../google-video-pipeline/SKILL.md) 与 [design-principles](../design-principles/SKILL.md) 使用

## 维护方式
- 权威正文见 [SKILL.md](./SKILL.md)，修改时需保留完整 YAML frontmatter；
- 后续若升级引擎模板、补充新鱼种/多音字字典规则或新增 Veo/音频工具链经验，按单写入者与先拉后推原则更新本仓库，并在 commit message 中注明来源与用途。

## 变更记录
- `2026-12-30`：初始版本，沉淀 NO.001 翘嘴 + 模板化重构 + NO.002 鲈鱼全流程实证规范（含品红幕 `#FF00FF` 精抠、16:9 专属首帧 `keyframe_motion` / `veo_clip` 热插拔、WAF 0 扣点停损、防二次变速与 `--deliver` ≤9.0 MB 网页直链交付）。
