## 2026-12-20 EP01新版关键帧采用与审片预览同步（当前）

- 用户明确确认采用本地最终交付_v002中的A/C/D/E/F新版PNG，B保持原正式图片不变；A与C各自使用独立文件，像素差异保留为独立映射。独立本地正式关键帧归档至production/keyframes/v007，旧版本保持不变。
- 建立正式创作映射creative-package_v005及video-prompts_v003；沿用v004与video-prompts_v002的故事、对白、镜头顺序、15秒目标及六段Prompt正文，仅更新图片路径和采用映射。A/C/D/E/F为v007，B仍为v002，共六张独立图片。
- 新建本地最终交付_v003，六份PNG副本逐一与正式本地原件字节一致，六份video-prompt.txt与v003对应正文逐字一致（换行格式差异除外）。完整交付包与高清PNG仅留本地。v001/v002历史目录和原关键帧均未覆盖。
- GitHub共享范围仅为A/C/D/E/F五张新标准整幅JPEG审片预览及必要文字资料；B继续沿用其既有合格预览。全部预览保持原画幅、约1440px长边、无裁切/调色/美化。来源、尺寸、SHA-256及像素映射如下，完整核验见[technical-feedback_v018.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v018.md)及[director-guide_v002.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/director-guide_v002.md)。

| 镜头 | 本地v002实物来源 | 本地正式原图（高清留本地） | 共享审片预览 | 原图尺寸 / 字节 / SHA-256 | 预览尺寸 / 字节 / SHA-256 |
| --- | --- | --- | --- | --- | --- |
| A | `最终交付_v002/A_001/shot-001_first_v005.png` | `production/keyframes/v007/shot-001_first_v007.png` | [shot-001_first_v007.jpg](shot-001/shot-001_first_v007.jpg) | 942×1670 / 2,142,178 / `8B4A4D8A41FA31C36A978D167F91955F61CFA1D865B3A3A072CD1C4BD262A31B` | 812×1440 / 363,561 / `5EF1CF416098F8BC4C7AB2147EC581AF6D71DC582BF0F90C36F9FE72CEF73CDF` |
| B | `production/keyframes/v002/shot-002_first_v002.png` | `production/keyframes/v002/shot-002_first_v002.png` | [shot-002_first_v002.jpg](shot-002/shot-002_first_v002.jpg) | 941×1672 / 2,032,693 / `324A19DEA2BA8A8D63E2BFB4383B9AA8C574AA27F10310B1E902BCABBF5D1136` | 810×1440 / 127,166 / `5903B5DAF9BDB03D06DE6B3F14786B9BD07350CFF15D07FA70453507B4C9F1F8` |
| C | `最终交付_v002/C_003/shot-001_first_v005.png` | `production/keyframes/v007/shot-003_first_v007.png` | [shot-003_first_v007.jpg](shot-003/shot-003_first_v007.jpg) | 942×1670 / 2,144,029 / `E2AF866D006669CDB731DDF9BBC631A062D34E1EF977CBBCC718E7CC67FBA8BA` | 812×1440 / 362,247 / `75502C9EA5F83434D33AE2B65324164E7309D87945B7A98B9A57D09FA93BEDCD` |
| D | `最终交付_v002/D_004/shot-004_first_v004.png` | `production/keyframes/v007/shot-004_first_v007.png` | [shot-004_first_v007.jpg](shot-004/shot-004_first_v007.jpg) | 942×1670 / 2,118,461 / `2E6969A62E0E9C66EEB996FD030711ADF0AFD5B6A54C3488C9B2AFDEBF9720F2` | 812×1440 / 352,140 / `88A252D395DBFB5EB05CAED30E607B0596475616B425068F58D46246EAD71846` |
| E | `最终交付_v002/E_005/shot-005_E1_first_v003.png` | `production/keyframes/v007/shot-005_E1_first_v007.png` | [shot-005_E1_first_v007.jpg](shot-005/shot-005_E1_first_v007.jpg) | 942×1670 / 2,129,608 / `EA7110E8A17343C6528C5CDDD214E98EFE2A1FBACA83F4646A82E6CFAF56E52F` | 812×1440 / 353,582 / `CD90CDCC75287A5EE5765FB9EB927D6E2D142B9CEA612993ACE518DEFF57B3D0` |
| F | `最终交付_v002/F_008/shot-008_first_v003_attempt-06.png` | `production/keyframes/v007/shot-008_first_v007.png` | [shot-008_first_v007.jpg](shot-008/shot-008_first_v007.jpg) | 941×1672 / 2,138,332 / `7636D343D6A93897C246DD02A4EC55C58C3F962307C205AD13C3C6CCC4ED7140` | 810×1440 / 374,294 / `002D4457C93F78E49F27AA2F87B58F0324B296D5E7448424139E6F67542E6852` |
- v002中A/C PNG虽同名且画面近似，SHA-256分别为A `8B4A4D8A…`、C `E2AF866D…`，像素不同，按用户确认保留两个独立正式映射与预览。B原图及既有预览SHA保持不变。
- 节点④内容保持已确认状态，节点⑤实际成片与用户最终采用仍未完成；G1维持25/26。没有生成图片或视频，没有上传高清原图、完整最终交付包、音视频或工程文件。
## 2026-12-14 阶段07共享资料补齐完成（历史预览映射，旧图保留）

- 按系统B v1.0.35、协作协议v1.8第4.9节及用户批准完成核验。A1 v005缺少匹配预览，已从其正式采用高清原件等比例缩小并以JPEG保存标准整幅预览；A/C共用一个预览。B/D/E/F复用以下正确版本的既有合格预览。五张不同的采用帧均有一份预览。
- 本次共享授权仅包括下表五张正式采用必要帧预览及独立共享导演说明书[`director-guide_v001.md`](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/director-guide_v001.md)。未共享本地最终交付目录、高清PNG、失败候选、视频/音频或其他图片；未改.gitignore。

