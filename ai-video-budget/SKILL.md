# AI 视频四本账与镜头预算

## 先分账再开工

- 把一张会员卡拆成四本账分别记。助手额度付看片拆解和调度，Flow 点数付真实运动生成，Colab 单元付云显卡渲染，API 赠金付后台调用。

- 每期出片前更新一页权益账。写清四本账的余额、过期日和单价，过期规则以当期官方权益页为准。

- 生成前先报价。让执行 Agent 先报本期预计消耗哪本账多少，用户点头后再提交生成。

- 先低清试构图和动作。确认对了再出高清，不在提示词里省略分辨率而默认吃贵档。

- 不为不用浪费而硬凑生成。点数过期不等于必须花掉，硬凑烧的是时间。

- 不顺手订阅教程里推广的年付工具。先按单条成本算账，设单期预算上限再试用。

## 定镜头预算

- 出片前先列镜头表。逐镜标注用代码动效、静帧平移缩放还是付费生成。

- 只给真正需要动的镜头付生成点数。参考量级是 36 个镜头只给约 16 个付点数，其余用静帧和代码完成。

- 给每期设定生成镜头上限和单期点数上限。超限先砍镜头，不先加预算。

- 先挑首帧再让它动。首帧不对就重挑，不靠多轮生成返工救。

- 把口播台词类型对应到画面样式并写成规则表。讲痛点、讲功能、讲风险、讲结论各定一套版式，模板化后每期只填内容。

## 证据边界

- 本方法源自 leaf_sanren 的 X 长文导语、评论和公开转载摘要，未读到长文全文。点数、价格和模型名是作者当时口径，用前核当期权益页。

- 原始索引和深挖清单在 `~/workspace/your_files/leaf-sanren-2026/`。需要查出处时先读索引再读原帖。

## 相关 skill

- 剪辑出口和拉片拆解见 [AI 视频剪辑出口与拉片拆解](~/workspace/custom-skills/ai-video-editing/SKILL.md)。

- Colab 单元怎么花见 [Colab 云显卡使用纪律](~/workspace/custom-skills/colab-gpu-discipline/SKILL.md)。

- 派活额度纪律见 [多 Agent 派活额度纪律](~/workspace/custom-skills/agent-quota-discipline/SKILL.md)。

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
