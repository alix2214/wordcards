# WordCards 源码说明文档

面向开发者的代码导读：讲清楚 `wordcards/index.html` 里每一块代码**是什么、在哪、怎么运作、改哪里**。
配套文档：项目功能与使用说明见根目录 [README.md](../README.md)。

- 源文件：`wordcards/index.html`（共 1540 行，约 126 KB，单文件、无构建、无依赖）
- 文档基于 2027-01-01 的代码（提交 `c5c19a3` 之后）
- 文中行号均为该版本的准确行号，改动后请以实际为准

---

## 1. 全貌

### 1.1 文件布局

| 区块 | 行号 | 内容 |
|---|---|---|
| `<head>` 元信息 | 1–7 | 字符集、视口、标题、访问统计脚本（第 7 行，异步、可删） |
| `<style>` | 8–393 | 全部样式：CSS 变量 → 基础 → 头部 → 布局 → 主题胶囊 → 学习 → 词库 → 错词本 → 进度 → 弹窗 → Toast → 响应式 |
| `<body>` 头部 | 397–414 | 品牌区、四个 Tab（`#tabs`）、右上角「已掌握 x / 351」 |
| 学习视图 | 418–462 | `#view-study`：主题胶囊、进度条、3D 卡片（正反两面）、两个判定按钮、完成页容器 |
| 词库视图 | 465–474 | `#view-browse`：搜索框、主题筛选胶囊、列表容器 `#browseList` |
| 错词本视图 | 477–479 | `#view-mistakes`：整块由 JS 渲染到 `#mistakesWrap` |
| 进度视图 | 482–484 | `#view-progress`：整块由 JS 渲染到 `#progressWrap` |
| 详情弹窗 | 488–514 | `#overlay` 遮罩 + `.modal` 对话框（图标、单词、音标、释义、例句、朗读按钮、状态分段控件） |
| Toast | 516 | `#toast` 全局提示条 |
| `<script>` | 518–1538 | 一个 IIFE，`'use strict'`，内部按注释分为 12 个模块 |

### 1.2 脚本模块地图

| 模块（注释标题） | 行号 | 职责 |
|---|---|---|
| 数据 | 522–942 | `CATS` 主题元数据、`CAT_ORDER` 显示顺序、`WORDS` 351 条词库、派生索引 `WORD_MAP` / `CAT_WORDS` |
| 状态 | 944–995 | `STORAGE_KEY`、`state`、`loadState()`、`saveState()`、`counts()`、`mistakeWords()`、`setStatus()` |
| 小工具 | 997–1008 | `$()` 取元素、`SPK_SVG` 喇叭图标、`toast()` |
| 朗读 | 1010–1045 | 语音列表加载、选音 `pickVoice()`、`speak(text, btn)` |
| 视图切换 | 1047–1069 | `view` 变量、`switchView()`、Tab 点击委托 |
| 顶部信息 | 1071–1084 | `updateHeader()`、`mistakWordsCount()` |
| 学习模式 | 1086–1258 | `session`、`renderPills()`、`buildDeck()`、`startCategory()`、`startMistakes()`、`currentWord()`、`renderStudy()`、`toggleFlip()`、`mark()` 及事件 |
| 词库浏览 | 1260–1344 | `browseCat`、`browseQuery`、`tagHtml()`、`renderBrowsePills()`、`renderBrowse()` 及事件 |
| 详情弹窗 | 1346–1393 | `modalId`、`openModal()`、`closeModal()`、`refreshModalSeg()` 及事件 |
| 错词本 | 1395–1444 | `renderMistakes()` 及点击委托 |
| 进度 | 1446–1512 | `renderProgress()` 及重置逻辑 |
| 键盘快捷键 | 1514–1532 | 全局 `keydown` |
| 启动 | 1534–1537 | 首次 `updateHeader()` + `startCategory(state.lastCat)` |

### 1.3 模块依赖关系

```text
                 ┌──────────────┐
                 │  数据（常量）  │  CATS / CAT_ORDER / WORDS / WORD_MAP / CAT_WORDS
                 └──────┬───────┘
                        │ 只读
      ┌─────────────────┼──────────────────────┐
      ▼                 ▼                      ▼
 ┌─────────┐     ┌──────────────┐       ┌──────────────┐
 │  状态层  │◄────│  学习 / 词库  │──────►│  渲染层       │
 │ state   │     │  错词本 / 进度 │       │ 各 render*()  │
 │ setStatus│     └──────┬───────┘       │ innerHTML    │
 └────┬────┘            │               └──────────────┘
      │ saveState()     │  speak() 用 Web Speech
      ▼                 ▼
  localStorage     toast() 全局提示
```

所有模块都在**同一个闭包**里，没有模块系统，靠函数声明提升与顶层顺序执行协作。脚本末尾 `})();` 前只有两行启动代码。

---

## 2. 数据层

### 2.1 `CATS`（523–544）

20 个主题的元数据，键名即主题 key（同时用于 `data-cat`、`w.cat`、进度条颜色）：

```js
vegetables: { name: '蔬菜', en: 'Vegetables', color: '#2B6B47', tint: '#EAF4EC' },
```

