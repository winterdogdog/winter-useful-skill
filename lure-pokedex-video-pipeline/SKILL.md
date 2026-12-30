---
name: lure-pokedex-video-pipeline
description: 60秒16-bit像素科普短视频（《路亚图鉴》系列）端到端配置驱动制作流水线：3步多节点分工、品红/绿幕抠图与16:9首帧、Veo混合动效与0点降级、本地Qwen3-TTS多音字配音、Zpix字库门禁、9镜渲染质检与≤9MB网页直链交付。
---

# lure-pokedex-video-pipeline

60 秒 16-bit SNES 风格像素科普短视频（《路亚图鉴》系列及同类 9 镜 RPG 像素图鉴短视频）的**端到端配置驱动制作流水线**。沉淀自实战样片 NO.001（翘嘴）、引擎重构与 NO.002（大口黑鲈）全流程验收经验；与 `google-video-pipeline`（高层额度池与选档判断）及 `design-principles`（单写入者、批次与发布红线）配合使用。

---

## 一、架构总览与核心不变量

### 1. 公共引擎 + 单集隔离目录（零污染原则）
- **通用引擎目录**：`/data/workspace/lure-pokedex-engine/`
  - `run_pipeline.py`：3 步总控入口（默认复用既有 `.venv`，不重复建虚拟环境）
  - `tts_pronunciation_dict.json` + `scripts/tts_dict.py`：多音字/英文缩写/数字 TTS 统一发音字典
  - `shared_assets/`：30 项只读公共素材（2 张水下空景背景、白条饵鱼、通用挂底石木、12 个 8-bit 音效、64s 循环 BGM、`Zpix` 像素中文字体、水花/咬口序列帧 + `manifest.json` SHA-256 清单）
  - `templates/`：`episode.template.json`、`prompts.template.json`、`render_config.template.json`
  - `scripts/01_generate_batch.py` ~ `07_qa_verify_render.py`：7 个配置驱动核心脚本
- **本地 GPU 配音包**：`/workspaces/lure_pokedex_tts_kit/`（`win10_batch_qwen3_tts.py` + 同步副本 `tts_dict.py` / `tts_pronunciation_dict.json`）
- **单集隔离规范**：
  - 每集单开独立工单与独立工程目录 `/data/workspace/epXX-<species>-pokedex/`，不背历史长上下文；
  - 公共素材一律**只读复制**并核验 SHA-256，严禁修改往期成片、配音原件或历史备份；
  - 调整引擎脚本前必须先留 `.bak_<date>` 备份并确认向后兼容往期配置。

### 2. 多节点分工与 3 个强制人工闸口
- **`winterrich`（总管大脑 / 唯一调度者）**：拆脚本、写配置与规格书、审拼图/听配音/验切点、管预算账本与对外交付。长规格书务必先落盘为共享目录 `.md`（如 `/workspaces/<episode_code>/stepX_spec.md`）再派短单，防止长消息截断。
- **`nas-ops`（24h 本地引擎节点）**：唯一代码/引擎写入者；负责免费静帧生图、精抠锁资产、可选 Veo 执行、1080p 渲染、机械 QA 与一键交付。
- **`home-win10`（本地 GPU 节点）**：仅在步骤 2 经人工确认时间窗口后唤醒 **1 次**，批量跑完 9 镜本地 `Qwen3-TTS 1.7B` 配音即停，不常驻空转。
- **3 个强制人工审批闸口**：
  1. **开跑前确认**：脚本 9 镜文案（字数与字库预检）、新增素材清单、预计额度（0 点纯代码 / Veo 混合档位与封顶上限）；
  2. **步骤 1→2 挑图锁定**：查看透明主体拼图 + 16:9 首帧拼图，一次性锁定首选素材、确认 Veo 扣点授权（若启用）及本地 GPU 节点唤醒窗口；
  3. **成片审片与对外发布审批**：交付 1080p 网页直链版 + 质检拼图供审片；**严禁未经点头擅自对外发布**。

