# 免费提示词包 · 搬到你的仓库

来源仓库：`li5042279-hash/ai-pose-gallery-zh`（GitHub 云端，公开）
https://github.com/li5042279-hash/ai-pose-gallery-zh

> 注意：这个仓库里的 `img/`、`thumbs/` 图片和 `data/pose.json` 等原始数据，版权归原作者 @giaaibusi 所有，仓库 LICENSE 里写明不适用 MIT、不得商用。代码部分才是 MIT。自己学习、画画参考可以，商用、打包倒卖不行。

## 1. 白模姿势（已在你的仓库里）
- `pose-prompts.csv` — 1439 条，每条 1 个视角，含 id、体系、姿势编号、分类、日文姿势名、角度、缩略图、原图地址
- `pose-list-288.txt` — 288 个不重复姿势名
- 体系：全身标准 365、全身性感 399、上半身 400、双人 275
- 角度：正面 / 斜前 / 侧面 / 背面 / 俯视，5 种
- 男士身材：这个库里没有，查过 pose.json，“男” 0 条，全是女士身材。之前按 P007 背身扭头做的男士版在 `workspace/imagine_media/media-generation-0-1bbf2a00-5588-4afb-9f99-8ff86f5b6c66.webp`

## 2. 人物服装
- `costume.json` / `costume-prompts.csv` — 1407 套（春 215、夏 254、秋 244、冬 253、内衣睡衣 199、性感 140、泳装 54、礼服 48），关键词是英文 prompt 词
- `costume-gia-anime-zh.json` — 动漫服装 1320 套（原始数据）

## 3. 人物面容 / 形象
- `portrait.json` / `portrait-prompts.csv` — 1499 位（正脸 893、造型氛围 606；短发 727、中发 376、中长发 260、长发 136）
- 字段：section（face/styling）、hair（发长）、style、原图 full / 缩略图 thumb

## 4. 打斗动作提示词（你的姿势库里没有）
- 姿势库 288 个姿势名里搜过：格斗、战、拳、脚、打、攻击、武道，全部 0 条，没有打斗。
- 免费的打斗提示词在别处：`wushu-skill.md`，来自 HuggingFace `Jojocodex/wushu-action-v7-minimax-h3-fl2va-ref2va-lora`，触发词 `wushu_action`，含扫堂腿+腾空侧踹、长剑缠头裹脑+回马枪等模板，招式标签清单在原项目里。

## 5. 人物表情 / 微表情提示词
- `comfyui-photoshoot-guide.md` — GitHub `ralksta/ComfyUI-Photoshoot` 的指南，核心方法是：不要只写“开心/生气”，要写肌肉动作（FACS）。例如：
  - 大笑：`laughing out loud, wide open mouth laugh showing upper and lower teeth, big happy toothy grin, crinkled joyful eyes`
  - 震惊：`gasping in shock with wide open mouth, dropped agape jaw, round wide open eyes showing white sclera`
  - 愤怒：`angry snarling scowl, bared clenching teeth, intense scowling furrowed brow, fierce raging angry glare`
  - 悲伤流泪：`crying weeping face with real tears, glistening wet tears streaming down cheeks, furrowed brow, quivering downturned mouth, red watery eyes`
  - 怀疑：`skeptical doubtful squint, one eye narrowed squinting, one sharply arched raised eyebrow, questioning cynical smirk`
  - 调皮：`winking one eye tightly closed, playful roguish wink, cheeky asymmetric grin smirk, raised eyebrow`
- 表情表模板（6 格）：Neutral 平静、Happy 微笑、Ecstatic 大笑、Sad 难过、Angry 生气、Surprised 惊讶，同一人物、同一发型服装光线，只换表情。

## 本地进度
- 你的 GitHub 仓库正在往我这边克隆：`~/workspace/ai-pose-gallery-zh`，目前还在下载中（31M，已有 20 个文件，完整仓库约 12000 张图，比较大）。
- 上面这些 CSV / JSON / md 就是已经搬出来的提示词部分，可以直接用。
- 要把新加的东西（男士白模、打斗、表情提示词）真正推回 GitHub 云端仓库，需要用你的 GitHub 账号登录，我现在没有登录，不能直接 push。