| 字段 | 含义 | 用在哪 |
|---|---|---|
| `name` | 中文名 | 胶囊按钮、词库分组标题、进度页、完成页文案 |
| `en` | 英文名 | 词库分组标题、进度页 |
| `color` | 主题主色 | 胶囊圆点、激活态描边/文字、进度条填充、分组标题圆点 |
| `tint` | 主题浅底色 | 胶囊激活背景、卡片图标底、词库行图标底、弹窗图标底 |

激活态的彩色样式是**内联 style 拼字符串**写上去的（如 `renderPills` 1096 行），不依赖额外 CSS 类。

### 2.2 `CAT_ORDER`（545）

20 个 key 的数组，决定**所有主题展示顺序**：学习页胶囊、词库筛选胶囊、词库分组、进度页网格。`CATS` 的声明顺序与它不完全一致，遍历一律以 `CAT_ORDER` 为准，新增主题必须两处都加。

### 2.3 `WORDS`（547–938）

351 条词条，按主题成块排列，每块前有注释 `/* ---------- 蔬菜 Vegetables ---------- */`。单条格式：

```js
{ id: 'v1', cat: 'vegetables', word: 'carrot', ipa: '/ˈkærət/', cn: '胡萝卜', emoji: '🥕',
  ex: 'I planted a carrot in the garden.', exCn: '我在花园里种了一根胡萝卜。' },
```

- `id`：全局唯一，**学习进度按 id 存储**。前缀与主题对应（`v` 蔬菜、`j` 职业、`a` 艺术、`fr` 水果、`fo` 饮食、`bo` 身体、`cl` 服装、`fa` 家庭、`ho` 家居、`sc` 学校、`co` 颜色、`nu` 数字、`ti` 时间、`we` 天气、`na` 自然、`tr` 交通、`pl` 场所、`sp` 运动、`fe` 情绪，动物类沿用 `an` 系列），序号从 1 起。
- 全部 8 个字段都是必填字符串，脚本不做兜底。
- 词条文本不经过 HTML 转义直接拼进 `innerHTML`（见 §11「已知怪癖」第 1 条），所以内容里**不要出现 `<`、`>`、`&`** 等字符。

### 2.4 派生索引（940–942）

```js
const WORD_MAP = {};   // id -> 词条对象，O(1) 查词
const CAT_WORDS = {};  // cat -> 词条数组（保持 WORDS 中的原始顺序）
WORDS.forEach(function (w) {
  WORD_MAP[w.id] = w;
  (CAT_WORDS[w.cat] = CAT_WORDS[w.cat] || []).push(w);
});
```

之后所有按 id 取词走 `WORD_MAP`，按主题取词走 `CAT_WORDS[cat]`；两者在加载时一次建成，之后只读。

---

## 3. 状态层

### 3.1 内存中的 `state`（945–946）

```js
const STORAGE_KEY = 'wordcards_state_v1';
const state = { status: {}, wrong: {}, lastCat: 'vegetables' };
```

| 字段 | 结构 | 说明 |
|---|---|---|
| `status` | `{ [id]: 'known' \| 'learning' }` | 没有条目 = 未学。`'new'` 不是存储值，只是 UI 里的第三档 |
| `wrong` | `{ [id]: number }` | 累计答错次数，仅对 `learning` 的词有意义 |
| `lastCat` | string | 上次学习的主题 key，下次打开直接进这个主题 |

`state` 是模块级单例，**所有渲染函数直接读它**，没有订阅/发布机制：谁改了状态，谁负责调用对应的 `render*()`。

### 3.2 读取与校验 `loadState()`（948–963）

IIFE 立即执行，流程：

1. `localStorage.getItem(STORAGE_KEY)`，无值直接返回；`JSON.parse` 异常被 catch 吞掉（注释「忽略损坏的本地数据」）。
2. `status`：只接收 `WORD_MAP` 中存在的 id，且值必须是 `'known'` 或 `'learning'`——**已删除词条的旧记录会被自动丢弃**。
3. `wrong`：只接收存在的 id 且值为 `number`。
4. `lastCat`：必须是 `CATS` 里的 key，否则保持默认 `'vegetables'`。

### 3.3 写入 `saveState()`（965–967）

```js
try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch (e) { /* 隐私模式下可能失败 */ }
```

每次状态变化后**整对象序列化**写入；容量可忽略（351 词最多几 KB）。写入失败静默（无痕模式或配额满时页面仍可用，只是不持久）。

### 3.4 统计与查询

**`counts()`（969–976）**：遍历 `state.status`，返回 `{ total, known, learning, fresh }`；`fresh = total - known - learning`，`total = WORDS.length`。注意 `fresh` 用总数减出来，确保四个数字永远自洽。

**`mistakeWords()`（978–981）**：筛出 `status === 'learning'` 的词，按 `wrong` 降序（无次数按 0），返回词条数组。错词本、错词复习卡组、错词胶囊计数都来自它（计数用的是 `mistakWordsCount()`，见 §5）。

**`setStatus(id, st)`（983–995）**：唯一的写状态入口，三分支：

| 入参 `st` | 动作 |
|---|---|
| `'new'` | `delete status[id]`、`delete wrong[id]` |
| `'learning'` | `status[id] = 'learning'`；`wrong[id] = wrong[id] || 1`（首次错误记为 1） |
| `'known'` | `status[id] = 'known'`；`delete wrong[id]`（掌握后清空错误次数） |

写完调用 `saveState()`。**它不负责刷新界面**——调用方自行决定重渲染哪些视图。

### 3.5 状态机

