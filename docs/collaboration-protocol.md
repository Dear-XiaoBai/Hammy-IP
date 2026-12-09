# Hammy 系统 B · 正式协作协议

- 版本：v1.0（F1正式批准版；F2/F3实施待补充）
- 日期：2026-12-09
- 依据：用户批准F1交付标准与六种模板草案v0.1；系统B决策v1.0.14的R5第1–4项及R3.6、R4
- 维护方：Chat创作中心；Codex负责技术交付文件的执行与核对
- 状态：用户已批准文件、字段和版本标准；模板运行及Codex核对仍待验证。不构成具体单集、生成、上传或其他操作授权。

## 1. 文件布局与交付责任

项目编号采用R5批准的 YYYY-MM-DD_项目名称；创建时检查唯一性，立项后不因标题或版本改变。镜头使用shot-001等稳定编号，删除或插入时不复用旧编号、不静默改变其他镜头身份，顺序由分镜记录。每集按需建立目录，不创建空项目或虚构样例成果。

| 模板 | 实际交付文件（P为项目编号，NNN为独立版本号） | 负责人 → 接收方 |
| --- | --- | --- |
| [创作交付包](templates/creative-package.md) | episodes/P/creative/creative-package_vNNN.md | Chat → Codex |
| [技术反馈包](templates/technical-feedback.md) | episodes/P/production/technical-feedback_vNNN.md | Codex → Chat |
| [专项审片包](templates/review-package.md) | review-packs/P/review-package_vNNN.md | Codex → Chat |
| [艺术修改指令](templates/art-revision.md) | episodes/P/revisions/revision-XXX_vNNN.md（XXX为稳定修改任务编号，记录目标镜头） | Chat → Codex |
| [视频艺术交付包](templates/video-art-package.md) | episodes/P/creative/video-prompts_vNNN.md | Chat → Codex |
| [最终Flow输入包](templates/flow-package.md) | episodes/P/flow/flow-package_vNNN.md | Codex → 用户（Chat艺术审查） |

创作包可直接容纳故事、分镜、逐镜图片Prompt；需要拆分时使用story_vNNN.md、storyboard_vNNN.md、image-prompts_vNNN.md，并由创作包引用明确批准路径和版本，不重复维护正文。技术方案可独立为technical-plan_vNNN.md并由反馈包引用。正式项目project.md、state.md与审片project.md、shots-index.md依R5保留，具体模板及持久化接口留F3，不预建占位文件。

## 2. 通用字段与批准记录

六份模板均内置通用记录：项目编号及名称、交付日期、实际文件路径与版本、维护方与接收方、内容状态、上游明确路径/版本/相关Git提交SHA、用户确认事项/原意或可追溯出处/日期/适用版本、执行授权（任务与版本、次数/费用/额度、允许自主修正范围、文件创建/修改/上传范围、停止条件）、上一版本和变更摘要、下一步。使用时由交付部门填写，用户无需手填。

内容批准和执行授权分别记录；未授权、未知、无该项分别写清，不能以空白推定许可。技术检查许可不等于生成许可；技术/艺术验收不等于最终采用。严格继承R3.6、R4五个确认节点和异常停止规则。

## 3. 独立版本机制

每类成果、每项修改任务、每张关键帧职责独立从v001递增；已经交付、批准或被引用的版本保留原文件，内容实质修改建立新版本，不覆盖历史满意成果。草稿可在对话内迭代，正式保存后使用独立版本。最新编号不自动成为采用版本；下游只用明确批准的路径与版本，批准状态以真实后续确认及F3状态指针为准，不静默改写历史正文。Git提交SHA引用已存在的上游快照，本次提交SHA在交付成功后报告，不要求文件预知自身commit SHA。上游变更时检查受影响下游与关联镜头，保留其他批准成果；同名、冲突或版本不明时停止受影响任务。

审片图命名沿用R5：review-packs/P/shot-001/shot-001_first_v001.jpg、shot-001_last_v001.jpg、shot-001_ref-01_v001.jpg等，可用PNG；对应本地原件的职责与版本。预览仅在明确获准范围内共享，保持原画幅、不裁切整图、不调色美化，建议JPEG/PNG长边约1440px、单张1–2MB以内（非工具硬上限）；局部高清图须另获准并标明源图及区域；拼图不替代逐图实际查看。高清原件留本地。正式原件保存位置和共享范围由适用授权决定，读取降级及.gitignore例外规则在F3落实。

## 4. 实施边界与后续阶段

本版落实F1六种可复用交付模板、字段、路径和独立版本标准。F2落实具体制作反馈与艺术修改闭环，F3落实项目入口、状态指针、同步、文件归属、受限审片共享机制；G验证真实单集。批准标准不代表实际运行已经验证。Codex安全同步后核对字段、引用、技术可执行性，报告发现的冲突或缺项，不生成图片；Chat复核并经用户认可后F1结项。

不修改原始素材、母提示词、核心知识、Project配置、Excel、Skills或.gitignore，不上传图片，不预建正式单集目录，不提前实施F2/F3状态接口或G。若后续需调整Skills入口指向正式协议，须在获准阶段实施。用户仍以自然语言通知另一部门，不假定自动唤醒或后台同步。

正式依据：[系统B决策记录](system-b-decisions.md)（R3.6、R4、R5）。未来批准的协议修订须保留版本历史。
