# 松雾 · PINE MIST

ClawHunt #7217 · BB-0594/2730 · 茶叶礼盒材质与光影特写

六个镜头共 60 秒，1920 × 1080，24 fps。相机绕盒一周，依次贴近纸面折边、烫金叶脉和朱红腰封。第五镜盒盖微启，最后拉回礼盒全景。

[10 秒试片](BB-0594/08_preview/PineMist_SH010_10s.mp4) · [六镜联系表](BB-0594/08_preview/PineMist_Contact.jpg) · [分镜表](BB-0594/shotlist.csv) · [交付说明](BB-0594/交付说明.md)

![六个镜头的首帧、中间帧和尾帧](BB-0594/08_preview/PineMist_Contact.jpg)

## 恢复完整工程

仓库提供可编辑镜头、剪辑工程、预览、校验记录和恢复工具。完整音轨、成片、逐镜小样、复核图和 1,440 张 16 位 PNG 随分卷交付。请在 [Releases](https://github.com/wsd465/pine-mist-7217/releases) 中选择 v1.0，并使用该版本的源码包和附件。

1. 解压源码包，保留同一版本的 `restore.py`、`parts.json` 和 `Volumes.sha256`。准备 Python 3.11 或更高版本和至少 45 GB 可用空间。
2. 在 `restore.py` 所在目录打开终端，运行 `python restore.py ./restored`。脚本按清单下载 646 个分片，合并为 19 个 ZIP，逐卷校验后解压。中断后可在相同位置重新运行。
3. 如果已经下载全部分片，可将它们放在同一个目录，保留原文件名，运行 `python restore.py ./restored --parts-dir ./parts`。分片以清单中的顺序拼接，文件编号可能不连续。
4. 完成后运行 `python restore.py --check ./restored/BB-0594`。完整项目含 1,507 个文件，其中 1,506 个文件的摘要记录在 `SHA256SUMS.txt` 中。

## 查看和编辑

使用 Blender 4.5.3 LTS 打开恢复目录中的工程。请保留各子目录的相对位置。

| 用途 | 在 restored/BB-0594 中打开 |
| --- | --- |
| 正式成片 | `07_output/PineMist_60s_1080p24.mp4` |
| 单镜编辑 | `01_project/SH010.blend` 至 `SH060.blend` |
| 场景剪辑 | `05_edit/PineMist_60s.blend` |
| 逐帧图序剪辑 | `05_edit/PineMist_PNG_Master.blend` |
| 音轨与混音 | `06_audio/` |

[本地恢复记录](restore-check.json) · [重渲对比](BB-0594/08_preview/Checks/reproduction.csv) · [媒体核验](BB-0594/08_preview/Checks/media.json) · [权属与使用授权](BB-0594/rights_and_licenses.md) · [素材清单](BB-0594/02_assets/素材清单.csv) · [交付附件](BB-0594/02_assets/交付附件.csv)

公开下载用于本单交付与核验。使用范围见权属与使用授权附件。