```text
             ┌──────────── 未学（status 无条目）────────────┐
             │  setStatus(id,'new')                        │
             ▼                                             │
        ┌─────────┐   点「认识了」/ 弹窗选「已掌握」   ┌──────────┐
        │  未学    │ ───────────────────────────────► │  已掌握   │
        │ (fresh) │                                   │ (known)  │
        └────┬────┘ ◄─────────────────────────────── └────┬─────┘
             │        弹窗选「未学」                        │
             │ 点「还不熟」/ 弹窗选「学习中」                  │ 点「还不熟」
             ▼                                             │
        ┌──────────┐ ◄────────────────────────────────────┘
        │  学习中   │  wrong 记 1（首次或掌握后再错）；再错累加 +1
        │(learning)│
        └──────────┘  弹窗选「已掌握」→ 已掌握（wrong 清空）；弹窗选「未学」→ 未学
```

学习页点「还不熟」的实现（`mark()`，1215–1236）比 `setStatus` 多一步：先记住 `n = state.wrong[w.id] || 0`，调 `setStatus(w.id,'learning')` 之后再 `if (n > 0) state.wrong[w.id] = n + 1`，也就是**旧错误次数 ≥1 才 +1**，首次由 `setStatus` 置 1。

---

## 4. 学习模式（核心模块）

### 4.1 会话对象 `session`（1087）

```js
session = {
  mode: 'category' | 'mistakes',
  cat: 'vegetables' | null,   // mistakes 模式为 null
  deck: ['v1', 'v9', ...],    // 本组卡片 id 顺序（快照）
  idx: 0,                     // 当前第几张（0 起）
  flipped: false,             // 当前卡是否已翻面
  done: false,                // 本轮是否结束
  k: 0,                       // 本轮点了「认识了」的张数
  l: 0                        // 本轮点了「还不熟」的张数
};
```

初始为 `null`，`renderStudy()` 发现为 `null` 时会用 `state.lastCat` 建一个（1150 行），保证直接进学习页也有卡可看。

### 4.2 组卡顺序 `buildDeck(cat)`（1118–1125）

```text
本主题全部词 → 学习中（按 wrong 降序） ++ 未学 ++ 已掌握 → 取 id
```

- **学习中且错得多的排最前**，其次是没学过的，最后才是已掌握的复习。
- `Array.prototype.concat` 拼三组，返回 id 数组；**这是快照**——开始一轮后再改状态，不会重排手里的 `deck`。
- 错词复习不走 `buildDeck`，用 `mistakeWords().map(w => w.id)`（1139 行）。

### 4.3 开始一轮

- **`startCategory(cat)`（1127–1134）**：校验 key 合法性（非法回退 `vegetables`）→ 写 `state.lastCat` 并保存 → 新建 `session` → 若当前不在学习视图先 `switchView('study')`，否则直接 `renderStudy()` → `renderPills()` 刷新胶囊激活态。
- **`startMistakes()`（1136–1142）**：错词为空时 `toast('错词本是空的，先去学几张卡片吧')` 并返回；否则同样新建 `session`（`mode:'mistakes'`），进入学习视图。
- 入口：主题胶囊点击（`#catPills` 委托，1111–1116，`data-cat="__mistakes"` 走错词）、错词本页「开始复习错词」按钮、完成页「再学一轮」、启动时的 `startCategory(state.lastCat)`。

### 4.4 主题胶囊 `renderPills()`（1089–1109）

每次调用**整体重写** `#catPills.innerHTML`：

- 按 `CAT_ORDER` 为每个主题生成 `<button class="pill" data-cat="key">圆点 + 中文名 + 词数</button>`，词数取 `CAT_WORDS[key].length`。
- 若 `session.mode === 'category' && session.cat === key`，加 `active` 类并内联主题色（边框 `color`、底 `tint`、字 `color`）。
- 当错词数 >0 **或** 当前正处于错词复习时，末尾追加一枚 `data-cat="__mistakes"` 的「错词复习」胶囊，使用 `--warn` 配色。

### 4.5 渲染当前卡片 `renderStudy()`（1149–1207）

单入口，两种状态：

**A. `session.done === true` — 完成页（1155–1172）**
- `#studyMain.hidden = true`，`#studyDone.hidden = false`，往 `#studyDone` 写：对勾图标 + 标题（「错词复习完成」或「{主题} · 这一轮学完了」）+ 副文案（本轮认识 k 个、还要再练 l 个、全站已掌握 x / total）+ 两个按钮 `data-act="again"`（再学一轮）与 `data-act="browse"`（去词库看看）。
- 末尾 `updateHeader()`、`renderPills()`；返回。

**B. 进行中（1174–1206）**
1. `currentWord()`（1144–1147）= `WORD_MAP[deck[idx]]`；拿不到词（词条被删等）则 `done = true` 递归重渲染。
2. 进度条：`#studyMeta`（「主题 · 第 pos / total 张」）、`#studyLeft`（「还剩 N 张」或「最后一张」，用 `total - idx > 1` 判断）、`#studyBar.style.width = idx / total * 100%`（**在判定前显示，所以第一张是 0%，最后一张结束后才到 100%**）。
3. 正面：图标底色 `c.tint`、emoji、单词、音标、给两个喇叭按钮 `innerHTML = SPK_SVG` 并写 `dataset.speak = w.word`（点击时朗读的委托靠它）。
4. 背面：单词、音标、中文、例句、例句翻译。
5. `cardEl.classList.toggle('flipped', session.flipped)`，并更新 `aria-label`。
6. `updateHeader()`。