---

## 二、标准 9 镜 60 秒叙事结构（目标 280–310 字 / 58–62 秒）

| 镜号 | 模块 | 目标时长 | 视觉与 UI 要点 |
| :--- | :--- | :---: | :--- |
| `S01` | 3 秒钩子 | ~3.2s | 高冲突开场（炸水/截杀/咬口）；可用 16:9 专属首帧或 Veo 底片 + 水花/震屏 + 顶部 `ALERT` 警示条 |
| `S02` | 标题卡 | ~3.2s | 图鉴编号 + 鱼种大字标题（4 字以上标题需动态避让副标题防碰撞）+ 拉丁学名 + 主角鱼循环游动 |
| `S03` | ① 习性 | ~8–9s | **左空右实**构图（左 40% 留给 RPG 属性信息卡，右 60% 展现栖息结构与捕食习性） |
| `S04` | ② 窗口期 | ~7–8s | 24 小时活性曲线（晨昏高峰带 + 正午低谷带）+ 3 张简明时间窗口卡 |
| `S05` | ③ 选饵 | ~8–9s | 4 款核心拟饵透明像素主体展示，卡框高亮随口播节拍同步切换 |
| `S06` | ④ 手法 | ~8–9s | 标点作钓/收线手法演示（抽停/跳底/慢卷）+ 拟饵轨迹/水波 + 攻击咬口星芒 |
| `S07` | ⑤ 装备 | ~8–9s | 对应鱼种竿轮高亮展示（如直柄纺车轮 vs 枪柄水滴轮，需切换对应透明主体与高亮框）+ 4 栏参数卡 |
| `S08` | 选型速记 | ~6–7s | 场景→拟饵速查对比表，复用 `S05` 四组拟饵图标高亮对应 |
| `S09` | 梗收尾 | ~5–6s | 路亚人共鸣幽默收尾（如挂底/空军战报弹窗），画面中上部留干净暗蓝水放 RPG 战报框 |

---

## 三、端到端四阶段执行流程

### 阶段 0：脚本落盘与 0 费用预检（Dry-Run）
1. 从 `lure-pokedex-engine/templates/` 复制并填写三份配置文件到 `<episode_dir>/00_specs/`：
   - `episode.json`：9 镜文案（`display_text`）、`tts_overrides`、序列帧动画定义、音效事件；
   - `prompts.json`：复用公共资产项标 `shared_asset`，仅列出本期新增透明主体与可选 16:9 首帧；
   - `render_config.json`：分辨率、安全区、色板、各镜 `backdrop_mode` 及 UI 文本。
2. 执行 0 网络/0 费用预检，必须双项通过后再派单生图：
   ```bash
   PY=/data/workspace/win4-culter-pokedex/.venv/bin/python
   ENG=/data/workspace/lure-pokedex-engine
   EP=/data/workspace/epXX-species-pokedex

   $PY $ENG/run_pipeline.py --episode-dir $EP --step dry-run --tts-profile qwen3_tts
   ```
   - **字体门禁**：`Zpix` 覆盖率必须 **100%（0 缺字）**；
   - **多音字预览**：确认 `tts_text` 读音准确（如 `中鱼→众鱼`、`ML调→M 埃欧掉`、`图鉴02→图鉴零二`），且 `display_text` 字幕原文零污染。

### 阶段 1：免费静帧生图、精抠与双拼图挑图（`nas-ops`，0 视频点）
1. **仅调用免费静态图**：`01_generate_batch.py` 仅顺序调用 `gflow image t2i`（绝不调视频接口），每组生成 3–4 张候选；连续失败 2 次自动停损并导出网页端人工提示词包 `00_specs/flow_web_manual_prompts.md`。
2. **抠图色幕选型避坑（关键经验）**：
   - 默认绿幕 `#00FF00`（`chroma_color: "green"`）适合银白/红蓝系主体；
   - **凡主体含绿色/黄绿色像素**（如大口黑鲈橄榄绿背、西瓜绿软虫、黄绿亮片裙），必须在 `prompts.json` 中显式指定**品红幕 `#FF00FF`**（`chroma_color: "magenta"`）并在提示词中写 `flat solid #FF00FF chroma magenta background, no shadows, no water, no text`；
   - `02_cutout_and_lock.py` 执行硬边二值 Alpha（禁止羽化）、封闭孔洞清理（鱼钩/导线环/钢丝臂）、1px 溢色剥离与 8px 紧裁。