| 镜头/职责 | 正式采用高清原件（EP01相对路径） | 标准整幅预览 | PNG原件尺寸 / 字节 / SHA-256 | JPG预览尺寸 / 字节 / SHA-256 |
| --- | --- | --- | --- | --- |
| A / C · A1起始锚点（同源一次） | `production/keyframes/v005/shot-001_first_v005.png` | [`shot-001/shot-001_first_v005.jpg`](shot-001/shot-001_first_v005.jpg) | 942×1670 / 2,133,204 / `8177A5016CA8DFC6CCA00A97518B471456B1878728CAE3BA1AB578BD3309AF9D` | 812×1440 / 226,984 / `95D4B26E2484B9B02712D8102D53E5381DE6C0C24149F4BA888FAF9689839223` |
| B · B1顾客拍摄锚点 | `production/keyframes/v002/shot-002_first_v002.png` | [`shot-002/shot-002_first_v002.jpg`](shot-002/shot-002_first_v002.jpg) | 941×1672 / 2,032,693 / `324A19DEA2BA8A8D63E2BFB4383B9AA8C574AA27F10310B1E902BCABBF5D1136` | 810×1440 / 127,166 / `5903B5DAF9BDB03D06DE6B3F14786B9BD07350CFF15D07FA70453507B4C9F1F8` |
| D · D1持机首帧 | `production/keyframes/v004/shot-004_first_v004.png` | [`shot-004/shot-004_first_v004.jpg`](shot-004/shot-004_first_v004.jpg) | 942×1670 / 2,053,017 / `98CE2F1202FD80C63792780322BF1FAF945E4617A3C01ADE687490602F800588` | 812×1440 / 248,961 / `748F5021CF0DB5CBE4B7E31D3139B03125111F87B0E351D8518FC7E6E5013612` |
| E · E1看屏首帧 | `production/keyframes/v003/shot-005_E1_first_v003.png` | [`shot-005/shot-005_E1_first_v003.jpg`](shot-005/shot-005_E1_first_v003.jpg) | 942×1670 / 2,063,898 / `775B04DB80F5A5B8D6BF33E33339B7880F8460E134398A00024ED595BB694B57` | 812×1440 / 323,105 / `3C5443F103D366B711B74796FB5AF7BFD27ED771B8FE3161EA870A9505EB3647` |
| F · F1满足表情/缺口基准 | `production/keyframes/v003/shot-008_first_v003_attempt-06.png` | [`shot-008/shot-008_first_v003_attempt-06.jpg`](shot-008/shot-008_first_v003_attempt-06.jpg) | 941×1672 / 2,163,120 / `2DEEE6668058CED4CC4E5C3213111956A99AA88CE0579B9AA6F3A1FDB703F176` | 810×1440 / 268,604 / `49A32D254620E066D4BA1706A741EB8D82830ED10FE5EB193EA91952D071EB56` |

- 预览源版本与项目正式采用帧索引逐项对应；已实际打开检查五张整幅图。新A1预览未裁切、未调色或美化，源PNG保持不变。A1预览SHA为本次新增JPEG文件校验值，其他预览哈希记录对应复用的现有JPEG；PNG与JPEG是不同文件格式，预览不声称与原件字节相同。
- 详细导演阅读版：[director-guide_v001.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/director-guide_v001.md)；本地高清与Prompt交付[v002](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/state.md)留本地。Stage07实际动态、对白口型、声音、剪辑及节点⑤仍待真实作品验证。

## 2026-12-13 本地最终交付_v002说明书升级（最新现行）

- 按协作协议v1.7第4.8节完成本地`最终交付_v002/`：README含六部分导演说明及逐镜时间轴、表演职责、连续性、来源与核验记录。保留v001不变；六图副本与批准video-prompts_v002的六份TXT副本均完成核验。交付文件夹整体.gitignore，不上传。详见EP01[state.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/state.md)。

## 2026-12-13 五张必要关键帧最终采用索引（历史基准；关键帧状态仍现行）

- 节点④已完成：用户正式确认采用[video-prompts_v002.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/video-prompts_v002.md)并进入阶段07自主视频生成剪辑；五张原件不变。实际视频及成片验收⑤待完成。
- 本地最终交付现行为`最终交付_v002/`，README已升级；v001作为历史交付保留。v002六份PNG与六份Prompt TXT通过既有原件/批准正文核验，全目录.gitignore、不上传。完整路径见EP01[state.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/state.md)。

- 用户确认取消C1独立制图、复用A1 v005；正式创作包v004批准，节点③完成。旧C1 v006 attempt-07仍艺术不通过、不采用、停止；累计7次及原专项2/2保留，不重做。
| 镜头 | 正式采用本地原件（相对于 episodes/2026-12-09_奇怪的人类-吃蛋糕篇/） | 职责 | 剪辑时间 |
| --- | --- | --- | --- |
| A / 001 | `production/keyframes/v005/shot-001_first_v005.png` | A1首帧 | 0–2.0秒 |
| B / 002 | `production/keyframes/v002/shot-002_first_v002.png` | B1首帧、顾客连续性 | 2.0–3.3秒 |
| C / 003 | `production/keyframes/v005/shot-001_first_v005.png` | 复用A1为起始输入；C1/C2均为动态表演 | 3.3–5.5秒 |
| D / 004 | `production/keyframes/v004/shot-004_first_v004.png` | D1首帧 | 5.5–7.0秒 |
| E / 005 | `production/keyframes/v003/shot-005_E1_first_v003.png` | E1首帧 | 7.0–11.5秒 |
| F / 008 | `production/keyframes/v003/shot-008_first_v003_attempt-06.png` | F1首帧及唯一蛋糕缺口基准 | 11.5–15.0秒 |