### 4.6 翻面与判定

**`toggleFlip()`（1209–1213）**：`session` 存在且未结束才生效；翻转 `session.flipped` 并同步 `cardEl` 的 `flipped` 类。CSS 上 `.card` 有 `transition: transform .55s`，`.flipped` 旋转 180°；两面各自 `backface-visibility: hidden`，背面预旋转 180°。

**`mark(st)`（1215–1236）** `st ∈ 'learning' | 'known'`：
1. 前置判断 `session` 存在且未 `done`，取 `currentWord()`。
2. `'known'`：`setStatus(id,'known')`，`session.k++`。
3. `'learning'`：记录旧 `n`，`setStatus(id,'learning')`，若 `n>0` 再 `wrong[id] = n+1` 并 `saveState()`，`session.l++`。
4. `idx++`、`flipped = false`；若 `idx >= deck.length` 置 `done = true`。
5. `renderStudy()`；随后按当前 `view` 条件重渲染其它视图（`browse` / `mistakes` / `progress` 各一句）。由于 `mark()` 只可能在学习视图触发，这三个分支实际几乎不会命中，属于防御性代码，保留无害。**另注：学习页与其它视图同处一个文档，隐藏视图的 DOM 始终存在，这些调用随时安全。**

**卡片与按钮的事件（1238–1244）**
- `#cardEl` 点击：若点中 `[data-speak]`（喇叭按钮，借助 `closest` 冒泡）→ `speak()` 并返回，**不翻面**；否则 `toggleFlip()`。
- `#btnAgain` / `#btnKnown`：先 `e.currentTarget.blur()` 再 `mark('learning')` / `mark('known')`。`blur` 是为了避免焦点留在按钮上，之后按 `空格` 触发的是快捷键翻面而不是重复触发按钮。

**完成页按钮（1246–1258）**：事件委托到 `#studyDone`，`data-act="browse"` → `switchView('browse')`；`data-act="again"` → 错词模式且还有错词就 `startMistakes()`（都掌握了 `toast('错词都掌握了，真棒')`），主题模式就 `startCategory(session.cat)` 重新组卡。

---

## 5. 顶部信息与错词计数

**`updateHeader()`（1072–1079）**
- `#headerStat.innerHTML = '已掌握 <b>known</b> / total'`。
- `#mistakeBadge.textContent = 错词数`，为 0 时 `hidden = true`。

**`mistakWordsCount()`（1080–1084）**：遍历 `state.status` 数 `learning` 个数。和 `mistakeWords()` 的区别：它只数数，不建数组、不排序，用在每次渲染头部和胶囊时，更轻。（函数名少写了一个 e，`mistakWordsCount`，引用处共 3 处：`updateHeader`、`renderPills`、自身。改名请全局替换。）

---

## 6. 词库浏览

### 6.1 模块状态（1261–1262）

```js
let browseCat = 'all';   // 'all' 或主题 key
let browseQuery = '';    // 搜索原文
```

**筛选与搜索是叠加的**：先按主题筛，再在主题内按关键词筛；关键词同时匹配 `word`（小写）与 `cn`（中文）。

### 6.2 渲染

**`renderBrowsePills()`（1271–1282）**：重写 `#browsePills`。第一个胶囊「全部」（`data-bcat="all"`，激活时黑底白字），其余按 `CAT_ORDER` 输出主题名；激活项加主题色内联样式。

**`renderBrowse()`（1284–1327）**：
1. `renderBrowsePills()`。
2. `q = browseQuery.trim().toLowerCase()`。
3. 按 `CAT_ORDER` 遍历：`browseCat !== 'all' && browseCat !== key` 跳过；`WORDS.filter(w => w.cat===key && (!q || word 含 q || cn 含 q))`；本组无结果就跳过整组。
4. 每组输出 `.cat-block`：标题（圆点 + 中文名 + 英文名 + 本组命中数「N 词」）+ `.word-list` 行容器。
5. 每行（`data-open="id"`）：emoji 图标（底 `tint`）→ 单词 + 音标 + 中文 → `tagHtml(id)` 状态标签 → 喇叭按钮（`data-speak="word"`）。
6. 一个结果都没有时输出 `.empty` 空态（🔍 + 「没有找到匹配的单词」）。

**`tagHtml(id)`（1264–1269）**：三档标签 `tag-known 已掌握`（绿）、`tag-learning 学习中`（红）、`tag-new 未学`（灰）。

### 6.3 事件

- `#searchInput` 的 `input`（1329–1332）：更新 `browseQuery` 后整表重渲染（`type="search"`，无防抖，351 条规模下即时渲染无压力）。
- `#browsePills` 点击委托（1333–1338）：`[data-bcat]` → 更新 `browseCat` → 重渲染。
- `#browseList` 点击委托（1339–1343）：先判 `[data-speak]`（朗读，不冒泡去开弹窗），再判 `[data-open]` → `openModal(id)`。

---

## 7. 详情弹窗

### 7.1 结构

`#overlay`（`.overlay` 固定全屏遮罩，默认 `display:none`，`.open` 时 `flex` 居中）内含 `.modal`：关闭按钮、图标、单词、音标、中文、例句框、整行「朗读单词」按钮（`#mSpeakBtn`）、「标记为」分段控件（`#mSeg`，三个 `data-st` 按钮：`new` / `learning` / `known`）。

