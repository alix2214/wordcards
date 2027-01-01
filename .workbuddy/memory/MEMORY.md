# 项目约定（WordCards 单词卡）

## Git 记录规则（用户明确要求）
- 每次更新后都必须做一次 Git 提交，不允许有未提交的改动留在工作区。
- 提交信息使用 Conventional Commits 前缀 + 中文摘要，例如：
  - `feat: 新增看图选词小测验`
  - `fix: 修复朗读按钮连续点击无响应`
  - `style: 调整卡片配色与圆角`
  - `docs: 更新项目约定`
  - `chore: 补充词条`
- 一次提交只做一件事，提交前先自查：
  1. 内联脚本语法：`node --check`（提取 `<script>` 内容）
  2. 词条 `id` 唯一、各分类数量与页面显示一致

## 项目事实
- 远程仓库：`origin` = https://github.com/alix2214/wordcards （2027-01-01 已改为**公开**仓库，默认分支 `main`）。
- 长期访问地址：GitHub Pages https://alix2214.github.io/wordcards/ ，由 `.github/workflows/pages.yml` 在推送 `main` 时自动发布 `wordcards/` 目录（Pages 设为 `build_type=workflow`）。
- 临时预览链接：https://wordcards-study.app.workbuddy.host/?sharecode=6UJFGUXFED （平台托管）。每次提交后执行 `git push`；远程地址不写凭据，GitHub 已停用账号密码，推送用 Personal Access Token（通过环境变量 + 临时 GIT_ASKPASS 传入，不落盘、不进 `.git/config`）。
- 交付物：`wordcards/index.html`（单文件、零依赖、双击可用）。
- 技术：原生 HTML/CSS/JS + localStorage（键 `wordcards_state_v1`）+ Web Speech API 朗读。
- 定位：成人零基础自学，风格简洁清爽。
- 当前词库：20 个主题共 351 词（蔬菜19、水果17、饮食22、动物24、身体18、服装16、家庭15、家居18、职业20、学校14、颜色12、数字13、时间16、天气16、自然18、交通20、场所19、运动20、情绪14、艺术20）。
- 主题有且仅有 `orange` 一词跨类（水果「橙子」/ 颜色「橙色」），为有意保留的多义词。
- 当前功能：翻卡学习、分类浏览与搜索、点击发音、错词本、进度统计与重置。
- 词条数据全部内联在 `wordcards/index.html` 的 `WORDS` 数组中，格式：`{ id, cat, word, ipa, cn, emoji, ex, exCn }`；新增词条时同时检查 `CATS` 与 `CAT_ORDER` 是否已包含该 `cat`。