- 以上为正式采用原件；A1 v005高清仅本地，不误用v006旧预览。五图均不新增、不修改、不上传。F1唯一小缺口基准保持。video-prompts_v001已完成Codex只读技术核对，结论及待Chat确认项见[technical-feedback_v017.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v017.md)；实际动态尚未验证。下文是历史记录。

## 2026-12-13 revision-006 F1正式采用索引（最新）

- 用户已正式采用F1 v003 attempt-06；技术与计次证据见[technical-feedback_v015.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v015.md)；审片记录：[review-package_v011.md](review-package_v011.md)。
- 节点③仍未完成：C1艺术不通过、不采用、停止制作。A1 v005、B1 v002、D1 v004、E1 v003保持正式采用。

| 镜头/状态 | 采用状态 | 本地生产原件 | 共享预览 | 计次/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v006 attempt-07艺术不通过、不采用、停止 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-003_first_v006_attempt-07.png` | 既有v008预览，仅作历史记录 | C1待另行解决；本轮不再制作 |
| 008 / F1 | v003 attempt-06正式采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-008_first_v003_attempt-06.png` | `shot-008/shot-008_first_v003_attempt-06.jpg` | 新专项1/2、累计#6，通过即停；缺口基准现已锁定 |

## 2026-12-13 revision-006 F1执行索引（正式采用前快照）

- 执行记录：[technical-feedback_v014.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v014.md)；本轮审片包：[review-package_v010.md](review-package_v010.md)。
- C1 v006 attempt-07：技术通过、艺术不通过、不采用并停止，详见审片包v009。F1历史#1–#5保留，本轮一次技术通过（累计#6、新专项1/2）。
- 用户取消逐张映射前置，选用attempt-03作为干净完整的蛋糕基准；参考职责、局部修改与验收证据见technical-feedback_v014。

| 镜头/状态 | 最新技术状态 | 本地生产原件 | 共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v006 attempt-07技术通过、艺术不通过、不采用；已停止 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-003_first_v006_attempt-07.png` | 既有预览`shot-003/shot-003_first_v006_attempt-07.jpg`（v008） | 不再修正；如需重开须另行设计和授权 |
| 008 / F1 | v003 attempt-06技术通过；历史累计#6、新专项1/2 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-008_first_v003_attempt-06.png` | `shot-008/shot-008_first_v003_attempt-06.jpg` | 本表为采用前快照；现已正式采用 |

## 2026-12-11 revision-006 v001 授权记录（执行前状态快照）

- 用户在续接对话中对Chat明确提出的revision-006修改与制作授权回复「确认」。[正式修改指令](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/revisions/revision-006_v001.md) 已提交并读回核验（b37f5af3e561bcb717845e43d43ad5870dd20f1b）。当前阶段05，Codex待执行；并非已完成修改或采用。
- C1：以v005 attempt-06为底，B05思索神情及官方整脸/必要结构参考，整体协调眉眼口鼻、自然闭嘴并聚焦蛋糕，保留低叉、完整蛋糕、手机及其他合格内容；只授权原专项剩余1次Image 2（历史#7）。
- F1：历史5次保留；须实际核对用户认可的图2对应底图。优先评估非生成式局部蛋糕实体缺口重建，按C20调整为细窄自然闭眼弧、保留其余神情；新专项最多2次实际图像修改（非生成式/生成式均计入专项）。不安全、版本不明或到边界未通过即停，不追加。F1技术通过且实际采用前，缺口连续性不视为锁定。
- A1 v005、B1 v002、D1 v004、E1 v003四张正式采用不变；C1/F1两张不采用旧候选，待新技术反馈、Chat实际艺术验收及用户采用。六镜、15秒、三句对白及A2/C2/E2/E3/E4/F2动态职责不变。
- 仅允许上述修改、独立版本保存、技术通过的整幅审片预览及必要文字记录共享；高清/失败候选留本地。不恢复历史授权、不改核心规则或其他帧、不操作外部视频平台。Codex执行后提交读回并交Chat/用户复验；节点③尚未全部完成，④⑤未完成，G1未结项。

## 2026-12-11 revision-005 艺术复验（现行）

