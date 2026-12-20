# Phonics Monster · Level 1 · Day 1 三节课统一说明

> 三节互动课件：`Day1_Lesson1.html` / `Day1_Lesson2.html` / `Day1_Lesson3.html`
> 每节 45 分钟，单文件 HTML，教学语言全英文，数据驱动（`groups → steps → HANDLERS`）。
> 依据《7天集训教学进度表》拆课：Day1 学完 Aa–Ff 六个字母 + 高频词 + 绘本。

---

## 一、三节课总览

| 课件 | 主题 | 核心字母 | 高频词 | 课型定位 |
|---|---|---|---|---|
| Lesson1 | Aa Bb Cc | /æ/ /b/ /k/ · 9 词 | a / an / and | 新字母课 ① |
| Lesson2 | Dd Ee Ff | /d/ /e/ /f/ · 9 词 | the / to | 新字母课 ② |
| Lesson3 | A–F Review + Reader | A–F 18 词综合 | is / for / me / what | 复习 + 绘本课 |

### 18 个图片词（A–F，每字母 3 词）
- **Aa**：ant, alligator, apple
- **Bb**：ball, book, bear
- **Cc**：car, cow, cat
- **Dd**：door, dog, desk
- **Ee**：egg, elephant, elbow
- **Ff**：fish, five, fox

### 绘本
- 《What Is for Me?》——跨页图 `pr_p02.png` / `pr_p03.png` / `pr_p04.png`
- 整段原声 `TR65.mp3`（Read Aloud 环节，翻页不打断音频）
- 歌曲 `TR66.mp3`

---

## 二、环节结构（每节 45′）

### Lesson1 · Aa Bb Cc（9 环节）
| 时间 | 环节 | 内容 |
|---|---|---|
| 00–04 | Warm-up | Ears Up · Eyes on Me · Today we learn Aa Bb Cc |
| 04–15 | Letter Sounds | Aa /æ/ → Bb /b/ → Cc /k/，每字母 3 词图卡 |
| 15–21 | Listen and Find | 听音找图 |
| 21–27 | Beginning Sound | Circle the beginning sound（8 题） |
| 27–33 | Sight Words | a / an / and |
| 33–39 | Letter Match | 大小写配对 |
| 39–45 | Tracing | 描红 Aa Bb Cc |

### Lesson2 · Dd Ee Ff（8 环节）
| 时间 | 环节 | 内容 |
|---|---|---|
| 00–04 | Warm-up | Ears Up · Eyes on Me · Today we learn Dd Ee Ff |
| 04–16 | Letter Sounds | Dd /d/ → Ee /e/ → Ff /f/，每字母 3 词图卡 |
| 16–22 | Listen and Find | 听音找图 |
| 22–27 | Beginning Sound | Circle the beginning sound |
| 27–33 | Sight Words | the / to |
| 33–40 | Story Time | 生日派对三句故事 + 原声 |
| 40–45 | Match and Trace | 大小写配对 + 描写 |

故事三句：
1. An alligator and an ant.
2. A bear and a ball.
3. A cow and a car.

### Lesson3 · A–F Review + Reader（8 环节）
| 时间 | 环节 | 内容 |
|---|---|---|
| 00–03 | Warm-up | Ears Up · Eyes on Me · Today we review Aa–Ff |
| 03–11 | A–F Flashcards | 18 词闪卡闯关（字母筛选 + 换牌） |
| 11–17 | Sight Words | is / for / me / what |
| 17–23 | Picture Walk | 绘本看图预测 |
| 23–33 | Read Aloud | 《What Is for Me?》逐句 + 原声 TR65 |
| 33–38 | Comprehension | 理解检查 |
| 38–43 | Mini Test | 5 题 A–F 综合小测 |
| 43–45 | Song | TR66 歌曲 |

---

## 三、发音逻辑（三节统一标准）

### 核心原则：字母名 ≠ 字母音
- **Letter name（字母名）**：A = /eɪ/、B = /biː/……配音为纯字母名 "A"/"B"，**不读大小写、不读 "A says apple" 长句**。
- **Letter sound（字母音）**：A = /æ/、B = /b/……配音为纯音素。

