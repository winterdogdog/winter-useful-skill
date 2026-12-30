---
name: google-video-pipeline
description: 用 Google 会员额度池做 AI 视频的流水线判断：核心原则、Antigravity/Flow/Colab/AI Studio 额度池分工、选档判断、五种搭法与 Paperclip 落地规范。
---

# google-video-pipeline

用 Google 会员额度池做 AI 视频的流水线判断。来源：leaf_sanren《Google 会员做 AI 视频教程 0-1：5 种搭法、6 条成片》实测帖，Winter 让西西学习后整理。

## 核心原则

- 先找参考视频照着复刻，别凭空创作。第一步永远是 Antigravity/Gemini 逐秒拆参考：镜头、构图、运动、切点、声音。
- 生成前列镜头清单和预计点数，经 Winter 确认再开跑。
- 先批量出首帧供挑选，再生成视频。
- 成片后每个切换点截图自查：挡脸、文字溢出、空白帧、身份漂移。
- 云任务跑完立刻关机停计费（colab stop），异常也要回收。

## 额度池分工（各记各的账）

- Antigravity：总导演，拆分镜、写提示词/代码、调工具、质检。
- Google Flow：首帧图不扣点，视频扣点。只有必须真动的镜头才花点，其余静态图+代码推拉。
- Google Colab：云 GPU 超分、Blender 渲染、声音克隆、口型同步。渲染选总 CU 更低的强 GPU（L4 胜 T4）。
- AI Studio API 赠金：后台直调模型，免开网页。

## 选档判断

- 无脸远景/监控风：360p 生成 + Real-ESRGAN 超分到 1080p，省点。
- 有脸尤其小脸：720p 起步，360p 超分救不回。
- 静态镜头：图片推拉动效替代视频生成，0 点。
- 纯代码能做的动画/剪辑：只用 Antigravity，0 Flow 点。

## 五种搭法

1. 纯 Antigravity：代码复刻动画、口播自动剪辑（先拆规则：主色、版式、贴纸不挡脸）。
2. +Flow：实拍感短片、名画动起来、监控风短片（糊感契合 CCTV）。
3. +Colab：3D 毛坯渲染→V2V 实拍化；纯 Blender 代码建模推进镜头。
4. 数字人：定妆照（闭嘴、手放下）→Flow 开口→Colab 克隆声音对口型。
5. +Editroom MCP：全自动成片+剪辑，产物是可人工拖改的时间轴，不是死文件。

## Paperclip 落地

- winterrich 只做拆解、路由、审批、状态管理；Flow/Colab/Antigravity/Editroom 是可替换执行器。
- 每个额度池建账本：余额、预估、实扣。超阈值 Winter 批准。
- 流水线阶段化：参考拆解→首帧挑选→生成→超分/渲染→剪辑→质检→导出；只重跑失败镜头。
- 每次任务记录工具链、参数、耗时、点数/CU、失败原因。
- 非官方 CLI（如 gflow-cli）要有失效降级和人工接管路径。