3. **16:9 专属场景首帧（可选 Veo / 高清代码底图两用）**：
   - 对核心动作镜（如 `S01 / S03 / S06 / S09`）生成 16:9 专属像素场景首帧，提示词强约束安全区：顶部 12% 留 HUD、底部 18% 留字幕、`S03` 左 40% 留卡片区，且严禁生成文字、字母、UI 或水印。
4. **出双拼图交人一次锁定**：
   - 拼图 A：全部透明主体抠图结果（含候选编号与尺寸/残留指标）；
   - 拼图 B：全部 16:9 首帧（叠加安全区标线）。
   - 确认锁图后写入 `step1_picks.json`，锁定资产至 `04_locked_assets/`，复制公共素材并生成程序化像素序列帧（`03_prepare_font_and_anims.py`）。

### 阶段 2A（可选）：Veo 图生视频混合动效与 WAF 停损降级（`nas-ops`）
- 仅在人工明确授权扣点与总上限后执行，对锁定首帧串行运行 `gflow video i2v`：
  - 首条必须带 `--max-credits` 单条报价护栏实测实时单价，逐镜记录前后余额；
  - 单镜最多重试 1 次，连续 2 次失败立即停损。
- **风控/WAF 停损铁律**：
  - 若自动化提交触发 Google Flow WAF 或 reCAPTCHA 拦截（如 `WafRejectionError: PUBLIC_ERROR_UNUSUAL_ACTIVITY`），**严禁尝试绕过、解验证码或反复重刷**，立即 0 扣点停损，回报原因并给出 3 条标准降级路径由人拍板：
    1. **0 点纯代码高清降级（保交付首选）**：直接复用已锁定 16:9 专属首帧做 `keyframe_motion`（最近邻像素推拉镜 + 冲击变焦 + 水花/咬口/气泡 + 震屏）；
    2. **可见浏览器人工接管**：由用户在本地可见浏览器上传 `04_locked_assets/veo_keyframes/key_Sxx.jpg`，按已准备好的英文 Prompt 手动生成 `veo_Sxx.mp4` 放回 `step2a_veo/`；
    3. **先 0 点出片、后续热插拔升级**：先按路径 1 交付成片，日后随时补齐 `veo_Sxx.mp4` 后在 `render_config.json` 切 `backdrop_mode: "veo_clip"` 即可无损重渲。

### 阶段 2B：本地 GPU 配音与音频规范（`home-win10`）
1. 导出精简输入 `episode_tts_input.json`（含 `shots`、`tts_overrides`），派发 `home-win10` 执行 `/workspaces/lure_pokedex_tts_kit/win10_batch_qwen3_tts.py`：
   - 模型：`Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice`，音色 `Dylan`（明快科普男博主风格）；
   - 自动套用 `tts_pronunciation_dict.json`，支持按镜断点续跑；
   - 统一静音裁剪 + 单次 `--atempo 1.25` 紧凑节奏 + 两遍 `ffmpeg loudnorm` 输出 **48kHz 16-bit 单声道 `-16.0 LUFS`（True Peak ≤ -1.5 dBFS）** WAV 与连播试听 MP3、`vo_manifest.json`。
