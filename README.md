# cn-greeting-card 中文 3D 贺卡

想把一张画和一句祝福寄给朋友，可以做成一张会反光的 3D 贺卡。收件人用浏览器打开你发来的 HTML，点一下展开卡片，读里面的西文花体标题和中文祝福；左右拖动还能翻到背面。

1. 进入[在线编辑器](https://tully-l.github.io/cn-greeting-card/editor.html)，写上祝福和署名，选一张内置封面或上传自己的画。
2. 点「打开看内页」，检查换行和字体，再点「下载这张卡」。得到的单个 HTML 文件可以离线打开，也可以直接发给朋友。
3. 想先当收件人试一张？在[示例展厅](https://tully-l.github.io/cn-greeting-card/)挑一张卡打开。要在本地使用编辑器，在仓库根目录运行 `python3 -m http.server 8000 --directory docs`，再访问 `http://localhost:8000/editor.html`。

![编辑器实际运行画面，左侧填写祝福和署名，右侧展开圣诞贺卡查看排版](docs/images/editor-inside.png)

> 基于 [annnguyentt/interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill)（MIT，作者 Ann Nguyen）二次开发。

## 这一版改了什么

- **中文不再是系统黑体**：贺卡里有中文时，自动用霞鹜新致宋（默认）或霞鹜文楷，只按卡片实际用到的字子集化后嵌进页面，一张卡通常只多几十 KB。
- **西文花体可选**：`"script"` 可选 `pinyon`（英式铜版体，默认）、`greatvibes`、`parisienne`（法式）、`italianno`、`caveat`（原版手写体）。4 种花体对比见 [docs/font-compare.png](docs/font-compare.png)。
- **在线编辑器**（docs/editor.html）：改花体标题/中文祝福/署名，选金箔色、纸张色、墨水色、花体字体，换内置插画或上传自己的图片（只在浏览器里处理），开关飘雪/爱心/闪光/萤火，一键下载离线 HTML。编辑器内置常用 3755 字的霞鹜新致宋子集（641 KB）。
- **加料**：中文卡默认带火漆封口（点击裂开后开卡）、开卡金色纸屑、Web Audio 音乐盒（默认静音），`"extras": false` 关闭。
- 墨水颜色：`"ink": "#801622"` 之类，默认近黑。
- 中文卡的页面标题、操作提示、读屏说明自动变中文，`lang="zh-CN"`。
- 两个中文示例：金箔生日卡、会动的圣诞卡（飘雪、烛光闪烁、夕阳呼吸光、小鹿呼吸）。

## 怎么用（作为 Claude Code / Codex skill 安装）

```bash
git clone https://github.com/Tully-L/cn-greeting-card.git
# Claude Code
cp -R cn-greeting-card/cn-greeting-card ~/.claude/skills/
# Codex
cp -R cn-greeting-card/cn-greeting-card ~/.codex/skills/
pip install pillow fonttools brotli
```

装好后直接对 AI 说：「用这张画做一张圣诞贺卡，里面写：圣诞快乐……」即可。

## 一行命令生成

```bash
python3 cn-greeting-card/scripts/make_card.py --image 画.jpg \
  --message "Joyeux Noël\n圣诞快乐！\n愿这个冬天\n有雪，有光，\n还有你。" \
  --effects snow --script pinyon --cjk zhisong -o 贺卡.html
```

或者写一份 `card.json`（参考 [examples/](examples/)，构建好的页面在 [docs/cards/](docs/cards/)）：

```bash
python3 cn-greeting-card/scripts/make_card.py examples/christmas/card.json
```

**中文字体说明**：完整字体不放在仓库里（10–25 MB）。第一次生成中文卡时会自动从 GitHub 下载到 `~/.cache/cn-greeting-card/`，之后不再下载。网络不通时可以手动下载后放进 `cn-greeting-card/assets/fonts/`，或用环境变量 `CN_GREETING_FONT_DIR` 指向所在目录：

- 霞鹜新致宋：https://github.com/lxgw/LxgwNeoZhiSong/releases （`LXGWNeoZhiSong.ttf`）
- 霞鹜文楷：https://github.com/lxgw/LxgwWenKai/releases （`LXGWWenKai-Medium.ttf`）

写文案的小建议：一行一个短句，西文花体放第一行；中文长句会按字断行，可能把「。」单独挤到下一行。

## 示例

同一张生日卡，合上时看封面的烫箔效果，打开后读内页祝福。

<p>
  <img src="docs/images/birthday-front.jpg" width="49%" alt="生日卡封面，金色烫箔字样与水彩花丛">
  <img src="docs/images/birthday-inside.jpg" width="49%" alt="生日卡内页，Joyeux Anniversaire 花体与中文宋体祝福">
</p>

| 生日卡（金色烫箔、爱心、闪光） | 圣诞卡（飘雪、烛光、小鹿呼吸） |
| --- | --- |
| ![生日卡内页](docs/images/birthday-inside.jpg) | ![圣诞卡内页](docs/images/christmas-inside.jpg) |
| [打开在线版](https://tully-l.github.io/cn-greeting-card/cards/birthday.html) | [打开在线版](https://tully-l.github.io/cn-greeting-card/cards/christmas.html) |

## 致谢与协议

- 原项目：[annnguyentt/interactive-greeting-card-skill](https://github.com/annnguyentt/interactive-greeting-card-skill)，MIT，Copyright (c) 2026 Ann Nguyen。本仓库沿用 MIT，见 [LICENSE](LICENSE)。
- 中文字体：[霞鹜新致宋](https://github.com/lxgw/LxgwNeoZhiSong)、[霞鹜文楷](https://github.com/lxgw/LxgwWenKai)，SIL OFL 1.1，作者 LXGW。
- 西文字体：Caveat、Pinyon Script、Great Vibes、Parisienne、Italianno，均为 SIL OFL 1.1，来自 Google Fonts，许可文本在 `cn-greeting-card/assets/licenses/`。
- 渲染器内置 three.js（MIT）。
- 示例插画：小鹿、金色花丛来自原仓库；其余为用即梦生成的原创插画（含 3 张原创萌系潮玩风）。不收录任何受版权保护的 IP 形象。
