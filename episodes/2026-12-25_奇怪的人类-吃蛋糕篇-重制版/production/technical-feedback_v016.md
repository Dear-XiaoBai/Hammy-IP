# EP02 C2修订003制作前技术核查 v016

- 日期：2026-12-30
- 安全同步基准：GitHub `main` `5ff3c26`（本地从`79d45e1`快进）。
- 输入：[creative-package_v006.md](../creative/creative-package_v006.md)、[revision-003_v001.md](../revisions/revision-003_v001.md)、[state.md](../state.md)、[technical-feedback_v015.md](technical-feedback_v015.md)、[review-package_v008.md](../../../review-packs/2026-12-25_奇怪的人类-吃蛋糕篇-重制版/review-package_v008.md)。
- 授权：用户确认revision-003的新举叉分离策略。仅当制作前连续性和动作核查通过，才允许同一C2目标第4次及必要第5次；C1及其余五图不许修改。
- 结果：制作前只读检查发现A/C餐叉轮廓存在明显可见差别，现有图像不足以判定属于透视还是实际餐叉结构变化。按revision-003停止条件，暂停C2/C3链；本轮未用第4次调用、未生成/编辑/上传任何媒体，C2累计仍为三次拒收。

## 只读路径和哈希

重新打开A0/A1、C0/C1四张生产PNG以及01-A、06-A源PNG。路径和哈希如下；均为9:16 PNG并可解码。

| 职责/源 | 路径 | 尺寸 | SHA-256 |
|---|---|---|---|
| A0 | `production/keyframes/v005/shot-018_first_v001.png` | 941×1672 | `83A2F13CFC85396F38C89D9A8566CE7D35FF8D3E95A6DD0B5C347D6B25172525` |
| A1 | `production/keyframes/v005/shot-018_tail_v001.png` | 941×1672 | `E4379B1AB128A1CAE7D3D64F2722FB7FD0BC6333F38A9BB6B147C7C2EAF3B728` |
| C0 | `production/keyframes/v005/shot-020_first_v001.png` | 941×1672 | `097F22EA2881ED48552709E03D57AFB923E7C40A0A51D3D83DE3DF3DF37CC6EA` |
| C1 | `production/keyframes/v005/shot-020_tail_v001.png` | 941×1671 | `84403D181586A1E1F7D9BA53963F4EC6CC16F3F3BF9FBF4ABA4671C572392170` |
| 01-A原基准 | `production/keyframes/v003/shot-001_first_v003.png` | 941×1672 | `F21D09EC2BA02C80E5B4A97576066DA856319EC7616AB504F3BBD416AB834D4A` |
| 06-A原基准 | `production/keyframes/v003/shot-006_first_v003.png` | 941×1672 | `E51D2BE846900217C10A7B3A3603830A2E23C897C9C7A8BBE7325602BDEB5B38` |

在A0/A1高清画面和01-A原基准中，叉柄投影细窄、叉头轮廓较薄；C0/C1和06-A原基准中的叉柄投影更宽、叉头连接处更宽大。以局部放大并列复看后，这一差异在原基准图中已经存在，并非只由本次A0/C0制作引入。A/C机位方向、物距、遮挡和投影不同，足以影响画面大小/轮廓；但本地没有同一餐叉的实物照片、场景模型或可测量三维基准，单凭静帧不能可靠把全部形状差异归为透视，也不能断定是不同实体餐叉。因此“同一把叉”关键连续性无法确认，符合修订003要求的暂停条件。

## 三张C2拒收稿复核

三张本地PNG再次逐张打开并核对SHA，仍与v015一致；只用于分析失败原因，不作新基准：

| 历史稿 | 路径 | SHA-256 | 可见阻塞 |
|---|---|---|---|
| C2 attempt 1 | `production/keyframes/v005/rejected/shot-021_C2/C2_attempt1.png` | `32AD331A37B8592787DD95FF08A7EF64F4165746DD89E1DDDEF36D4173FBF092` | 叉尖伸入顶部草莓簇，接触关系明确。 |
| C2 attempt 2 | `production/keyframes/v005/rejected/shot-021_C2/C2_attempt2.png` | `C48153B7D5C5E21B7F8E65CEAD5B1C0D44577E4A8BB181C963047292832D952B` | 叉齿仍贴近/与顶部莓果及奶油边缘重叠，不能证明空气间隙。 |
| C2 attempt 3 | `production/keyframes/v005/rejected/shot-021_C2/C2_attempt3.png` | `F84E144DF08A47296A987310782988A5CF94037E7E34DF198008ED7B8BECB500` | 叉齿压到右上奶油边缘，仍与蛋糕接触。 |

修订003所提的新策略针对这个重复失败模式有效：将叉整体举到蛋糕侧方的空余空间，叉尖与蛋糕/莓果之间留明显无遮挡空气间隙，而非继续微调贴近蛋糕的叉头位置。从当前C0/C1桌面布局观察，右爪可从左前原叉位沿蛋糕侧方空区抬起；举叉预备位在静态几何上可实现，之后约1.4秒的取食接触路径没有明显静态障碍。但这只能说明动作方案有条件可行，不证明真实动态、速度、道具物理或实际无碰撞；这些需在前置连续性问题解决后再随新帧/视频验证。

## 决定与交接

- 按修订003第2节，现阶段无法可靠判定A/C是否为同一餐叉，因此不执行C2第4次生成/编辑；授权的两次余额没有使用，既有三次失败不重置。
- 六张通过帧、原图、哈希、预览和采用状态保持原样。C3仍被C2依赖锁阻塞，不生成、不计次；不建立review-package_v009，不上传媒体。N-D2/D3旧停止状态不变。
- 请Chat确定跨镜餐叉的最小技术修订范围：明确采用哪一帧/哪种轮廓作为实体基准，以及是否需对既有A/C帧作进一步设计与重新授权，或补充可判定的同一餐叉/空间基准。未经Chat设计与用户确认，不改六帧、不生成C2或C3。
- 本轮仅更新技术反馈和状态文字；没有重置尝试、没有外部平台操作、没有视频、没有额外费用。