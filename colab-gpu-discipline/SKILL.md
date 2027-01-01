# Colab 云显卡使用纪律

## 开机计费与关机报账

- 把 Colab 当临时算力不当机器。关机全清，真正留下的资产是脚本，脚本和产物都存回本地或 NAS。

- 开机就计费。派活时写死跑完下载产物、关机、汇报消耗，事后核对会话已释放，忘关机是最大浪费。

- 先查余额再开机。确认计算单元真的在账上并看过期时间，权益数字以当期官方页为准。

- 批处理攒一批一次借卡跑完。不为单条小活开机，字幕转写、超分和批量抽帧都攒批。

## 选卡与最小验证

- 按活选卡。轻量转写和超分用保底卡，量化视频模型用显存够的卡，选对卡比省着用更省。

- 本地显存不够的活才上云。本地能跑的先本地跑，云卡补的是显存和并行短板。

- 先做最小验证再进流水线。拿一条已有素材跑超分全链路，验证画质、真实扣费和按时关机三项，过关再谈出片和批处理。

- 验证脚本写成可重跑的。借卡、跑活、下载、关机、报消耗一条链，下次几分钟重建环境。

## 数据与账号边界

- 只传当次任务必需的素材。账号密钥和私人素材整包不上云端机器，敏感内容本地跑。

- 开源模型的许可和生成内容规则照样守。换到云端跑不改变许可义务。

- 不用非官方工具接管已登录的浏览器或账号。需要网页提交时手动提交，Agent 只准备素材和提示词。

## 本地先行判断

- 先判断本地显卡能不能跑再决定上云。RX 9070 XT 16G 加 32G 内存跑 H3 样片能稳跑但内存偏紧，64G 以上更从容。

- 本条源自西西转述的 Winter 2026-12-31 实测。本地能稳跑的活不上云，云单元留给本地跑不动的。

## 证据边界

- 本方法源自 leaf_sanren 的 X 长文导语、评论和公开转载摘要，未读到长文全文。单元数量、价格和卡型是作者当时口径，用前核当期权益页。

- 原始索引和深挖清单在 `~/workspace/your_files/leaf-sanren-2026/`。需要查出处时先读索引再读原帖。

## 相关 skill

- Colab 单元在四本账里的位置见 [AI 视频四本账与镜头预算](~/workspace/custom-skills/ai-video-budget/SKILL.md)。

- 把云端活派给 Agent 的纪律见 [多 Agent 派活额度纪律](~/workspace/custom-skills/agent-quota-discipline/SKILL.md)。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
