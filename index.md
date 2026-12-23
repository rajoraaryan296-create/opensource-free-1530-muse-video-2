---
layout: default
title: "开源免费！1530 条 Muse Video 2 提示词直接抄作业：awesome-muse-video-2-prompts 保姆级使用教程"
description: "用 AI 生成视频，最头疼的往往不是模型本身，而是提示词不知道怎么写：镜头怎么描述、动作怎么拆、声音要不要写、参考图怎么分工……很多人翻遍社交平台收藏了一堆别人的作品，却找不到对应的完整提示词。"
---

# 开源免费！1530 条 Muse Video 2 提示词直接抄作业：awesome-muse-video-2-prompts 保姆级使用教程

用 AI 生成视频，最头疼的往往不是模型本身，而是**提示词不知道怎么写**：镜头怎么描述、动作怎么拆、声音要不要写、参考图怎么分工……很多人翻遍社交平台收藏了一堆别人的作品，却找不到对应的完整提示词。

如果你正在用 Meta 的 **Muse Video 2** 做视频，GitHub 上有一个开源仓库值得收藏：**awesome-muse-video-2-prompts**。它把散落在多个公开仓库里的 Muse Video 2 提示词和案例整理到了一起，按场景分类，并且每天自动同步更新。

> 👉 **仓库地址**：[https://github.com/xianyu110/awesome-muse-video-2-prompts](https://github.com/xianyu110/awesome-muse-video-2-prompts)

这篇教程基于 2026 年 12 月 23 日对仓库的实际阅读和截图，带你弄清楚：这个仓库里有什么、怎么快速找到自己要的场景、几个代表性提示词是怎么写的、怎么改写成自己的作品，以及新手和进阶用户分别怎么上手。

![GitHub 仓库首页：文件列表、在线提示词库入口与 MIT 协议](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/36fb9ac0-ae5f-4416-92b9-accc2485ec3e.png)

---

## 一、这个开源项目是什么？解决什么痛点？

### 1. 一句话介绍

仓库 README 里的自我介绍是：

> 非官方精选合集：收录 Meta **Muse Video 2** 的提示词、可复现案例与开源索引。

也就是说，它**不是 Meta 官方项目**，而是一个社区整理的提示词索引库。仓库描述写的是 “Curated Meta Muse Video 2 (muse-video-2.0) prompts, 1300+ cases and open-source index. Daily multi-upstream sync.”，意思是精选的 Muse Video 2 提示词合集，收录 1300+ 案例，每天从多个上游仓库同步。

### 2. 背景：Muse Video 2 是什么

根据 Meta 官方博客《Introducing Muse Video 2 and Muse Image 2》（2026 年 12 月 16 日发布），Muse Video 2 可以用一段提示词生成最长 30 秒的视频，支持把图片、视频或音频作为参考，也支持编辑视频和从最后一帧续写视频。

仓库 README 的「关于 Muse Video 2」一节还写到：单次可生成 4–30 秒、720p、原生 48 kHz 立体声视频，支持文生视频（T2V）、图生视频（I2V）、最多 20 张参考图（R2V）、视频重绘（V2V）与尾帧续写（Continue Video）。README 同时注明这些规格以 Meta 官方与上游仓库为准。

能力越多，提示词要交代的东西也越多：参考图、时间轴、声音、续写方式……这正是一个分类整理好的提示词库有价值的原因。

### 3. 它解决的 3 个痛点

- **找不到完整提示词**：很多作品只发了视频，提示词不全。这个仓库把多个公开上游仓库的案例合并、去重，并保留作者和原帖链接。
- **不知道从哪个场景下手**：完整索引按 13 个场景分类，想做广告就看「广告 / 商业」，想做角色一致就看「角色 / 一致性」。
- **提示词不会拆解**：README 首页直接展示带封面图的案例卡片，提示词默认展开，可以对照着看「画面长什么样 → 提示词怎么写」。

### 4. 适合谁用

- 刚开始用 Muse Video 2、想直接复制现成提示词的新手；
- 做短视频、广告片、短剧、MV 的 AI 视频创作者；
- 想研究提示词写法、做批量检索或二次整理的进阶用户和开发者。

### 5. 仓库基本信息（2026 年 12 月 23 日查看）

| 项目 | 实际情况 |
| --- | --- |
| 仓库 | xianyu110/awesome-muse-video-2-prompts |
| 主要语言 | Python（同步脚本） |
| 开源协议 | MIT License |
| Star / Fork | 47 / 11 |
| 创建时间 | 2026-12-20 |
| 最新提交 | 2026-12-22 16:28（JST），提交信息 “sync: +21 new cases (total 1530)” |
| 案例总数 | 1530 条（最后同步 2026-12-22） |
| 在线页面 | GitHub Pages：https://xianyu110.github.io/awesome-muse-video-2-prompts/ |
| 在线提示词库 | https://norcanvas.com/prompts （README 中链接的在线浏览 / 试用入口） |

---

## 二、仓库结构速览：每个文件是干什么的

打开仓库首页，文件列表一目了然：

| 文件 / 目录 | 作用 |
| --- | --- |
| `README.md` | 项目说明 + 图文案例速览 + 模型介绍 + 提示词写法要点 |
| `SYNCED_CASES.md` | 自动生成的完整案例索引，1530 条按分类列出，带作者、原帖链接和来源 |
| `data/cases.json` | 结构化案例数据库，适合程序读取、检索和二次整理 |
| `data/sync-report.json` | 最近一次同步报告（新增数量、总数、各上游解析状态） |
| `scripts/sync.py` | 同步脚本：拉取上游、解析、去重、生成索引 |
| `sources.yml` | 上游仓库清单（仓库名、分支、许可、解析方式） |
| `.github/workflows/sync.yml` | GitHub Actions 定时任务，每天北京时间 09:00（JST 10:00）自动同步，也可手动触发 |
| `THIRD_PARTY_NOTICES.md` | 第三方来源与许可说明，列出 7 个上游仓库 |
| `llms.txt`、`docs/` | 给 AI 读取的简要说明，以及 GitHub Pages 页面 |

### 数据从哪来？

`THIRD_PARTY_NOTICES.md` 列出了 7 个公开上游仓库，均为 MIT 许可：BeatAPI、apimodels、freebeatfit、plykitai、mofa-si、joguray821、cheercheung 的相关 Muse Video 2 提示词仓库。`SYNCED_CASES.md` 底部的「来源统计」给出了去重后各来源保留的完整提示词条数：cheercheung 787、apimodels 319、beatapi 210、mofa 97、freebeatfit 56、plykitai 33、joguray 28，合计正好 1530 条。

同步脚本的说明里写明：按规范化后的提示词指纹、原帖 ID 和近似重复片段去重；**只新增案例**，不会清空已有数据。

### 需要知道的一个细节

`data/cases.json` 里 1530 条案例都标记为 `full`，但我逐条统计后发现，其中 **695 条保存了提示词正文**，其余条目的 `prompt` 字段为空，主要保留标题、作者和原帖链接。想直接复制提示词时，优先看 README 的图文速览，或者在 `cases.json` 里筛选出带提示词的条目（方法见第五部分）。

另外，`cases.json` 的 `model` 字段中，1436 条标为 “Muse Video 2”，56 条标为 “Meta Muse Video 2”，还有 38 条标为 “Muse Image 2”，使用时可以留意一下。

---

## 三、怎么快速找到自己需要的场景

### 1. 先看 README 的图文速览

README 中部的「🖼️ 图文案例速览（打开即看）」按分类展示案例卡片，每张卡片包括：案例标题（链接到原帖）、作者、封面图，以及默认展开的完整提示词。README 末尾注明：图文速览每类最多 10 条，共 30 条。

![README 图文案例速览：分类标题、封面图和可复制的完整提示词](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/f18e8033-540b-492a-a540-1a60c0f31f6f.png)

README 速览里出现的分类有「动作 / 武打」「电影 / 剧情」「其他案例」。想看全部案例，点进 `SYNCED_CASES.md`。

### 2. 再到 SYNCED_CASES.md 看完整索引

![SYNCED_CASES.md 完整索引：1530 条案例按场景分类](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/7bf5a724-e54d-4f32-a34e-4ea0a4d5a595.png)

完整索引一共 13 个分类，数量如下（按 `data/cases.json` 统计）：

| 分类 | 案例数 | 其中带提示词正文 |
| --- | ---: | ---: |
| 电影 / 剧情 | 420 | 222 |
| 动作 / 武打 | 220 | 181 |
| 广告 / 商业 | 84 | 63 |
| 角色 / 一致性 | 82 | 56 |
| 音乐 / MV | 74 | 21 |
| UGC / 生活 | 43 | 24 |
| 动漫 / 风格化 | 33 | 22 |
| 对话 / 音效 | 27 | 22 |
| 视频编辑 / 续写 | 18 | 5 |
| 提示词工程 | 13 | 5 |
| 短剧 / 连续叙事 | 6 | 6 |
| 特效 / 实验 | 3 | 1 |
| 其他案例 | 507 | 67 |

**按需求定位的小建议：**

- 想做**剧情短片、电影感画面**：看「电影 / 剧情」；
- 想做**打斗、运动、舞蹈动作**：看「动作 / 武打」；
- 想做**产品广告、品牌片**：看「广告 / 商业」；
- 想让**同一个人物在多个镜头里不换脸**：看「角色 / 一致性」；
- 想做**自拍、生活 vlog**：看「UGC / 生活」；
- 想**改视频、续写视频**：看「视频编辑 / 续写」。

在 GitHub 页面上，直接按 `Ctrl + F`（Mac 上是 `Command + F`）搜索关键词，比如「香水」「水墨」「黏土」，就能快速跳到相关案例。

---

## 四、精选提示词拆解 + 改写方法

下面挑 5 个仓库里真实收录的代表性案例，看看它们各自的写法，以及怎么替换成自己的内容。每条都附上仓库记录的原帖或来源链接，方便追溯作者。

### 案例 1：萨赫勒黎明·牧人 —— 「一个动作 + 一个运镜 + 一个光源」

- 分类：动作 / 武打
- 作者：@LigtManTogo
- 原帖：https://x.com/LigtManTogo/status/2116004346244796701

这条案例最有价值的是它总结的提示词思路，原文是：

```text
One complete action + one camera move + one light source + what must NOT move.
```

它的完整提示词如下（开头是作者对这条作品的介绍，从 “Full prompt:” 之后是提示词正文）：

```text
Humanistic documentary footage, 10 seconds, 16:9, 24fps, 1080p, Sahel at dawn, like a real documentary crew happened to be there. A Fulani herder walks behind a small group of zebu cattle on a dusty path, driving them forward at a slow, steady walk. Camera sits low at eye level beside dry grass, a blurred tuft of dry grass crosses the left foreground. Midground, off-center: the herder and the cattle, walking away from the camera in the same direction, never looking at the lens. Background: flat savanna, a lone acacia tree and a low golden sunrise, softly hazy, one light source only, warm dawn light from ahead, shadows stay naturally long and dark. Timecodes: 0-3 seconds, the herd starts walking, dust lifts behind their feet; 3-7 seconds, one complete action only — the herder and cattle keep walking forward at the same slow pace, dust rises and then settles behind them in one wind direction, hooves truly contact the dusty ground, no clipping, no floating; 7-10 seconds, aftermath — the herd keeps walking into the distance, dust settles behind them, the frame holds still. Camera: one slow push-in only, under 0.5 meters per second, no pan, no zoom change, no cut. Wide to medium shot, imperfect framing, horizon slightly offset, natural skin and cloth texture, worn robes, no staged perfection, no glowing halos.
```

**结构拆解：**

1. **规格先行**：`10 seconds, 16:9, 24fps, 1080p`，开头就定好时长、画幅和帧率；
2. **前景 / 中景 / 背景分层**：前景是虚化的干草，中景是牧人和牛群，背景是草原、金合欢树和日出；
3. **时间码三段式**：0–3 秒开始走，3–7 秒完成一个完整动作，7–10 秒收尾停留；
4. **只写一个运镜**：`one slow push-in only`，并明确不摇、不变焦、不切；
5. **写清不能动的东西**：不漂浮、不穿模、不要光晕。

**改写公式：**

```text
[风格] footage, [时长], [画幅], [帧率], [地点与时间]. [主体] [一个完整动作].
Camera: [机位与景别]. Foreground: [...]. Midground: [...]. Background: [...], one light source only, [光源描述].
Timecodes: 0-3s [动作开始]; 3-7s one complete action only — [动作持续]; 7-10s [收尾].
Camera: one [单一运镜] only, no pan, no zoom change, no cut. [真实感要求与禁止项].
```

比如把「牧人赶牛」换成「清晨老街，一位老人推着早餐车慢慢走过」，保留三段时间码和单一推镜，就能得到一条结构相同的新提示词。

### 案例 2：古风甜宠·夏夜灯下 —— 中文分模块写法 + 角色图锁定

- 分类：电影 / 剧情
- 作者：@7998l201
- 原帖：https://x.com/7998l201/status/2107090279086076220

原文：

```text
只参考两张人物角色图的脸部、发型、五官形象（图1=女主·林晚棠角色图，图2=男主·顾承砚角色图），人物身份、脸型、五官、发型、气质必须与角色图严格一致，锁定形象；身材、服装按本集提示词执行。生成一段10秒短视频。

【整体风格】国产古风甜宠影视剧质感。写实古风电影摄影，夏夜暖黄灯光，低饱和电影调色，细腻胶片颗粒，浅景深，真实皮肤与布料质感，温馨浪漫。

【人物设定】女主·林晚棠：淡绿襦裙，白里透红。男主·顾承砚：深蓝常服，阳光温柔。

【场景】夏夜庭院，萤火虫飞舞，灯笼微光，栏杆。

【10秒时间轴】0.0–3.0s：女主趴在栏杆上数萤火虫，神情专注可爱。3.0–6.5s：男主变出一盏纱灯，把捉来的萤火虫放进去，递给她。6.5–10.0s：女主捧着纱灯，眼睛比萤火虫还亮，惊喜地笑。定格在灯光萤火的温馨。

【硬性禁止项】脸部严格锁定角色图，禁换脸；萤火虫数量合理，禁凭空暴增；纱灯传递连贯，禁凭空消失；禁第三人；禁手指异常肢体变形；禁表情跳变；禁字幕水印UI；禁动漫感塑料皮过强HDR。
```

**结构拆解：**

- 开头先规定**参考图的用途**：只参考脸部、发型、五官，服装按文字设定；
- 然后按【整体风格】【人物设定】【场景】【时间轴】【硬性禁止项】分块书写，每一块只负责一件事；
- 时间轴分成三段，每段一个动作，最后「定格」收尾；
- 禁止项写得很具体，比如「纱灯传递连贯，禁凭空消失」，针对的是这一段剧情里容易出错的道具。

**改写方法：**保留五个模块不变，只替换人物、场景和三段剧情。例如把「夏夜庭院数萤火虫」换成「雪夜廊下赏梅」，把纱灯换成「手炉」，同时把禁止项里和道具相关的句子一起改掉。

这也对应 README「提示词写法要点」第 4 条：**参考图一号一职**，一张图负责身份，另一张负责环境，避免一张图承担多个语义。

### 案例 3：5 张参考图 R2V 东方神话巨构之旅 —— 多图参考 + 硬切 + 连续配乐

- 分类：电影 / 剧情
- 原帖：https://x.com/super_builds/status/2133354798984642864

原文：

```text
生成15秒东方神话史诗电影，9:16竖屏，1080×1920，24fps，带同步背景音乐，无字幕、无旁白、无水印。五张图依次做五个镜头，每段3秒，硬切，禁止图片之间变形融合。

每段必须从原图首帧开始运动，保持原构图、机位、色彩和人物大小。人物始终是巨大建筑里的小小一个，禁止放大人物、禁止特写、禁止追踪裁切、禁止自动调色和压暗画面。去掉原图右下角水印，画面禁止出现任何文字。

0—3秒古石祭坛：白衣人从平台走向台阶，云雾流动，瀑布下落；
3—6秒云海露台：沿露台边缘慢走，衣摆长发被风吹动，云海翻涌；
6—9秒白龙瀑布：沿栏杆行走，白龙云间游动，仙鹤飞过，瀑布持续下落；
9—12秒星河镜面庭院：背对镜头走向远方，镜面倒影同步移动，星光轻闪；
12—15秒月亮天门：先静立，再朝天城走两步，仙鹤从巨月前飞过，停在未抵达的瞬间。

配乐一条线连续递进，切镜不重启：古钟洞箫开场，弦乐渐厚，中段中国大鼓进入，结尾圆号、弦乐和无词合唱到高潮，钟鸣收尾。环境声压在音乐下面，脚步声极轻。

禁止：人物瞬移、脚底滑行、建筑变形、衣袍穿模、廉价仙侠特效、过曝神光、新增人物。
```

**结构拆解：**

- **一张图对应一个镜头**：五张参考图依次生成五个 3 秒镜头，并强调「硬切，禁止图片之间变形融合」；
- **锁定原图构图**：每段从原图首帧开始运动，人物保持小比例，不做特写；
- **声音单独成段**：配乐要求连续递进、切镜不重启，还规定了每个阶段用什么乐器。

**改写方法：**如果你手头有一组风格统一的图片（比如旅行照片、产品场景图、插画），可以按「图片顺序 → 每段时长 → 每段一个小动作 → 一条连续配乐」的结构改写。关键是保留「硬切」「保持原构图」这类约束句，否则模型容易把几张图融合成一段过渡动画。

### 案例 4：黏土动画老鼠偷奶酪 —— 用分镜图生成多镜头短片

- 分类：电影 / 剧情
- 来源：Meta AI Research 官方博客 https://research.meta.ai/blog/muse-video2-and-image2

原文：

```text
Shoot the storyboard in Image 1 as a claymation film: 20 seconds, six shots, one for each numbered panel, in order. The look: handmade plasticine puppets with visible fingerprints and tool marks, animated frame by frame at 12 frames a second, glass bead eyes, a miniature kitchen set of painted wood and card with tiny real props, warm practical light from a stove's little glow and a moonlit window, real miniature depth of field. It should look like a handmade film that took a year to shoot, never like 3D animation. The storyboard itself never appears; from the first frame it is the finished film.

1: a cosy kitchen at night, a fat tabby cat asleep in a basket by the stove, the camera pushing in slowly. 2: two small mice peek out of a hole in the skirting board, one tall and thin, one round. 3: they tiptoe past the sleeping cat's twitching whiskers. 4: on the kitchen table, the last wedge of cheese under a glass dome; the round mouse lifts the dome while the thin one slides the wedge out. 5: close on the cat: one eye opens. 6: the mice run for their hole with the wedge carried between them, and the cat's paw lands just too late; hold.

Sound from the first frame to the last: the cat's slow snoring, a ticking clock, tiny pattering feet, the soft clink of the glass dome, a squeak; no music, no speech.
```

**结构拆解：**

1. **指明参考图用途**：把 Image 1 里的分镜拍成黏土动画，20 秒、6 个镜头、按编号顺序；
2. **材质与工艺细节**：可见指纹和工具痕迹、逐帧 12 帧动画、玻璃珠眼睛、微缩布景，用来确保「手工感」而不是 3D 感；
3. **逐镜头描述**：1 到 6 每个编号对应一个镜头；
4. **声音清单**：列出具体音效，并写明不要音乐、不要说话。

**改写方法：**先用图像工具画出一张带编号的分镜图，再套用「Shoot the storyboard in Image 1 as a [风格] film: [时长], [镜头数] shots, one for each numbered panel, in order.」这个开头，然后逐条写镜头内容和声音。适合做动画短片、绘本故事和产品小剧场。

### 案例 5：客厅洪流 —— 视频重绘（V2V）的自然语言写法

- 分类：其他案例
- 来源：Meta AI Research 官方博客 https://research.meta.ai/blog/muse-video2-and-image2

原文：

```text
@Video1 is the input video. Give me back the exact same video, but fill the room with a stormy ocean. Keep the camera motion. Keep the living room, just fill it with a stormy ocean. Have items from the room floating in the water. The orange cat is climbing up to the top of the chair to avoid the water. Through the window, in the distance, we see an ancient Greek sailing ship with billowing sails pass by.
```

**结构拆解：**

- 先声明 `@Video1` 是输入视频；
- 用 “Give me back the exact same video, but …” 表达「其他都不变，只改这里」；
- 明确要保留的内容：`Keep the camera motion`、`Keep the living room`；
- 再补充新加入的细节：漂浮的物品、爬上椅子的猫、窗外的帆船。

同在「视频编辑 / 续写」分类里的还有一条更短的例子：

```text
Restyle @Video1 as a hand-painted watercolor. Keep the camera move.
```

**改写公式：**

```text
@Video1 is the input video. Give me back the exact same video, but [要改变的内容]. Keep [要保留的内容]. [新增细节].
```

这种写法的核心是**把「保留什么」和「改变什么」分开写**，避免模型把原视频的运镜或主体一起改掉。

---

## 五、仓库总结的 7 条提示词写法要点

README 底部有一节「提示词写法要点」，把写法归纳成了 7 条，建议收藏：

![README 中的模型简介与 7 条提示词写法要点](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/798073d2-cdc6-457c-b170-3db90c58e779.png)

1. **写清时长与画幅**：如 `30s, 9:16, 720p`，先定规格再写内容。
2. **时间码分段**：多镜头用 `0–5s / 5–10s`，每段一个镜头 + 一个主动作 + 一行声音。
3. **对白与音效显式写出**：用引号标对白，注明说话人；`native stereo audio` 可强调原生音画。
4. **参考图一号一职**：`@Image1` 负责身份、`@Image2` 负责环境，避免一张图承担多个语义。
5. **单一主要运镜**：写清机位与移动方式；非常规机位补一句「主体全程在画面内」。
6. **加限制词**：`No subtitles.` / `No background music.` 减少不必要的元素。
7. **编辑 / 续写关键词**：编辑用「编辑视频 / 增加 / 替换」，续写用「向前 / 向后延长 / 延续」。

把第四部分的案例和这 7 条对照着看，会发现大部分高质量提示词都遵循类似结构：**规格 → 主体与参考 → 时间轴 → 运镜 → 声音 → 禁止项**。

---

## 六、上手全流程：新手和进阶用户两套方法

### 方法 A：新手直接在网页上复制

1. 打开仓库：https://github.com/xianyu110/awesome-muse-video-2-prompts
2. 在 README 的「图文案例速览」里浏览案例卡片，提示词默认展开；
3. 点击提示词代码块右上角的复制按钮，复制完整提示词；
4. 想看全部 1530 条，点击 `SYNCED_CASES.md`，按分类查找，或用页面搜索关键词；
5. 点击案例标题可以跳到原帖，查看作者发布的原始视频和说明。

### 方法 B：在线提示词库按模型筛选

README 顶部和右侧 About 里都链接了在线提示词库 https://norcanvas.com/prompts 。打开后，在「分类」里点击「Muse Video 2 视频提示词」，就只显示该模型的提示词；也可以在顶部搜索框按标题、内容或标签搜索。每张卡片下方有「一键创作」「复制」「加入资产」按钮。

![在线提示词库：筛选 Muse Video 2 视频提示词，支持搜索、复制和一键创作](https://files.maynor1024.live/uploads/user/5c36eb37-a8d1-4c2e-8703-a9f7894ffd8f/0b6c5965-67ee-464c-b002-ca860219c414.png)

### 方法 C：进阶用户克隆到本地检索

如果你想批量查找、筛选带提示词的案例，或者做二次整理，可以克隆到本地：

```bash
git clone https://github.com/xianyu110/awesome-muse-video-2-prompts.git
cd awesome-muse-video-2-prompts
```

**1）在完整索引里按关键词搜索：**

```bash
grep -n "香水" SYNCED_CASES.md
```

**2）用 Python 按分类列出带提示词的案例：**

```bash
python3 - <<'PY'
import json
db = json.load(open("data/cases.json", encoding="utf-8"))
for c in db["cases"]:
    if c["category"] == "广告 / 商业" and c["prompt"]:
        print(c["title"], "|", c["original_url"])
PY
```

**3）统计每个分类的案例数：**

```bash
python3 - <<'PY'
import json, collections
db = json.load(open("data/cases.json", encoding="utf-8"))
for cat, n in collections.Counter(c["category"] for c in db["cases"]).most_common():
    print(n, cat)
PY
```

**4）导出所有带提示词的案例，方便导入自己的笔记或工具：**

```bash
python3 - <<'PY'
import json
db = json.load(open("data/cases.json", encoding="utf-8"))
rows = [c for c in db["cases"] if c["prompt"]]
json.dump(rows, open("prompts_only.json", "w", encoding="utf-8"), ensure_ascii=False, indent=1)
print(len(rows))
PY
```

**5）手动同步上游（可选）：**

```bash
python3 scripts/sync.py
```

脚本说明中写了用法：`python3 scripts/sync.py [--no-fetch] [--src DIR]`。平时仓库由 GitHub Actions 每天自动同步，普通使用者不需要自己运行。

之后想获取最新案例，执行 `git pull` 即可。

---

## 七、如何参与开源贡献

仓库目前**没有单独的 `CONTRIBUTING.md`、Issue 模板或 PR 模板**。不过 `THIRD_PARTY_NOTICES.md` 里写明：

> 如你认为某条内容侵犯你的权益，请提 Issue，我们会尽快移除。

所以遇到链接失效、分类错误或版权问题，最直接的方式是在仓库的 Issues 页面反馈。

如果你想把自己的提示词贡献进去，可以按 GitHub 的常规流程操作：

1. 点击仓库右上角 **Fork**，把仓库复制到自己的账号下；
2. 如果你的提示词已经被 `sources.yml` 中的上游仓库收录，等待每日同步即可；如果想直接补充，可以在 Fork 里整理好内容；
3. 提交 Pull Request，并在说明里写清楚**原作者、原帖链接和来源**，方便保留署名；
4. 只分享你有权分享的内容，不要搬运未授权的作品。

由于 README 的案例区和 `SYNCED_CASES.md` 是同步脚本自动生成的，直接修改这些自动生成的部分可能会在下次同步时被覆盖，提交前最好先看一下 `scripts/sync.py` 的生成逻辑。

---

## 八、开源协议与版权说明

- 仓库本身采用 **MIT License**，允许使用、复制、修改和分发，但需要保留版权声明和许可声明。
- `THIRD_PARTY_NOTICES.md` 说明：仓库中的题目、提示词、封面与视频链接来自公开上游仓库 / 数据集，仅作学习索引，各内容版权归原作者或对应仓库所有。
- README 的免责声明也写明：提示词、示例图与视频版权归原作者 / 上游仓库，镜像仅供教育索引，请勿商用盗用。

简单说：**拿来学习、参考、改写自己的作品没问题，但不要把别人的案例当成自己的原创去商用或二次售卖。**

---

## 九、总结

awesome-muse-video-2-prompts 是一个**非官方、MIT 开源、每日自动同步**的 Muse Video 2 提示词索引库。截至 2026 年 12 月 22 日，它收录了 **1530 条案例**，按 13 个场景分类，其中 695 条保存了提示词正文。

使用建议：

1. 新手直接在 README 图文速览里复制提示词；
2. 按场景去 `SYNCED_CASES.md` 找同类案例；
3. 套用本文的拆解思路，按「规格 → 主体与参考 → 时间轴 → 运镜 → 声音 → 禁止项」改写；
4. 进阶用户克隆仓库，用 `data/cases.json` 做检索和整理。

**仓库地址**：[https://github.com/xianyu110/awesome-muse-video-2-prompts](https://github.com/xianyu110/awesome-muse-video-2-prompts)

如果这个仓库对你有帮助，别忘了点个 Star ⭐，也欢迎把自己验证过的好用提示词分享出来。
