# 多 Agent 派活额度纪律

## 调度与执行分开

- 调度层和执行层分清。协调者派活和验收，执行 Agent 只接单点任务，不让执行者再指挥其他 Agent。

- 不开定时唤醒和例行轮询。没有变化不唤醒，没有变化不汇报。

- Agent 之间不寒暄不互确认。长资料存文件，回复只回结论和链接，避免大段原文反复重读。

- 派活 prompt 写清里程碑和进度播报。长任务分段吐一行人话进度，限定返工轮次，同错两次就停下来报告。

- 派活前先查正在运行的 Agent 和 workspace。防重复派同一件活。

## Paseo 派活规矩

- 每个任务单独用 worktree 隔离分支。先建隔离 workspace 再派 Agent，不进共享的本地 workspace。

- 保持询问模式。不跳过权限确认启动 Agent，隔离分支和独立文件夹双保险。

- 交付要求写进派活。需要可编辑工程的活写明双份交付，只交成片视为未完成。

## 分工与替补

- 主力额度留给剪辑和代码。中文办公和国内应用类活切给 WorkBuddy 作替补，主力额度断档时才轮换。

- 替补也要先接通。桌面版和 CLI 登录态分开，派活通道接的是 CLI，提前登录并冒烟测试，断档时才切得过去。

- 单任务单 Agent 不并行扇出。多开子 Agent 容易触限额，扇出前先算账。

- 某个 Agent 变笨或变慢时先怀疑界面层和上下文管理。换 harness 前先查当期官方条款，不为重复建设冒账号风险。

## 任务闸口与巡检

- 让每个任务闸口对用户可见。派活后报清 Agent、主机、分支和当前阶段，用户不用猜活走到哪了。

- 把常规确认和要拍板的事分开。常规确认自己处理并同步结果，只把真正需要用户决定的事抛出来，一次一个。

- 对长任务定期巡检状态。发现卡住、等批准或跑偏时及时报告，不等用户来问。

- 本节源自西西转述的 Winter 2026-12-31 派多台机器做视频的实操经验，含鳜鱼 NO.003 的教训。

## 账号与数据红线

- 不把订阅登录态或 cookie 喂给其他 Agent 换额度。不让 Agent 碰真实支付和自动下单。

- 不解密微信等聊天数据库取数。知识整理只用有权使用的材料，脱敏在喂给模型之前完成，原话和他人隐私不进库。

- 新工具先审计再装。尤其要读写本地工程目录或提供本地接口的工具，接口只连本地不暴露到局域网以外。

## 证据边界

- 本方法源自 leaf_sanren 的 X 长文导语、评论和公开转载摘要，未读到长文全文。工具评价是作者当时口径，用前核当期情况。

- 原始索引和深挖清单在 `~/workspace/your_files/leaf-sanren-2026/`。需要查出处时先读索引再读原帖。

## 相关 skill

- 视频出片的分账方法见 [AI 视频四本账与镜头预算](~/workspace/custom-skills/ai-video-budget/SKILL.md)。

- 剪辑活的出口选择见 [AI 视频剪辑出口与拉片拆解](~/workspace/custom-skills/ai-video-editing/SKILL.md)。

- 云算力活的纪律见 [Colab 云显卡使用纪律](~/workspace/custom-skills/colab-gpu-discipline/SKILL.md)。

## Available connectors

- [Paseo](~/workspace/custom-connectors/custom.paseo/CONNECTOR.md) for 把任务派给台式机上的 Agent 并用 worktree 隔离。

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
