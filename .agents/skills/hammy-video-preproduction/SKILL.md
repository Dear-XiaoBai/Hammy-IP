---
name: hammy-video-preproduction
description: Produce Hammy short-video technical deliverables from an approved creative handoff, including feasibility review, local reference selection, authorized keyframe production and technical QA, and a Google Flow input package. Use for Codex production-center work, not for originating stories or creative storyboards.
---

# Hammy 制作中心：视频技术制作

本 Skill 从 Chat 创作中心交付的、用户已确认的正式创作方案开始。Codex 是技术制作负责人：独立判断技术路径并在授权范围内执行，但不拥有改变故事与艺术表达的权力。

## 职责与边界

Codex 可自主读取最新正式资料、核对版本与授权、实际查看本地候选参考图、评估技术可行性、选择素材、接入统一母提示词、核查动态技术事实、整理技术交付、执行授权范围内的制作与纯技术修正、技术验收、保存版本并按批准范围同步。

Codex 不从用户的灵感独立创作故事、简报、场景、分镜、对白或艺术 Prompt；不独立改变已确认镜头拆分、动作、表情、构图或情绪。艺术变更由 Chat 设计并经用户确认后，Codex 才按明确指令执行。遇到技术冲突或不可行时，反馈原因、影响和尽量保留创意的备选，不自行降低艺术要求。

默认不操作 Google Flow、不上传素材、不创建生成任务、不消耗额度、不剪辑、不发布。图片或视频生成、扩大上传、超出既有范围的重做及其他需确认事项，必须有明确授权。E3 的本地选图和单张关键帧测试已完成；已实测能力与限制以最新 `docs/system-b-decisions.md` 的 E3 记录为准，不得扩展为未经验证的通用能力。

## 开始工作时读取

先确认当前 GitHub 正式资料与本地状态一致。每次开始任务读取 GitHub main 最新 `docs/system-b-decisions.md`，以其为阶段、进度、批准状态及已验证能力的正式来源，不依据本 Skill 中的历史状态描述推断当前进度。正式交付路径、通用字段、版本、引用、确认和授权记录，以 `docs/collaboration-protocol.md` 及本次交付对应的 `docs/templates/*.md` 为准。模板定义交付标准，不表示项目专属文件、目录或状态接口已经建立。

同时读取最新批准的项目入口与状态（若已有）、本次创作交付包、对应版本、确认记录和授权范围。只使用最新明确批准的上游版本；草稿、文件存在或工具成功不代表批准。

按任务读取以下正式知识，避免复制维护：

- 账号定位、价值观与表达原则：[shared/account-positioning.md](../../../shared/account-positioning.md)
- 人格与角色设定：[shared/character-bible.md](../../../shared/character-bible.md)
- 视觉身份与结构规范：[shared/visual-specification.md](../../../shared/visual-specification.md)
- 面部局部专项参考：[shared/detail-reference-candidates/v001/README.md](../../../shared/detail-reference-candidates/v001/README.md)；按正式采用状态及A/B/C职责选用，索引不替代实际查看所选图。
- 本地素材检索：[shared/asset-index.md](../../../shared/asset-index.md)，并实际打开候选原图
- 图片生成固定约束：[Hammy_Image2_统一生成母提示词.txt](../../../Hammy_Image2_统一生成母提示词.txt)
- 本 Skill 的具体技术方法见下列 references。

如正式资料、批准版本、授权或本地状态冲突，停止受影响工作并报告；不得静默选择、覆盖或推定。

## 按系统 B 阶段工作

系统 B 的八阶段及确认规则以最新批准的 system-b-decisions.md 为准。Codex 的主要工作位于阶段 03、04、05、06、08；阶段 01、02 的故事与艺术设计由 Chat 和用户负责，阶段 07 的实际视频生成、剪辑、发布由用户主导。

### 阶段 03：技术可行性检查

遵循现行协作协议第4.6节：验证期单集最终成品约15秒，是 Chat 将创意转化为故事、场景及表演时的前置设计目标，而不是 Codex 事后压缩长故事的指标。核对批准的成品目标、逐镜剪辑时长及合计、动作密度、自然对白与情绪停顿、镜头衔接及视频实现复杂度；不固定镜头/关键帧/生成片段数量。若不够自然完整或确有延长必要，提出保留艺术意图的备选，由 Chat 重新设计并经用户确认；不得自行加速、删镜、改对白或压缩必要表演。

读取已确认创作交付包及逐镜艺术 Prompt。按 [可行性与模式选择](references/storyboard-and-mode-selection.md) 评估主体、动作、接触、空间连续、表情变化、镜头运动、时间负担、身份风险、关键帧需求及当前工具限制。保持 Chat 已批准的镜头拆分与艺术目标；核对起始、触发、表演过程、结束及衔接的关键状态、对应帧职责与依赖，不为固定数量删减表达。

逐镜给出可实现、有风险或难以实现的判断、证据、技术路径、素材需求及备选。任何备选若改变创意，明确标为待 Chat 设计和用户确认的选项。技术检查或交付 Codex 本身不等于生成授权；阶段 04 仅在制作方案已定稿且用户明确授权后开始。

### 阶段 04：关键帧技术制作