- 据用户转交Codex报告（main 174a9ee6f96a80c724e632b9981276f45c2bc795、technical-feedback_v011、review-package_v007），Chat实际查看用户上传四张图：图1对应C1 v005闭嘴候选；图2–4为F1三张失败候选，具体本地尝试编号须Codex按内容核对，不凭上传顺序推定。用户明确「图1表情很奇怪」「图2~图4,表情可以，但是眼睛眯成一条，太粗了」。C1技术通过记录保留、艺术不通过；F1技术及艺术未通过、用户认可整体满足情绪但否决眼形。两者均不采用。A1/B1/D1/E1四图采用不变。
- C1原件production/keyframes/v005/shot-003_first_v005_attempt-06.png，历史#6、新专项1/2，技术通过已停；剩余1次不自动执行新增艺术调整。观察：嘴巴已自然闭合，但眼球明显向下、上缘眼白与眉眼嘴组合使神情偏倦/不安，须整体协调，不应只修嘴。拟以v005为底，参考实际已看B05_H22-01专注图的轻微思索及标准整脸，眉眼口鼻共同调整，保留低叉、蛋糕、手机等；拟仅使用原专项剩余1次，历史#7，须用户明确批准。
- F1本地production/keyframes/v002/shot-008_first_v002_attempt-03/04/05.png，历史5/5停止。三图粗厚有高光的黑弧眼不符合轻柔满足；实际已查看C20_H23-02_安静满足候选.png，细窄弧形闭眼线可作局部形态参考（该图嘴为张开笑、索引文字与实际口型有差异，本次不改索引、不照搬嘴型或场景）。拟用经Codex实际核对的用户图2对应底图，保留构图、其余表情、持叉、手机及背景顾客；优先评估非生成式局部重建可辨小口缺失的奶油与蛋糕实体轮廓，再局部调整双眼为C20式细窄自然闭眼弧，避免残留厚黑亮面；若不能安全执行则停。拟新专项最多2次图像修改尝试，保留历史5次，具体授权待确认，不以非生成式方式规避边界。
- 当前为阶段05，四张采用、两张未通过。用户「可以」系同意整理修订文本，不据此推定F1重开或C1新艺术执行授权。revision-006尚未正式批准或交付；本次仅登记实际反馈及待确认方案，不生成、编辑、上传，不修改长期规则。六镜、15秒、三句对白、E3/E4/F2动态职责及最终通用视频Prompt交付不变。

# 2026-12-11 revision-005 执行索引（最新）

- 执行记录：[EP01 technical-feedback_v011.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v011.md)；审片包：[review-package_v007.md](review-package_v007.md)。GitHub基线 `b34cd7f4d129b2c4a85fef74a35d6132fd06b779`。
- 四张已采用图：A1 v005、B1 v002、D1 v004、E1 v003，均未改。只执行获准的C1/F1。C1技术通过待艺术复验；F1累计5次未通过并停止。

| 镜头/状态 | 最新技术状态 | 本地生产原件 | 共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v005本轮#6（新专项第1次）技术通过，待艺术复验/用户采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v005/shot-003_first_v005_attempt-06.png` | `shot-003/shot-003_first_v005.jpg` | 闭嘴、轻歪头、向下看蛋糕、低叉；视频承担开口对白与拿手机动作 |
| 008 / F1 | 历史#1/#2 + 本轮#3/#4/#5，累计5次仍未通过，达到3＋2上限停止 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v002/shot-008_first_v002_attempt-03.png`；`episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v002/shot-008_first_v002_attempt-04.png`；`episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v002/shot-008_first_v002_attempt-05.png`（仅本地） | 无，失败候选不共享 | 三次均未形成清楚的唯一蛋糕实体缺口；依赖缺口的F/E连续性未锁定，重开须新评估及用户授权 |

E3、E4、F2未制作；动态表演职责及四张已采用图不变。F1通过前不将其缺口作为视频连续性基准。节点③未完成。

## 2026-12-11 六张必要关键帧方案已批准（现行）

- 用户对Chat明确提出的帧职责调整、B1/D1/E1采用及C1/F1制作授权回复「恩，你继续」。正式批准创作包[ v003 ](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/creative-package_v003.md)（d0e26a0eebde2d95ba8d1a4902165c1b491e2aaf）及revision-005 v001（137b4b2c2687f08120b002246197d855c58886cf）；六镜、12艺术状态、三句对白及15秒不变。
- 正式采用A1 v005（原采用不变）、B1 v002（复用首轮first）、D1 v004、E1 v003；Chat实际复看B1/D1/E1预览，用户整体确认采用。不重做四张。原件相对本集目录：production/keyframes/v005/shot-001_first_v005.png、production/keyframes/v002/shot-002_first_v002.png、production/keyframes/v004/shot-004_first_v004.png、production/keyframes/v003/shot-005_E1_first_v003.png。
- 仅C1/F1新增制作：C1自然闭嘴、轻歪头、看蛋糕、低叉，历史5次保留，新专项最多2次；F1建立双层空间、同一坐姿顾客和唯一一口小缺口，按3＋2及历史计次纪律执行，前置A1/B1/D1/E1及完整蛋糕/道具关系核对通过才解锁。E4独立帧锁经批准改为F1缺口基准；E4动态结束匹配F1，不默认补E3/E4/F2；A2/C2/E2/E3/E4/F2全部仍为动态表演职责。C1/F1详细艺术Prompt、依赖、验收及授权见revision-005 v001。
- 只授权上述两目标的内置Image 2制作与技术通过整幅审片预览共享；旧授权不恢复、历史图不删、未认可E3/E4不用作正式输入。E段4.5秒动作密度及缺口匹配尚未实测，实际失败后再按需设计辅助帧或衔接方案并获批准，不预先生产。
- 当前阶段05，Codex待执行；节点③四帧采用、两帧待制作及最终采用，整集尚未完成；④⑤未完成。下一步完成C1/F1并审片，之后进入06通用逐镜视频Prompt设计与最终交付；不绑定平台、不研究参数，不授权外部视频操作、上传、剪辑或发布。

## 2026-12-11 revision-004 艺术复验及用户反馈（最新现行）