2. 回传至共享目录后，总管核对逐镜时长、总时长（目标 ~55–57s，加转场间隔后成片落在 58–62s）、SHA-256 及多音字读音，必要时单镜重跑 `--shots S0x`。
3. **防二次变速铁律**：若步骤 2B 已在 GPU 端完成 `--atempo 1.25`，步骤 3 导入 WAV 时**必须使用 `--atempo 1.0`** 原速直导，严禁再次变速。

### 阶段 3：配置驱动 1080p 渲染、质检与 `--deliver` 一键交付（`nas-ops`）
1. **音频混音 + 视频渲染 + 质检交付**：
   ```bash
   # 导入已标准化 WAV（注意 --atempo 1.0 避免二次变速）并混音 SFX + BGM
   $PY $ENG/run_pipeline.py --episode-dir $EP --step audio \
     --vo-engine import-wav --import-dir /workspaces/<episode_code>/step2b_tts/vo_48k --atempo 1.0

   # 全量渲染 1080p 母版 + 机械 QA + 自动压出 <=9.0MB 1080p 网页直链版并校验 SHA-256
   $PY $ENG/run_pipeline.py --episode-dir $EP --step render --deliver --episode-code <episode_code>
   ```
   - 单镜微调支持 `--shots S05` 0 点秒级局部重渲。
2. **像素美学与防穿帮硬规**：
   - 全流程严禁双线性模糊缩放，严格使用 `Image.NEAREST` 像素缩放；
   - `Zpix` 仅使用 12px 整数倍字号（`12/24/36/48/60/72`）；
   - `backdrop_mode: "keyframe_motion"` 或 `"veo_clip"` 启用时，对底图已自带主角鱼或挂底道具的镜头，必须关闭重复前景叠图（`suppress_hero_overlay` 等），避免画面出现“两条主角鱼”或重复挂底道具；
   - `S02` 标题超 3 字时动态下移副标题避碰；`S07` 按目标鱼种切换直柄纺车轮或枪柄水滴轮素材及对应轮座高亮框。
3. **验收门槛（全项 PASS 才可交付）**：
   - **机械指标（`qa_report.json` + `delivery_summary.json`）**：
     - `1920×1080` / `30 fps` / `H.264 (yuv420p)` + `AAC 48kHz stereo`；
     - 总时长 58–62s，音画时长差 `< 0.15s`，逐镜帧数与 `timeline.json` 精确一致；
     - 综合响度约 `-16.0 LUFS`，True Peak `≤ -1.0 dBFS`（0 削波）；
     - 二进制校验 MP4 原子顺序为 `moov` 在 `mdat` 之前（`+faststart`）；
     - 全片 `batch3_font_check.json` 覆盖率 **100%（0 缺字、0 空白渲染）**；
     - 网页直链版体积严格 **`≤ 9,000,000 B`（≤ 9.0 MB）**，且音轨由母版 `-c:a copy` 无损拷贝。
   - **人工视觉复核（必须实际看图，不看自述）**：
     - 核查 `shots_contact_sheet.png`（9 镜逐镜查主体、抠图边缘、标题/卡片/字幕安全区）；
     - 核查 `transitions_contact_sheet.png`（全部 8 处切点前后帧，查无黑帧、无串台、无字幕截断）；
     - 核查 `audio_timeline_check.png`（人声、SFX、BGM 分布与响度无截断）。

---

## 四、交付清单与消耗账本模板

每次成片交付必须随单附齐以下证据（未对外发布前仅限内部审片）：
1. **1080p 网页直链版**（`≤ 9.0 MB`，支持浏览器直接播放/下载）+ **1080p 满画质母版**（CRF 18，存共享目录）及双方 SHA-256；
2. **三张质检图**：9 镜关键帧总览图 + 8 处切点逐对质检拼图 + 音频时间轴波形图；
3. **机械报告**：`qa_report.json`、`delivery_summary.json`、`batch3_font_check.json`；
4. **资源与预算账本**：写清 Google Flow 起始/实扣/剩余点数、Colab CU（通常 0）、本地 GPU 唤醒次数、往期资产零污染核验及工具链/失败停损记录。