### 7.2 逻辑

| 函数/事件 | 行号 | 行为 |
|---|---|---|
| `openModal(id)` | 1348–1364 | 查 `WORD_MAP[id]`，无则返回；记 `modalId`；填 6 个字段；`refreshModalSeg()`；遮罩加 `.open`、`aria-hidden=false`；`body.style.overflow='hidden'` 锁滚动 |
| `closeModal()` | 1365–1370 | 反向清理，`modalId=null` |
| `refreshModalSeg()` | 1371–1377 | 按 `state.status[modalId] || 'new'` 给对应按钮加 `.on`（三段各有不同配色） |
| `#modalClose` 点击 | 1378 | 关闭 |
| `#overlay` 点击 | 1379 | 仅当 `e.target === overlay`（点遮罩空白，不是点弹窗本体）时关闭 |
| `#mSpeakBtn` 点击 | 1380–1382 | `speak(word, 按钮)`，按钮有 `speaking` 动画 |
| `#mSeg` 点击委托 | 1383–1393 | `setStatus(modalId, data-st)` → `refreshModalSeg()` → `updateHeader()` → `renderBrowse()` / `renderMistakes()` / `renderProgress()` → 若学习会话进行中再 `renderPills()` |

弹窗既是「查看详情」也是「手动改状态」的入口；改状态后不关闭弹窗，便于连续操作。

---

## 8. 错词本

**`renderMistakes()`（1396–1427）**：整体重写 `#mistakesWrap`。

- 空态：`✨ 错词本还是空的` + 副文案说明来源。
- 非空：`list-head`（「共 N 个还没记牢的词，按错误次数从多到少排列」+ `#startMistakeBtn` 主按钮「开始复习错词」）+ `.word-list` 行。
- 每行（`data-open`）：emoji 图标 → 单词/音标 → 中文 · 主题名 → `<span class="wrong-cnt">错 N 次</span>` → `ghost-btn`「已掌握」（`data-know="id"`）→ 喇叭按钮（`data-speak`）。`N = state.wrong[id] || 1`。

**点击委托 `#mistakesWrap`（1429–1444）**，优先级从高到低：
1. `[data-speak]` → 朗读；
2. `[data-know]` → `setStatus(id,'known')` → `updateHeader()` → `renderMistakes()` → `renderProgress()` → `toast('已标记为掌握，移出错词本')`；
3. `#startMistakeBtn` → `startMistakes()`；
4. `[data-open]` → `openModal(id)`。

排序依据、空态、计数全部来自 `mistakeWords()` / `state.wrong`，没有单独的错词存储。

---

## 9. 进度页

**`renderProgress()`（1447–1497）**：整体重写 `#progressWrap`，结构三块：

1. **四个指标卡** `.metrics`：总词数、已掌握、学习中、未学，数值来自 `counts()`；颜色由 `.metric.total/.known/.learning/.new` 控制。
2. **掌握度面板** `.panel`：
   - 总体掌握度 `pct = Math.round(known / total * 100)`，右上角百分比 + 8px 高的进度条。
   - 「各主题进度」网格 `.prog-grid`（双列）：按 `CAT_ORDER` 逐主题统计 `known` / `learning` / `fresh` 与该主题百分比，输出标题行（圆点 + 中文 + 英文 + 「已掌握 x / n（p%）」）、主题色进度条、副文案「学习中 a · 未学 b」。**每主题单独遍历 `CAT_WORDS[key]`，与全局统计互不依赖。**
3. **重置面板** `.panel`：说明文案 + `data-act="reset"` 危险按钮「重置全部学习进度」。

**重置逻辑（`#progressWrap` 点击委托，1499–1512）**：
`window.confirm('确定要清空全部学习进度吗？…')` 通过后 → `state.status = {}`、`state.wrong = {}` → `saveState()` → `session = null` → `updateHeader()` → `renderProgress()` → 若正在学习视图则 `startCategory(state.lastCat)` 重建空进度会话，否则 `renderPills()` → `toast('学习进度已重置')`。`lastCat` **不清**，保留上次主题偏好。

---

## 10. 交互基础设施

### 10.1 视图切换 `switchView(v)`（1049–1062）

- `v ∈ 'study' | 'browse' | 'mistakes' | 'progress'`，对应 `#view-<v>` 的 `.active` 类；Tab 按钮按 `data-view` 切 `.active`。
- 四个 `if` 按目标视图调用对应 `render*()`（**每次进入都重渲染**，保证数据新鲜）。
- 最后 `window.scrollTo({ top: 0, behavior: 'smooth' })`。
- `#tabs` 点击委托（1064–1069）：`closest('.tab')` → `switchView(t.dataset.view)`。其中 1067 行是一句无副作用的占位判断（`/* 照常进入 */`），可删。

### 10.2 Toast（1001–1008）

`toast(msg)` 写 `#toast.textContent`、加 `.show`（CSS 过渡淡入上移），2.2 秒后自动移除；连续调用 `clearTimeout` 复用同一个计时器。

### 10.3 朗读（1010–1045）