- 用户上传四图并转交technical-feedback_v010与审片包v006执行报告（基线main 2172ca074178c02f912e8b6c02c68a2e2b9c29c7）。Chat实看四图及两张GitHub通过预览；本轮图1=C1 #4、图2=C1 #5、图3=D1 v004、图4=E3 v004。
- 用户明确反馈「只有图3满意，图4的话，毛发深浅有问题」。D1 v004技术通过且共同艺术认可，保留不改；最终采用指针待明确确认。C1两图均未通过，历史5/5停止。E3 v004技术通过，但用户不满意毛发深浅，艺术未通过，不采用；保留满意眼睛、表情及叉尖间隙。Chat复看图3、图4及旧attempt-04后，发现E3画面左侧额头、脸颊及手臂的橙色毛发局部深浅/纹理统一性欠佳，属艺术连续性问题，未确定为本次编辑新增的偏差。
- E3历史6次、新专项轮1/2，技术通过已停止，剩余次数不自动用于新增毛色艺术修改。拟先评估以现有E3 v004为底图的局部毛色校正（优先非生成式、保护表情及道具），参考A1 v005与D1/E1同场景自然光照，具体区域及方案待用户确认后另行授权。C1自然闭嘴起始、视频承担开口表演的提议仍待用户确认，不改变原批准分镜或启动新轮。
- A1 v005、B1、E1 v003保留；E4不改，F1/F2锁定；节点③未完成。此次仅登记真实反馈，不改历史记录、正式艺术表达、素材、生成授权或尝试次数，不生成、不编辑、不上传。

## 2026-12-11 revision-004 执行索引（最新）

- 执行记录：[EP01 technical-feedback_v010.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v010.md)；本次审片包：[review-package_v006.md](review-package_v006.md)。依revision-004 v001执行；预览只包含技术通过图。

| 镜头/状态 | 最新技术状态 | 本地生产原件 | 共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v004尝试#4、#5未通过，累计5/5停止；无可共享图、未采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v004/shot-003_first_v004_attempt-04.png`；`episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v004/shot-003_first_v004_attempt-05.png`（本地失败候选；v003历史保留） | 无 | 第4次眼白过量；第5次嘴部仍偏小、悬空。重开须新授权 |
| 004 / D1 | v004第4次技术通过，累计4/5；待艺术复验、未采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v004/shot-004_first_v004.png` | `shot-004/shot-004_first_v004.jpg` | 明确看手机，接E1 v003；真实动态视线未测 |
| 005 / E1 | v003保持技术/艺术通过，不修改、未设最终采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-005_E1_first_v003.png` | `shot-005/shot-005_E1_first_v003.jpg`（历史） | E3机位及连续性前置保持 |
| 005 / E3 ref-01 | 新专项轮第1次（历史#6）技术通过；待艺术复验、未采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v004/shot-005_ref-01_first_v004.png` | `shot-005/shot-005_ref-01_first_v004.jpg` | 图4 attempt-04为唯一底图；叉尖已离开奶油。旧5次保留，新轮因通过即停；E4仍不变 |
| 005 / E4 | 不变 | `production/keyframes/v002/shot-005_last_v002.png` | 历史预览 | 不在本次授权内 |
| 008 / F1、F2 | 继续锁定，未制作 | 无 | 无 | E4缺口基准等后续决定 |

## 2026-12-11 revision-004 v001 已批准（最新现行）

- 用户对Chat的revision-004修改方案及制作授权明确回复「确认」。正式指令已归档，提交c6a42e3501a4f1d269b6bda79490cf1202dc7422；阶段05待Codex执行。
- C1 v003（图1）修表情及视线、D1 v003（图2）仅修正看手机的眼球；各历史3/5，实质切换策略后最多再2次。E3仅以attempt-04（图4）为初始底图，保护满意眼睛与表情，仅调整持叉使叉尖离开完整蛋糕，开启新专项最多2次（历史#6/#7），原5次保留；attempt-05不采用。执行范围、精确源路径及验收见revision-004 v001。
- E1 v003（图3）艺术及技术通过，保留不改，最终采用待明确确认；A1 v005正式采用、B1保留；E4候选不改，F1/F2锁定。按批准前置依赖执行并核对D1/E1连续性，E1及关联前置合格后才执行E3。
- 仅授权Codex内置Image 2在上述范围内制作、自主技术修正及技术通过整幅预览共享；遵守指令的次数、停止条件、版本保护及上传范围。不得修改核心规范、原图或未授权镜头；不授权视频、Flow、剪辑、发布或额外付费。15秒创作包v002不变，节点③④⑤未完成。
- 下一步：Codex安全同步最新main并按revision-004 v001执行，提交独立技术反馈及获准预览供Chat与用户复验。旧授权不恢复；未实际生成新图。

## 2026-12-11 五图身份核对及艺术复验（最新现行）

- 依据用户2026-12-11转交Codex五图顺序核对报告（同步基线8f2af39ecc4d2bda776b46fae47f19fefb1a93c7），已按用户上传顺序逐张视觉对应本地PNG、尝试记录与technical-feedback_v009；WebP核对包SHA-256与其README一致，但不声称WebP与PNG字节相同。Chat实际查看用户上传五图，依此前用户反馈及视觉规范v1.2完成艺术复验。
- 对应本集production/keyframes/v003/：图1 C1 shot-003_first_v003.png（累计3/5，技术通过、艺术不通过：表情及视线）；图2 D1 shot-004_first_v003.png（累计3/5，技术通过、艺术不通过：看手机视线不足）；图3 E1 shot-005_E1_first_v003.png（累计2/5，技术及艺术通过，保留不改，最终采用待明确确认）；图4 E3 shot-005_ref-01_first_v003_attempt-04.png（累计第4次，旧技术未通过，艺术认可眼睛与表情，保留候选）；图5 E3 shot-005_ref-01_first_v003_attempt-05.png（累计第5次，技术及艺术不通过，不作采用候选，保留历史）。图4/5均非E4。
- E3历史累计5/5仍停止。图4适度眼白获艺术认可，不将正常眼白视为必须清除的缺陷；旧技术记录保留，实际眼睑异常与自然眼白须按v1.2区分。图4叉尖间隙仍需技术解决，不能直接采用。E4候选不变，F1/F2锁定，A1 v005采用及B1保留不变，节点③未完成。
- 待用户批准的新方案：C1保留构图及道具，调整眉眼、自然微张嘴与下视蛋糕的统一表演；D1只修正双眼聚焦手机与适度眼白，参考E1的自然神态；E3拟以第4次候选为底图，保留满意眼睛与表情，只修正持叉位置使叉尖与完整蛋糕有可辨空气间隙，优先评估可隔离编辑范围的技术路径。第5次候选不再作为修正目标。C1/D1如恢复须明确授权且保留累计3/5，实质切换策略才可继续；E3须明确批准新的有限轮次，历史5次不重置。暂未正式交付revision-004或授权生成、编辑、上传；不修改E1/E4、官方素材、核心知识、故事与时长。