### 点读串联规则
| 交互 | 发音顺序 |
|---|---|
| 点字母卡 | 字母名 → 字母音（如 "A" → /æ/） |
| 点 Listen 按钮 | 字母名 → 字母音 → 单词（如 "A" → /æ/ → ant） |
| 点 Prev/Next 翻词 | 翻词后自动读完整三段 |

实现：`playVoice(name)` + 全局 `VOICE_EXT` 后缀映射表（58 条），自动选择 `.mp3` 或 `.m4a`，避免 404。

### 配音音色
- Lesson1（Aa–Cc）与 L2/L3 新增配音：Aria 美式女声（付费 TTS，真 mp3）。
- 部分 L2 单词/句子为内置美式女声 Samantha（m4a，有效文件）。
- 教材原声：TR65（绘本）、TR66（歌曲）、PPT 内嵌故事音轨。

### 配音文件清单（voice/ 目录）
- 字母名：`letter_A/B/C`（真 mp3）、`letter_name_A~F`、`letter_D/E/F`
- 字母音：`sound_A/B/C`（真 mp3）、`sound_D/E/F`
- 单词：`word_` + 18 词
- 高频词：`sight_a/an/and/the/to/is/for/me/what`
- 句子：`sent_1/2/3`、`u2_s1/2/3`
- 绘本：`book_1~5`

---

## 四、素材清单

- **Logo**：`logo_phonics_monster.png`
- **首页场景图**：`scene.png`（教材教室 IP 图，三节统一）
- **字母/单词图**：`ant.png` 等 9 张 L1 词图 + `u2_*.png` 9 张 L2 词图（从教材 worksheet 裁切）
- **绘本跨页图**：`pr_p02.png` / `pr_p03.png` / `pr_p04.png`
- **Circle 练习图**：`circle/circle_*.png`（从 PPT 1-1 提取）

---

## 五、统一交互框架（与中文/思维课同款）

- 顶部：教材 Logo + 课题 + 进度条 + Activities 选环节
- 右侧：双队计分（Sun / Moon）+ Back / Next / Menu + Teacher Notes / Maximize / Sound
- 键盘：`←` `→` 翻页，空格下一页
- 全屏：Maximize 按钮 + 浏览器全屏
- 数据驱动：`LESSON.groups → STEPS → HANDLERS[key]`，每个环节独立活动函数

---

## 六、历史问题与修复记录

1. **Lesson3 首页错位**：welcome CSS 用 `display:grid` 导致 logo 放大重叠、场景图裁切、提示被挤出 → 改回 Lesson1 的 `flex` 样板，截图确认。
2. **音频不相符**：L2/L3 的 m4a(AAC) 内容被复制成 `.mp3` 扩展名，浏览器按 mp3 解析失败（时长 0.00–0.46s）→ 付费 TTS 重录 8 条真 mp3 + 移走 18 个坏文件 + 注入 `VOICE_EXT` 后缀映射表，全部 58 条配音时长 ≥0.25s 校验通过。
3. **字母名/音混淆**：早期 `letter_A/B/C` 是 "A. A says apple. Apple!" 长句 → 新增纯字母名 `letter_name_A~F`，点读改为 name → sound → word。
4. **无返回按钮**：字母页只有 Next word → 补 Prev word（循环回退），翻词后自动发音。

---

## 七、校验状态（2026-12-20）

| 项目 | Lesson1 | Lesson2 | Lesson3 |
|---|---|---|---|
| 中文字符 | 0 | 0 | 0 |
| JS 语法 | ✓ | ✓ | ✓ |
| 配音映射文件存在 | 58/58 | 58/58 | 58/58 |
| 配音时长正常 | ✓ | ✓ | ✓ |
| 图片资源存在 | 20/20 | 12/12 | 21/21 |
| 首页截图 | ✓ | ✓ | ✓ |
| 关键页截图 | ✓ | ✓ | ✓ |

下一步：Arry 验收三节 → 按 SOP 批量复刻 Day2–7 与 L2–L4 → 部署到 edu.pkuailab.com。
