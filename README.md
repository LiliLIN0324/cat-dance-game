# 咪来舞一下 · 猫咪节奏游戏

一只橘猫在木地板上跳舞的网页节奏游戏，以及配套的视频复刻工作流工具。纯静态站点，无需构建。

在线地址：https://lililin0324.github.io/cat-dance-game/

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 入口页，链接到下面两个应用 |
| `cat-dance.html` | 主游戏：四键节奏，131 秒舞曲 |
| `cat-dance-spritesheet.webp` | 猫咪精灵表，7480×3912，10 列 × 8 行共 80 格 / 71 帧，829 KB |
| `cat-dance-spritesheet-lite.webp` | 同一精灵表的 1/4 缩略版（1870×978，166 KB），先加载它让猫咪立刻出现，高清图就绪后自动替换 |
| `cat-dance-music-full.webm` | 背景音乐 |
| `video-workflow.html` | 节点式视频复刻工作流工具 |
| `cat-preview.webp` | 入口页缩略图（从精灵表第 1 帧裁切） |

## 玩法

- `←` `↓` `↑` `→` 四个方向键跟随节奏踏步
- `Space` 开始 / 重新挑战
- 判定分 Perfect / Great / Good / Miss，结算给出评级、最高连击与准确率
- 需要键盘，手机端无触控键位

## 素材说明

精灵表原为 PNG（7480×3912，28 MB）。在慢速网络下（实测 GitHub Pages 约 10 KB/s）下载要几十分钟，
进游戏后猫咪会长时间不出现。现改为：

- 同分辨率 WebP（quality 65，829 KB，PSNR 40.1 dB，肉眼无差别），帧切分逻辑与画面尺寸完全不变；
- 另存一份 1/4 缩略图（166 KB）先加载，猫咪先以低清出现，高清图下载完再无缝替换。

体积从 28 MB 降到 1 MB 以内，玩法和画质不受影响。

## 部署

GitHub Pages，源为 `main` 分支根目录，推送即发布。`.nojekyll` 用于跳过 Jekyll 处理。