## 2026-12-10 恢复制作执行结果（最新现行）

- revision-003 v001执行完成：C1/D1/E1技术通过，E3累计5次仍未通过并停止。Chat与用户待审包v005中的三张预览；E3没有共享图，且未采用任何新关键帧。A1 v005连续性基准不变，节点③仍未完成。
- C1 v003原件：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-003_first_v003.png；预览shot-003/shot-003_first_v003.jpg。
- D1 v003原件：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-004_first_v003.png；预览shot-004/shot-004_first_v003.jpg。
- E1 v003原件：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-005_E1_first_v003.png；预览shot-005/shot-005_E1_first_v003.jpg。
- E3 attempt-04/attempt-05高清PNG仅本地。第5次改以attempt-04作局部修正底图，眼缘弧带明显减轻但叉尖仍触碰蛋糕奶油；5/5上限已到，不再生成、不共享。详情见technical-feedback_v009.md。

# 《奇怪的人类：吃蛋糕篇》· 镜头与图片索引

- 项目编号：2026-12-09_奇怪的人类-吃蛋糕篇
- 文件路径：review-packs/2026-12-09_奇怪的人类-吃蛋糕篇/shots-index.md
- 最近更新时间：2026-12-10
- 更新方：Codex（revision-003 v001执行交接）；A1 v005由Chat与用户通过并采用
- 依据：创作包v002、technical-feedback_v004–v009、revision-001/002/003；A1历次艺术确认及技术复核记录。

## 2026-12-10 恢复制作授权（最新现行）

- 用户批准C1/D1/E1/E3四目标修正及技术通过预览共享，按revision-003 v001执行，历史累计分别2/2/1/3，不重置；A1 v005采用不变，B1保留，E4待连续性/缺口核对，F1/F2仍锁定。新结果尚未生成，整集节点③未完成。详见EP01 state.md。

## A1采用状态（2026-12-10，v005正式采用）

- 用户确认小鼠与用户均通过v005艺术验收；Codex最终技术复核v008通过，未发现影响后续视频制作的实质问题。正式采用A1 v005作为关键帧及EP01本集连续性参考基准。
- 本地原件：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v005/shot-001_first_v005.png（942×1670 PNG，2,133,204字节）；本次没有新建或上传预览。技术依据：[technical-feedback_v008.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v008.md)。
- v006艺术不通过，继续作为历史候选、不作参考基准；v002–v004历史保留。A1历史累计7次；其余镜头仍暂停，整集节点③未完成。纯黑光泽眼球的单独眼动较细微，后续动态需由眼动及随后头部转向自然表达，动态尚未实测。

## A1艺术审阅（2026-12-10，历史版本疑点已解决）

- 用户上传图1艺术认可、图2否决；Chat实际查看两图，认同图1艺术通过、图2不通过。GitHub v006 JPEG视觉对应图2，故满意图1的准确本地版本待Codex只读核对；不设采用指针，不新增生成或上传。详见EP01 state.md最新记录。

## A1技术交接（2026-12-10，v006技术通过记录；历史）

- 用户新授权的眼睑局部修正轮已执行2/2次，技术通过即停止。v005失败（眼球变小），v006的眼睑异常明显减轻，双眼外观、下视与期待表演保留；详细证据及非目标细节重绘限制见technical-feedback_v007.md。
- 本地高清：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-001_first_v006.png；仅共享获准的整幅预览：shot-001/shot-001_first_v006.jpg（812×1440）。v005与v006 PNG不上传。
- A1历史累计调用5次＋本轮2次＝7次；本轮上限用尽且通过即停。整图尚未获共同艺术验收或采用。EP01仍暂停，其它镜头依赖锁保持。

## A1 v004专项艺术复核记录（历史，2026-12-10）

- Chat已实际查看用户上传的v004全图及箭头标注图；用户认可眼球局部，指出眼皮异常。艺术未通过：上眼睑外侧隆起的重复绒毛弧褶、眼球上方浅色弧带需分开判断；保留改善的眼球质感及下视。未采用整图，未获得新轮授权；详见EP01 state.md最新艺术复核。

- A1旧v002已被用户列为艺术验收不通过，不再作为身份基准；保留全部历史文件。v003为此前技术通过候选但未获身份基准认可。局部参考接入后的v004第5次验证未通过，仅本地保留；没有新增共享预览。
- A1专项调用累计：历史#1/#2；#3因嘴型漂移未通过，#4通过；本次Image 2为#5，双眼仍有双眼皮感，达到当前上限后停止。不得执行#6。
- C1/D1/E1/E3艺术验收不通过，等待A1认可及后续艺术交接；B1保留；E4仅候选，缺口基准未确认。F1/F2继续依赖锁定。未共享其它新图。