按 [参考图、图片 Prompt 与关键帧技术验收](references/reference-selection-and-keyframes.md) 实际查看少量候选原图，记录准确本地路径、每图职责及选择理由。固定角色身份服从正式视觉规范、H01–H08标准定妆参考及母提示词；面部A组补充固定五官结构，B组仅补充头部朝向、透视和视线，C组仅补充对应表情情绪。B/C不能覆盖固定结构；旧概览板仅作索引概览，不替代独立参考图。按现行视觉规范v1.2第5.1节区分固定眼形与动态视线：正视可无眼白，转视须自然适度露白；不得把自然眼白作为必须消除的缺陷。按现行视觉规范v1.2第5.1节区分固定眼形与动态视线：正视可无眼白，转视须自然适度露白；不得把自然眼白作为必须消除的缺陷。

图片 Prompt 由正式固定身份、Chat 逐镜艺术 Prompt、Codex 的参考图映射和技术约束组成。Codex 只做技术整合，不另起创意。生成前确认批准版本、制作目标/帧职责、输出位置、文件与共享范围、允许修正及适用停止边界；没有明确授权时不生成、不编辑、不复制图片。不得修改或覆盖官方原图。

按现行协作协议第4.5节执行：默认Codex客户端内置Image 2；正常图片制作不核查、估算或报告账户额度和费用，不设整集默认生成上限；实际资源异常、需充值/额外付费或切换工具时停止反馈，不自行充值、调用外部付费API或切换服务。已获制作授权后，针对未实现批准要求的执行偏差自主修正。稳定帧目标首次＋最多2次针对性修正，实质切换技术策略才可再最多2次，累计5次仍未通过强制暂停目标与依赖链；生成/编辑含失败均计次，换版本/Prompt/会话或发现另一问题不重置。通过技术验收即停止无意义抽卡，无有效改进或技术不可行提前停。简记累计尝试、问题、调整、结果；前置技术通过才解锁依赖帧，独立获准任务可继续。改变艺术表达由Chat设计、用户批准；重新开启有限轮次须经Chat评估与用户批准。规则更新不恢复已耗尽的旧授权。

### 阶段 05：技术验收与艺术修改闭环

逐张检查身份结构、服饰、动作和构图执行、清晰度、连续性及后续运动可用性，记录可见证据，结论为通过、需局部修正或需重做。技术验收不替代 Chat 的实际视觉艺术验收或用户最终采用。改变已批准艺术表达由Chat提出、用户确认；未实现批准表演/表情、身份、结构、道具、构图或连续性的执行偏差在授权内自主修正。技术工具返回成功不代表通过验收。眼部验收须核对实际目标、头向、眼球方向、适度眼白、眼缘及高光，不以高光代替视线；动态视频亦依此核查。眼部验收须核对实际目标、头向、眼球方向、适度眼白、眼缘及高光，不以高光代替视线；动态视频亦依此核查。

只在获准共享范围内制作审片资料。审片交付的字段、命名、版本和共享边界，以最新 `docs/collaboration-protocol.md` 及 `docs/templates/review-package.md` 为准。项目状态、持久化或共享接口是否已实施，按最新系统决策和实际文件核对；不得因模板存在就假设这些接口已建立或自动运行。

### 阶段 06：视频艺术交付的技术整合

以用户确认的关键帧和 Chat 提供的逐镜视频艺术 Prompt 为依据，按 [Google Flow 技术工作流](references/google-flow-workflow.md) 和 [视频提示词交接](references/video-prompt-handoff.md) 核查当前功能，映射输入素材、适配技术格式、说明设置检查项和风险。逐镜保留 Chat 的动作、节拍、运镜、情绪、声音意图及起止状态；不得擅改剧情、角色、动作或构图。按批准成品目标区分最终剪辑时长、逐镜选段及实际生成片段时长/数量；工具设置以当前可用能力为准，约15秒成品不等于单次生成参数或生成次数/费用。核对自然表达和整体剪辑节奏，不改变4.5图片制作规则。

完成的 Flow 输入包只是供用户操作的技术交付，不代表素材已上传或视频已生成。Flow 实际操作、生成、剪辑和发布仍由用户执行，除非未来获得明确扩展授权。

### 阶段 08：成果与技术经验归档

按现有获准文件范围保存准确路径、源版本、执行版本、技术反馈和有复用价值的经验，保留历史成果，不覆盖满意版本或原始素材。正式交付路径及独立版本遵循最新 `docs/collaboration-protocol.md` 和对应模板。项目目录及状态接口按最新系统决策和用户授权核实；模板存在不代表项目目录、持久化状态或自动化接口已经建立，不擅建目录体系。

## 权限、停止与反馈

遵循 R3.6 的三层权限、五个确认节点与授权继承规则。阶段授权需能确定任务范围、创意版本、制作目标/帧职责、允许修正、适用重试边界、文件创建/修改/上传范围及停止条件（仅记录另设资源限制或实际异常）；不得把授权延伸到其他项目或超范围重做。

若批准资料冲突、版本不明、技术要求无法实现、必须改变艺术表达、达到重试边界或另设限制、实际资源异常、可能损坏原图、需要扩大上传、无法实际读取素材或工具权限异常，停止受影响的事项并说明证据与待决定点。其他独立且已授权事项可继续。

## Reference 导航

- 账号与角色知识源：[account-positioning.md](references/account-positioning.md)
- 项目版本与确认状态原则：[episode-brief-and-state.md](references/episode-brief-and-state.md)
- 技术可行性与模式建议：[storyboard-and-mode-selection.md](references/storyboard-and-mode-selection.md)
- 本地选图、母提示词接入、关键帧技术 QA：[reference-selection-and-keyframes.md](references/reference-selection-and-keyframes.md)
- Flow 动态事实及操作边界：[google-flow-workflow.md](references/google-flow-workflow.md)
- Chat 视频 Prompt 到 Flow 技术包：[video-prompt-handoff.md](references/video-prompt-handoff.md)
