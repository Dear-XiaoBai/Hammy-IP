# EP02《奇怪的人类：吃蛋糕篇》重制版 · 专项审片包 v006

- 日期：2026-12-29（Asia/Shanghai）
- 范围：正式采用的9张独立图及共享整幅预览的文件完整性核验；不变更艺术内容、采用状态或本地高清源。
- 依据：shots-index.md当前正式采用表、production/keyframes下对应PNG源、GitHub main远端树。
- 发现：6张当前采用JPEG在本地与GitHub字节一致但均无法解码。Git对象为普通完整blob，未使用Git LFS；不是连接器单独显示问题。3张其余预览正常。
- 修复：6张损坏预览保留原文件，按递增版本从对应正式采用PNG生成全幅、长边1440px、JPEG质量95标准预览。未裁切、调色或改动图像内容。所有9张现行预览本地解码成功。
- 远端：对应预览及本说明、索引已提交到GitHub main；提交SHA见完成回报。

| 独立帧 | 本地正式采用PNG | PNG SHA-256 | 当前共享标准预览 | 尺寸 | 字节 |
|---|---|---|---|---:|---:|
| 01-A | `production/keyframes/v003/shot-001_first_v003.png` | `f21d09ec2ba02c80e5b4a97576066da856319ec7616ab504f3bbd416ab834d4a` | `shot-001/shot-001_first_v004.jpg` | 810×1440 | 320349 |
| 02-A | `production/keyframes/v003/shot-002_first_v003.png` | `eb7a5cbb102ac4e2cd61b8ceb62de6aa7e57390454082a2fee258c4219bd789e` | `shot-002/shot-002_first_v004.jpg` | 810×1440 | 289714 |
| 03-A | `production/keyframes/v002/shot-003_first_v002.png` | `7a198520a223a59e4e6be1b55ba082bd57cce9b1ca60f83a0f2bf867c042f101` | `shot-003/shot-003_first_v002.jpg` | 810×1440 | 313430 |
| 04-A | `production/keyframes/v002/shot-004_first_v002.png` | `34d07536468c0e77bf963cd37f61e4ab92fab42192a92585f53dd0eca39a09e6` | `shot-004/shot-004_first_v002.jpg` | 811×1440 | 303193 |
| 04-B | `production/keyframes/v003/shot-004_tail_v003.png` | `ef1952716aa12c49fd0bdcc334aa917e20dba830e14f5d8b28119542b094a165` | `shot-004/shot-004_tail_v004.jpg` | 812×1440 | 281690 |
| 05-A | `production/keyframes/v002/shot-005_first_v002.png` | `d2a8319566ab1a6728a37fe1a5af7017caf49d5087409e011c80222c40657abb` | `shot-005/shot-005_first_v002.jpg` | 811×1440 | 280274 |
| 06-A | `production/keyframes/v003/shot-006_first_v003.png` | `e51d2be846900217c10a7b3a3603830a2e23c897c9c7a8bbe7325602bdeb5b38` | `shot-006/shot-006_first_v004.jpg` | 810×1440 | 284827 |
| 06-B | `production/keyframes/v003/shot-006_tail_v003.png` | `bbb7ab240e957b6df39282602e51aff19cc15744f210efb190b5961b3289ce32` | `shot-006/shot-006_tail_v004.jpg` | 811×1440 | 288324 |
| 08-A | `production/keyframes/v003/shot-008_first_v003.png` | `e00657324b18b1339d4014b8518f28c86d537b6dd913cc64d01ff9c61ab6dadd` | `shot-008/shot-008_first_v004.jpg` | 811×1440 | 300156 |

JPEG decode was verified locally for all nine current previews. The original adopted PNG SHA-256 values match the index. Historical v002/v003 preview files remain unchanged.