## 范围和依据
- 正式项目入口、共享状态：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/project.md、state.md
- 当前批准分镜及图片艺术Prompt：episodes/2026-12-09_奇怪的人类-吃蛋糕篇/creative/creative-package_v002.md v002；第一轮v001资料保留为历史记录。
- 审片入口/包：project.md、review-package_v001.md
- 更新原因：阶段04共执行12次生成；只索引6张通过技术验收并获准共享的预览。失败候选保持本地，不覆盖历史。所有镜头的执行及未解决项见技术反馈v002。

## 第一轮逐镜概况（历史记录；不覆盖第二轮状态）

### shot-001 · 准备吃蛋糕
- 当前镜头状态：有一张技术通过候选，等待Chat艺术验收/用户采用。
- 连续性：连接shot-002的右向视线。
- 候选：production/keyframes/v001/shot-001_first_v001.png；无已采用图。
- 预览：shot-001/shot-001_first_v001.jpg。手机在桌、叉停在完整蛋糕上方。
- 下一步：Chat艺术验收。

### shot-002 · 奇怪的人类
- 当前镜头状态：first/last两张技术通过候选，等待Chat艺术验收/用户采用。
- 连续性：同一顾客、同一服饰及相邻桌；由坐着侧拍到站起俯拍。
- 候选：production/keyframes/v001/shot-002_first_v001.png；shot-002_last_v001.png。
- 预览：shot-002/shot-002_first_v001.jpg；shot-002_last_v001.jpg。
- 下一步：Chat确认顾客、空间及动作是否满足艺术意图。

### shot-003 · Hammy的疑惑
- 当前镜头状态：技术通过候选待Chat艺术验收/用户采用。
- 连续性：右向视线承接shot-002；蛋糕仍完整。
- 候选：production/keyframes/v001/shot-003_first_v001.png；无已采用图。
- 预览：shot-003/shot-003_first_v001.jpg。嘴部略带笑意，交Chat判断表演语气。
- 下一步：Chat艺术验收。

### shot-004 · 认真模仿人类
- 当前镜头状态：技术未通过；无共享预览，last帧未生成。
- 候选：production/keyframes/v001/shot-004_first_v001.png。
- 证据/问题：眉头明显内压，情绪偏愤怒，不准确表达批准的认真模仿。额度已用尽。
- 下一步：Chat设计/用户确认如需艺术调整；任何生成需新授权。

### shot-005 · 努力抵挡蛋糕的诱惑
- 当前镜头状态：技术通过候选待Chat艺术验收/用户采用。
- 连续性：手机仍在手、蛋糕完整，承接shot-004模仿拍摄。
- 候选：production/keyframes/v001/shot-005_first_v001.png；无已采用图。
- 预览：shot-005/shot-005_first_v001.jpg。眼线落向蛋糕，手机不遮脸。
- 下一步：Chat艺术验收。

### shot-006 · 哎呀，不拍啦！
- 当前镜头状态：first技术通过；last不通过，缺少可辨一口缺口。
- 候选：production/keyframes/v001/shot-006_first_v001.png；shot-006_last_v001.png。
- 预览：仅shot-006/shot-006_first_v001.jpg。last原件留本地，不共享。
- 下一步：Chat/用户决定后续艺术修订及新增授权。

### shot-007 · 幸福的小仓鼠
- 当前镜头状态：技术未通过；两次候选均未清晰延续蛋糕缺口，双脚/坐姿可见。
- 候选：production/keyframes/v001/shot-007_first_v001.png、shot-007_first_v002.png（后者为一次人工修正尝试）。
- 预览：无。
- 下一步：需Chat设计并由用户决定是否调整；新一轮制作须重新授权。

### shot-008 · 他的蛋糕……不香吗？
- 当前镜头状态：两张内部构图连续，但不通过跨镜食物状态验收；缺口大于shot-006/007规划状态。
- 候选：production/keyframes/v001/shot-008_first_v001.png；shot-008_last_v001.png。
- 预览：无。
- 下一步：Chat/用户判断是否需要艺术细化；无新授权不得重新生成。

## 逐图及艺术/用户状态

- 六张已共享预览的本地原件、尺寸、格式、技术证据、共享文件路径及授权均列在技术反馈v002。
- Chat艺术验收：待Chat逐图实际读取；本索引不代替艺术判断。
- 用户采用：目前无任何关键帧被用户明确采用；节点③待确认。
- 原始全分辨率PNG均留本地；GitHub只含六张通过的JPEG预览和必要文字索引。

## 第二轮逐镜状态（v002历史记录；当前艺术状态以最新A1专项记录为准）

执行依据：creative-package_v002.md、technical-feedback_v003.md、revisions/revision-001_v001.md；具体尝试、可见证据、依赖及高清原件规格见episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v004.md与本目录review-package_v002.md。以下预览仅代表技术通过，不替代Chat艺术验收或用户最终采用；其后艺术反馈及A1专项状态以本索引最新记录、审片包v003和technical-feedback_v005为准。

