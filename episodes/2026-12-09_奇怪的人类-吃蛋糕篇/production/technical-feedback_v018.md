# EP01 技术反馈 v018 · 新版关键帧映射与交付核验

- 日期：2026-12-20
- 状态：本地文件映射、复制、预览及文字一致性核验完成；用户已明确采用新版图像。该记录不等同节点⑤成片验收。
- 核验范围：用户确认以本地EP01最终交付_v002中的A/C/D/E/F PNG为新版来源，B保持原图；不生成或编辑图像/视频。
- 版本依据：creative-package_v005、video-prompts_v003、最终交付_v003；历史creative-package_v004、video-prompts_v002、最终交付_v001/v002保留。

## 正式映射与SHA-256

| 镜头 | 用户确认的本地v002来源 | 本地正式高清原图 | 尺寸 | 字节 | SHA-256 |
| --- | --- | --- | --- | ---: | --- |
| A | `最终交付_v002/A_001/shot-001_first_v005.png` | `production/keyframes/v007/shot-001_first_v007.png` | 942×1670 | 2,142,178 | `8B4A4D8A41FA31C36A978D167F91955F61CFA1D865B3A3A072CD1C4BD262A31B` |
| B | `production/keyframes/v002/shot-002_first_v002.png` | `production/keyframes/v002/shot-002_first_v002.png` | 941×1672 | 2,032,693 | `324A19DEA2BA8A8D63E2BFB4383B9AA8C574AA27F10310B1E902BCABBF5D1136` |
| C | `最终交付_v002/C_003/shot-001_first_v005.png` | `production/keyframes/v007/shot-003_first_v007.png` | 942×1670 | 2,144,029 | `E2AF866D006669CDB731DDF9BBC631A062D34E1EF977CBBCC718E7CC67FBA8BA` |
| D | `最终交付_v002/D_004/shot-004_first_v004.png` | `production/keyframes/v007/shot-004_first_v007.png` | 942×1670 | 2,118,461 | `2E6969A62E0E9C66EEB996FD030711ADF0AFD5B6A54C3488C9B2AFDEBF9720F2` |
| E | `最终交付_v002/E_005/shot-005_E1_first_v003.png` | `production/keyframes/v007/shot-005_E1_first_v007.png` | 942×1670 | 2,129,608 | `EA7110E8A17343C6528C5CDDD214E98EFE2A1FBACA83F4646A82E6CFAF56E52F` |
| F | `最终交付_v002/F_008/shot-008_first_v003_attempt-06.png` | `production/keyframes/v007/shot-008_first_v007.png` | 941×1672 | 2,138,332 | `7636D343D6A93897C246DD02A4EC55C58C3F962307C205AD13C3C6CCC4ED7140` |
A/C/D/E/F PNG分别从用户确认的本地文件按字节复制到v007，未裁切、重编码或重绘；B继续采用现行v002原图。文件名不再沿用被替换的历史版本名。A与C的新版文件像素不同，按用户明确指示分别映射，不去重、不互相替代。六份最终交付_v003 PNG分别与对应本地正式原图SHA-256相同。

## 共享预览核验

A/C/D/E/F各建立一张标准整幅JPEG预览，保持全幅画面并等比例缩放至长边1440px，未裁切、调色或美化。五张预览均实际打开检查，均显示新版画面，未见旧腮红或雀斑，正常鼻色与内耳颜色保留。B沿用已存在的v002预览。预览尺寸、字节和SHA-256见镜头索引及导演说明书；JPG哈希是预览文件自身校验值，不与源PNG哈希等同。

## Prompt、时长与职责

六份`video-prompt.txt`与video-prompts_v003中对应段落逐字一致，按换行符统一后与video-prompts_v002原文逐段相同。只更新输入图片路径、映射及交付元数据，没有修改Prompt正文。故事、三句对白、A–F六镜顺序和时间2.0+1.3+2.2+1.5+4.5+3.5=15.0秒保持不变。

## 共享与待验收边界

仅向GitHub共享五张新版标准审片预览、必要文字资料与本报告；高清PNG、完整最终交付_v003、Prompt TXT副本、视频/音频及工程留本地。没有执行外部视频生成或剪辑。C/E/F动作密度、视线、口型、声音和缺口衔接仍待真实动态与节点⑤成片验收，G1仍25/26。用户已艺术采用静态关键帧，Chat创作中心最终一致性复核仍待进行。
