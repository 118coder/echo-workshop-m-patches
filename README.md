# 回声工坊：M · 热更新补丁仓库

本仓库专门用于分发 **[回声工坊：M（TRPG-Replay-Generator-M）](https://github.com/118coder/TRPG-Replay-Generator-M)** 的增量热更新补丁，由主仓库在每次发版后 **3 小时内自动编译并推送**。

> **保留策略**：本仓库**仅保留最近 10 次补丁**，超过 10 次的历史补丁 Release 与 Tag 会自动清理。

## 当前状态

- 最新版本：**`0.2.2`**（补丁修订 `r0`）
- 最新摘要：新增媒体立绘虚拟文件夹、智能文件夹一键整理与便携 ZIP 按文件夹分类打包，角色差分选立绘同步支持分组与折叠缩略图选择器；同时收录 macOS 与剪辑台皮肤原生质感重做、更新记录分类栏等宽网格优化、热更新地址与重试修复、一～九期 Rust 内核下沉与 16 个前端控制器全面拆分，以及《AI编码与架构规范》维护文档。
- 完整便携包（回退源）：[MoWorkshop-0.2.2-portable.zip](https://github.com/118coder/TRPG-Replay-Generator-M/releases/download/v0.2.2/MoWorkshop-0.2.2-portable.zip)（110.40 MB）
- 更新清单：[`update-manifest.json`](https://raw.githubusercontent.com/118coder/TRPG-Replay-Generator-M-patches/main/update-manifest.json)
- 最近同步：2027-01-02 17:43 UTC

## 当前保留的补丁（最多 10 个）

| 路径 | 补丁文件 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| `0.2.1-r20` → `0.2.2-r0` | [`MoWorkshop-patch-0.2.1-r20-to-0.2.2-r0.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r20-to-0.2.2-r0/MoWorkshop-patch-0.2.1-r20-to-0.2.2-r0.zip) | 32.66 MB | `26db4b3735ee…` |
| `0.2.1-r19` → `0.2.1-r20` | [`MoWorkshop-patch-0.2.1-r19-to-0.2.1-r20.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r19-to-0.2.1-r20/MoWorkshop-patch-0.2.1-r19-to-0.2.1-r20.zip) | 33.30 MB | `13ecea0f0286…` |
| `0.2.1-r18` → `0.2.1-r19` | [`MoWorkshop-patch-0.2.1-r18-to-0.2.1-r19.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r18-to-0.2.1-r19/MoWorkshop-patch-0.2.1-r18-to-0.2.1-r19.zip) | 33.04 MB | `574d3d574dfa…` |
| `0.2.1-r17` → `0.2.1-r18` | [`MoWorkshop-patch-0.2.1-r17-to-0.2.1-r18.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r17-to-0.2.1-r18/MoWorkshop-patch-0.2.1-r17-to-0.2.1-r18.zip) | 39 KB | `18870e85aac2…` |
| `0.2.1-r16` → `0.2.1-r17` | [`MoWorkshop-patch-0.2.1-r16-to-0.2.1-r17.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r16-to-0.2.1-r17/MoWorkshop-patch-0.2.1-r16-to-0.2.1-r17.zip) | 585 KB | `d328e6d35f27…` |
| `0.2.1-r15` → `0.2.1-r16` | [`MoWorkshop-patch-0.2.1-r15-to-0.2.1-r16.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r15-to-0.2.1-r16/MoWorkshop-patch-0.2.1-r15-to-0.2.1-r16.zip) | 31 KB | `d75d8bd5603d…` |
| `0.2.1-r14` → `0.2.1-r15` | [`MoWorkshop-patch-0.2.1-r14-to-0.2.1-r15.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r14-to-0.2.1-r15/MoWorkshop-patch-0.2.1-r14-to-0.2.1-r15.zip) | 20 KB | `f07194122c0b…` |
| `0.2.1-r13` → `0.2.1-r14` | [`MoWorkshop-patch-0.2.1-r13-to-0.2.1-r14.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r13-to-0.2.1-r14/MoWorkshop-patch-0.2.1-r13-to-0.2.1-r14.zip) | 4 KB | `1b681ef8737c…` |
| `0.2.1-r12` → `0.2.1-r13` | [`MoWorkshop-patch-0.2.1-r12-to-0.2.1-r13.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r12-to-0.2.1-r13/MoWorkshop-patch-0.2.1-r12-to-0.2.1-r13.zip) | 9 KB | `f998253a86d7…` |
| `0.2.1-r11` → `0.2.1-r12` | [`MoWorkshop-patch-0.2.1-r11-to-0.2.1-r12.zip`](https://github.com/118coder/TRPG-Replay-Generator-M-patches/releases/download/patch-0.2.1-r11-to-0.2.1-r12/MoWorkshop-patch-0.2.1-r11-to-0.2.1-r12.zip) | 30.48 MB | `62e9ed48098b…` |

## 使用说明

- 请勿手动下载补丁解压覆盖程序目录。
- 请在软件内打开 **「设置 → 关于 → 检查更新」**，客户端会自动校验本地版本并选择最小更新路径。
- 如果错过太多补丁或完整包更小，软件会自动回退至主仓库下载完整便携包。