- **语音列表**：`loadVoices()` 调 `speechSynthesis.getVoices()` 存入 `voices`；部分浏览器首次返回空，监听 `voiceschanged`（优先 `addEventListener`，失败回退 `onvoiceschanged`）再加载。
- **选音 `pickVoice()`**：过滤 `lang` 以 `en` 开头 → 优先 **美式且名字像高质量音色**（`natural | google us | aria | jenny | guy | zira | david | samantha`）→ 退而求其次任意 `en-US` → 再退任意英语 → 都没有返回 `null`。
- **`speak(text, btn)`**：
  1. 无 `speechSynthesis` → `toast('当前浏览器不支持语音朗读')`；
  2. 先 `synth.cancel()` 打断上一次朗读（避免排队）；
  3. `new SpeechSynthesisUtterance(text)`，`lang='en-US'`、`rate=0.9`、有可用语音就挂上；
  4. 传了 `btn` 就加 `.speaking` 类（CSS 呼吸圈动画），`onend` / `onerror` 里移除；
  5. `synth.speak(u)` 异常 → `toast('朗读失败，请再试一次')`。
- 只在 4 个地方被调用：学习卡正面/背面喇叭（`#cardEl` 委托）、词库行喇叭（`#browseList` 委托）、错词行喇叭（`#mistakesWrap` 委托）、弹窗「朗读单词」。

### 10.4 全局键盘（1514–1532）

```text
keydown
 ├─ Esc 且弹窗开着 → closeModal()，结束
 ├─ 弹窗开着 → 忽略其余按键
 ├─ 焦点在 INPUT / TEXTAREA → 忽略
 ├─ 当前不在学习视图 / 无会话 / 本轮已结束 → 忽略
 ├─ 空格 或 Enter：若焦点在 button 上直接放过（让按钮自己响应），否则 preventDefault 并 toggleFlip()
 ├─ '1' 或 ← ：preventDefault，mark('learning')
 └─ '2' 或 → ：preventDefault，mark('known')
```

### 10.5 事件绑定清单

| 元素 | 事件 | 方式 | 行号 |
|---|---|---|---|
| `#tabs` | click | 委托 `.tab` | 1064 |
| `#catPills` | click | 委托 `[data-cat]` | 1111 |
| `#cardEl` | click | 委托 `[data-speak]`，其余翻面 | 1238 |
| `#btnAgain` / `#btnKnown` | click | 直接绑定（先 blur） | 1243–1244 |
| `#studyDone` | click | 委托 `[data-act]` | 1246 |
| `#searchInput` | input | 直接绑定 | 1329 |
| `#browsePills` | click | 委托 `[data-bcat]` | 1333 |
| `#browseList` | click | 委托 `[data-speak]` / `[data-open]` | 1339 |
| `#modalClose`、`#mSpeakBtn` | click | 直接绑定 | 1378、1380 |
| `#overlay` | click | 点空白关闭 | 1379 |
| `#mSeg` | click | 委托 `[data-st]` | 1383 |
| `#mistakesWrap` | click | 委托（4 级优先级） | 1429 |
| `#progressWrap` | click | 委托 `[data-act="reset"]` | 1499 |
| `document` | keydown | 直接绑定 | 1515 |

列表类区域全部用**事件委托**，所以 `innerHTML` 整块重写后不需要重新绑事件；这是全站能用「重渲染」这种简单模式的关键。

### 10.6 启动（1534–1537）

```js
updateHeader();
startCategory(state.lastCat);
```

`startCategory` 内部会 `renderStudy()` → 渲染胶囊、卡片、进度条，因此启动时只这两行。首屏直接落在上次学的主题（默认蔬菜）的第一张卡。

---

## 11. CSS 说明

### 11.1 设计变量（9–22）

| 变量 | 值 | 用途 |
|---|---|---|
| `--bg` / `--surface` | `#F7F7F4` / `#FFFFFF` | 页面底色 / 卡片面 |
| `--ink` / `--muted` / `--faint` | `#1C2126` / `#6E747C` / `#9AA0A6` | 正文 / 次要 / 弱提示 |
| `--line` / `--line-soft` | `#E5E5E0` / `#F0F0EC` | 边框 / 行分隔 |
| `--accent` / `--accent-soft` | `#2F7A5B` / `#E8F2ED` | 主色（绿）：主按钮、已掌握、进度条 |
| `--warn` / `--warn-soft` | `#C25B45` / `#FBEEEB` | 提醒色（红）：还不熟、错词 |
| `--radius` | `14px` | 通用圆角 |

### 11.2 区块与关键类