| 镜头/状态 | 当前技术状态 | 本地生产原件 | 已共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 001 / A1 | v005正式采用为A1关键帧及本集连续性基准；v006艺术不通过；其它历史保留 | production/keyframes/v005/shot-001_first_v005.png（本地正式采用）；v002–v004、v006历史保留 | v003及v006历史预览；v005未上传 | A1累计7次；其它镜头暂停；节点③未完成 |
| 002 / B1 | 直接复用首轮first，技术核对通过 | `production/keyframes/v002/shot-002_first_v002.png`（原件复制；v001保留） | `shot-002/shot-002_first_v002.jpg` | F1同一顾客/桌位基准；Chat艺术验收/用户采用待确认 |
| 003 / C1 | v003技术通过，待Chat与用户艺术复验；未采用 | `production/keyframes/v003/shot-003_first_v003.png`（v002保留） | `shot-003/shot-003_first_v003.jpg` | 自然低头看完整蛋糕；C2由视频承担 |
| 004 / D1 | v003技术通过，待Chat与用户艺术复验；未采用 | `production/keyframes/v003/shot-004_first_v003.png`（v002保留） | `shot-004/shot-004_first_v003.jpg` | 专注看手机；E1承接看屏 |
| 005 / E1 | v003技术通过，待Chat与用户艺术复验；未采用 | `production/keyframes/v003/shot-005_E1_first_v003.png`（v002保留） | `shot-005/shot-005_E1_first_v003.jpg` | E3依赖已执行但未通过，连续性需待后续确认 |
| 005 / E3 | v003技术未通过，累计5/5后停止；未采用 | `production/keyframes/v003/shot-005_ref-01_first_v003_attempt-04.png`、`shot-005_ref-01_first_v003_attempt-05.png`（仅本地；v002保留） | 无（失败候选不共享） | 叉尖仍触碰奶油；新授权及连续性复核前不继续 |
| 005 / E4 | v002技术通过；用户仅保留为候选参考，尚未采用/确认缺口基准 | `production/keyframes/v002/shot-005_last_v002.png` | `shot-005/shot-005_last_v002.jpg` | 缺口待Chat及用户视觉确认；此前不解锁F1 |
| 008 / F1 | 未制作；依赖锁定 | 无 | 无 | E4缺口视觉确认+B1顾客基准通过后再制作 |
| 008 / F2 | 未制作；依赖锁定 | 无 | 无 | F1技术通过后再制作 |

第二轮其余A2/C2/E2状态继续作为动态表演职责，不新增静帧。第二轮尝试记录为Image 2共11次；B1直接复用无生成。节点③未通过，无用户最终采用图。
## 2026-12-11 revision-006 执行索引（历史快照）

- 执行记录：[EP01 technical-feedback_v012.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v012.md)；本次审片包：[review-package_v008.md](review-package_v008.md)。基线GitHub `main`：`9591d4dd6e527afc42baedfd3909c0b47fa95804`。
- A1 v005、B1 v002、D1 v004、E1 v003四张采用图未改。只执行revision-006授权的C1单次修改；F1因用户审阅图2与本地候选无法唯一映射而停止，未使用新专项额度。

| 镜头/状态 | 最新技术状态 | 本地生产原件 | 共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v006 attempt-07；历史累计#7、专项2/2，技术通过，待艺术复验/用户采用 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-003_first_v006_attempt-07.png` | `shot-003/shot-003_first_v006_attempt-07.jpg` | 轻微思索、闭嘴、双眼看向蛋糕；低叉/完整蛋糕/手机连续 |
| 008 / F1 | revision-006新专项未启动；历史#1–#5保留 | 本地候选attempt-03、attempt-04、attempt-05（均未改） | 无 | 归档未唯一指定图2来源；Chat提供准确attempt编号/路径或图2后再核对。小缺口连续性未锁定 |

阶段05继续。未制作其他帧、视频、剪辑或外部平台操作。
## 2026-12-13 revision-006 艺术复验索引（前置条件调整前快照）

- 记录：[technical-feedback_v013.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v013.md)；[审片状态包v009](review-package_v009.md)。
- C1 v006 attempt-07：技术通过、艺术不通过，不采用；本轮停止。保留历史原件和v008技术预览记录。
- F1：已确认候选范围为本地attempt-03/04/05；用户允许三者任选适合作底图。审阅图附件当前不可读，逐张映射待完成，F1新专项未使用（0/2）。

| 状态 | 当前结论 | 原件/预览 | 下一步 |
| --- | --- | --- | --- |
| C1 / shot-003 | v006 attempt-07艺术不通过，停止，不采用 | 原件保留：`episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-003_first_v006_attempt-07.png`；既有技术预览：`shot-003/shot-003_first_v006_attempt-07.jpg` | 无进一步修改 |
| F1 / shot-008 | revision-006新专项0/2；未修改 | 本地候选attempt-03/04/05 | 获取三张审阅图后，先逐张映射，再从三者中选底图 |
## 2026-12-13 revision-006 F1执行索引（历史重复记录）

- 执行记录：[technical-feedback_v014.md](../../episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/technical-feedback_v014.md)；本轮审片包：[review-package_v010.md](review-package_v010.md)。
- C1 v006 attempt-07：艺术不通过、不采用并停止，详见审片包v009。F1历史#1–#5保留，本轮一次技术通过（累计#6、新专项1/2）。
- 本次用户取消逐张映射前置，选用attempt-03作为干净完整的蛋糕基准；参考职责、局部修改与验收证据见v014。

| 镜头/状态 | 最新技术状态 | 本地生产原件 | 共享预览 | 依赖/待办 |
| --- | --- | --- | --- | --- |
| 003 / C1 | v006 attempt-07技术通过、艺术不通过、不采用；已停止 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v006/shot-003_first_v006_attempt-07.png` | 既有预览`shot-003/shot-003_first_v006_attempt-07.jpg`（v008） | 不再修正；如需重开须另行设计和授权 |
| 008 / F1 | v003 attempt-06技术通过；历史累计#6、新专项1/2 | `episodes/2026-12-09_奇怪的人类-吃蛋糕篇/production/keyframes/v003/shot-008_first_v003_attempt-06.png` | `shot-008/shot-008_first_v003_attempt-06.jpg` | 待Chat/用户艺术复验及采用；缺口连续性在采用前未锁定 |