| 区块 | 行号 | 关键类与要点 |
|---|---|---|
| 基础 | 23–33 | `box-sizing`、`[hidden] { display:none !important }`（配合 JS 的 `.hidden`）、系统字体栈 |
| 头部 | 35–81 | `.top` 粘性定位 + 毛玻璃（`backdrop-filter`）；`.tabs` 胶囊导航；`.tab.active` 白底浮起；`.badge` 错词角标 |
| 布局 | 83–87 | `main` 最大 1000px；`.view` 默认 `display:none`，`.active` 显示并 `fadeUp` 入场 |
| 主题胶囊 | 89–103 | `.cat-pills` 居中换行；`.pill` 白底细边；`.pill .dot/.cnt` 圆点与计数 |
| 学习 | 105–200 | `.card-scene { perspective:1600px }`；`.card` 高 400px、`preserve-3d`、`.55s` 翻转；`.face` 绝对定位 + 背面隐藏；`.face.back { rotateY(180deg) }`；`.speak` 圆形按钮 + `.speaking` 呼吸动画；`.done` 完成卡 |
| 词库 | 202–253 | `.toolbar`（搜索 + 筛选）；`.word-row` 行；`.row-emoji` 图标方块；`.tag-*` 三态标签；`.empty` 空态 |
| 错词本 | 255–275 | `.list-head`、`.btn-primary`、`.ghost-btn`、`.wrong-cnt` |
| 进度 | 277–313 | `.metrics` 四列网格（≤720px 两列）；`.metric` 大数字；`.panel`；`.prog-grid` 双列（≤720px 单列）；`.danger-link` |
| 弹窗 | 315–360 | `.overlay` 固定遮罩 + `.open`；`.modal` 弹出动画 `pop`；`.seg` 三段分段控件，`.on[data-st=…]` 分别着色 |
| Toast | 362–369 | 底部居中，`.show` 显隐 |
| 响应式 | 371–392 | ≤720px：收窄边距、卡片加高到 420px、隐藏 `.brand-sub` / `.stat` / `.kbd-hint` / `.row-ipa`、网格降列、隐藏 iPad 序号；≤420px：再隐藏品牌名、压缩 Tab 内边距 |

### 11.3 主题色的注入方式

主题色不在 CSS 里逐类定义，而是 JS 内联 `style`：
- 激活胶囊：`style="border-color:c.color;background:c.tint;color:c.color"`（`renderPills` 1096 行、`renderBrowsePills` 1279 行）；
- 图标底色：`style="background:c.tint"`（词库行、错词行、弹窗图标）；
- 进度条：`<i style="width:p%;background:cat.color">`；
- 圆点：`<span class="dot" style="background:c.color">`。

改主题配色只需改 `CATS` 里那一行。错词复习胶囊与重置按钮这类固定语义的用 `--warn` / `--accent` 变量。

---

## 12. 扩展指南

### 12.1 新增主题

1. `CATS` 加一行 `key: { name, en, color, tint }`（key 用小写英文，避免与已有键冲突；不要把 key 命名成 `__mistakes`，那是内部保留值）。
2. `CAT_ORDER` 里把 key 放到想要的展示位置。
3. `WORDS` 末尾追加该主题的词条，`cat` 填新 key，`id` 前缀自定且全局唯一。
4. 跑 README 里的两段校验脚本，浏览器刷新确认：学习页胶囊、词库筛选与分组、进度页网格都应自动出现新主题（**渲染代码不用改**）。

### 12.2 新增/修改词条

- 追加新 `id`，不要改已有 `id`（改 id = 丢那一条的学习进度）。
- 文案避免 `<`、`>`、`&`（见 §13 第 1 条）；中文释义多义用「；」。
- 若改动已上线，推送到 `main` 会自动触发 Pages 重新发布（`.github/workflows/pages.yml` 监听 `wordcards/**`）。

### 12.3 给词条加字段（例如词性 `pos`）

1. `WORDS` 每条补 `pos`（或写脚本批量补，缺省用空串）。
2. 展示位置任选：学习卡背面（`renderStudy` 里给 `#bCn` 前加节点）、词库行（`renderBrowse` 的 `.row-cn` 拼接）、弹窗（`openModal` 填字段）。
3. 注意 `loadState` 不关心词条字段，只关心 `status/wrong` 的 id，所以**不用改持久化**。

### 12.4 新增一种学习模式（如小测验）

现有代码预留的接入点：

- **卡组**：复用 `session` 结构，新增 `mode` 值（如 `'quiz'`），`deck` 放题目或单词 id；`renderStudy` 目前只区分 `category` / `mistakes` 两处文案（1159、1163、1182 行），需要为 `quiz` 加分支。
- **出题数据**：`CAT_WORDS[cat]`、`WORD_MAP[id]`、`CATS` 都在闭包内，新函数写在 IIFE 里即可直接用；干扰项可从同主题随机取。
- **提交答案**：参照 `mark()` 更新状态并 `renderStudy()`；若要做错题统计，沿用 `setStatus(id,'learning')`。
- **入口**：在 `#catPills` 旁加按钮或在 `switchView` 加第五个视图（`#view-quiz` + `.tab[data-view="quiz"]`，`switchView` 里补一句 `if (v==='quiz') renderQuiz()`）。
- **注意**：新的 `mode` 若参与 `session.mode === 'mistakes'` 的判断，需要一并检查 `renderPills`、`renderStudy` 中所有 `mode === 'mistakes'` 分支。

### 12.5 新增第五个视图（以「设置」为例）

1. HTML：`<section class="view" id="view-settings"><div id="settingsWrap"></div></section>`，`#tabs` 加 `<button class="tab" data-view="settings">设置</button>`。
2. JS：`switchView()` 里补 `if (v === 'settings') renderSettings();`。
3. 写 `renderSettings()` 并在其中用事件委托绑定 `#settingsWrap`。
4. 样式：沿用 `.panel`、`.btn-primary` 等现有类即可。

---

## 13. 已知怪癖与注意事项（改代码前先看）

1. **词条文本直接进 `innerHTML`**：`renderBrowse` / `renderMistakes` / `renderPills` / `openModal` 部分字段是 `textContent`，但列表行是拼字符串。词条里如果出现 `<img onerror=…>` 之类的字符会注入 DOM。当前词库为自控数据所以安全；若以后接受用户导入词库，必须转义。
2. **会话 `deck` 是快照**：一轮开始后增删词、改状态都不会改变手里这组的顺序与成员；错词复习中途把词标成「已掌握」，它仍会在这轮里出现，只是下一轮组卡时消失。
3. **进度条滞后半拍**：宽度用 `idx / total`，在当前卡判定**之前**绘制，所以看第一张时是 0%，最后一张仍是 (n-1)/n，判完直接跳完成页。
4. **`mark()` 的双重 save**：`'learning'` 分支里 `setStatus` 已 `saveState()` 一次，外面 `n>0` 时又保存一次（无害）。
5. **重复渲染**：`renderStudy()` 开头 `renderPills()`，完成分支里又调一次；`mark()` 末尾还挂着三句按 `view` 判断的其它视图重渲染（学习视图下不会命中，见 §4.6）。因为都是写 `innerHTML` 且规模小，性能无感，但读代码时别以为有 bug。
6. **函数命名不一致**：`mistakWordsCount()`（少 e，1071 段）、`mistakeWords()`（978 行）并存；`switchView` 里 1067 行有句无操作判断。可整理但注意全局替换。
7. **`setStatus` 不刷新 UI**：任何直接调用它的地方（弹窗、错词本）都必须自己调 `updateHeader()` 与对应 `render*()`，漏了会出现「数据变了界面没变」。`mark()` 内部那一串渲染就是为此补的。
8. **`session.done` 后快捷键整体失效**：键盘处理器一开始就判 `session.done` 返回；完成页按钮要用鼠标/触摸或 Tab 聚焦后回车。
9. **空词性/空字段**：渲染不做空值判断，`WORDS` 任一字段缺失会在界面上显示 `undefined`；新增词条务必 8 字段齐全。
10. **`localStorage` 键名带版本 `_v1`**：以后若改 `state` 结构，建议升为 `_v2` 并在 `loadState` 里做迁移，或直接丢弃旧数据。
11. **没有响应式框架**：除这套手写渲染外没有数据绑定，任何 `innerHTML` 重写都会替换掉该容器内的全部子节点（包括动态生成的按钮），所以**事件一律委托在不会被整体重写的父容器上**（如 `#browseList`、`#mistakesWrap`、`#progressWrap`、`#studyDone`），不要给动态生成的按钮直接 `addEventListener`。
12. **外部依赖仅一个**：`<head>` 第 7 行的统计脚本是唯一外部请求，失败不影响功能；删除它不影响任何逻辑。

---

## 14. 调试与验证

### 14.1 本地运行

```bash
python -m http.server 8080 --directory wordcards
# http://localhost:8080
# 直接双击 index.html 也可（Chrome/Edge 对 file:// 的 localStorage 与语音均正常）
```

### 14.2 控制台常用检查

```js
// 查看当前保存的状态
JSON.parse(localStorage.getItem('wordcards_state_v1'))
// 手动给某词打标记后刷新
localStorage.setItem('wordcards_state_v1', JSON.stringify({ status:{ v1:'learning', j1:'known' }, wrong:{ v1:3 }, lastCat:'jobs' }))
// 清空
localStorage.removeItem('wordcards_state_v1')
```

所有函数都在 IIFE 里，**控制台拿不到 `renderStudy` 等内部函数**；调试渲染请用界面操作或临时在文件末尾 `window.__dbg = { renderStudy, state, session }`（调试完记得删）。

### 14.3 改动后的回归清单

| 场景 | 预期 |
|---|---|
| 首开页面 | 顶部「已掌握 0 / 351」，学习页停在蔬菜第 1 张，进度条 0% |
| 点卡片/空格 | 翻面看到中文与例句；再点翻回 |
| 点「还不熟」 | 进下一张，错词本角标 +1；错词本出现该词且「错 1 次」 |
| 同词再次「还不熟」 | 错词本里该词排更前，「错 2 次」 |
| 点「认识了」 | 进下一张，顶部已掌握 +1；词库行标签变「已掌握」 |
| 学完一轮 | 出现完成页；「再学一轮」按新状态重新组卡；「去词库看看」跳词库 |
| 词库搜索 `tomato` / `番茄` | 只命中对应词；无结果显示空态 |
| 弹窗改状态为「未学」 | 弹窗分段切到未学；顶部、词库、进度同步；错词本移除该词 |
| 错词本「开始复习错词」 | 学习页进入错词模式，胶囊高亮「错词复习」 |
| 进度页重置 | 弹确认框 → 确定后所有统计归零，学习页回到上次主题第一张 |
| 删掉某个词条后刷新 | 该词的旧记录被忽略，统计数不虚高 |
| 窄屏（≤720px） | Tab 不换行溢出、卡片 420px 高、进度网格单列 |

### 14.4 发布前检查

1. `node --check` 校验脚本语法（做法见 README「如何扩充词库」）。
2. 词条检查脚本：总数、id 唯一、8 字段齐全、音标 `/…/`、`cat` 都在 `CATS` 与 `CAT_ORDER` 中。
3. `git add` + 按约定写提交信息；推送 `main` 后在 Actions 看 Pages 工作流是否成功。
4. 打开 <https://alix2214.github.io/wordcards/> 强刷确认。

---

*文档最后更新：2027-01-01 · 对应源码版本：`wordcards/index.html` 1540 行（提交 `c5c19a3` 之后）*
