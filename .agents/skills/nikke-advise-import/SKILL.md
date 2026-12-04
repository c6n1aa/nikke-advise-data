---
name: nikke-advise-import
description: 维护本仓库的 NIKKE 好感咨询（advise）数据库：新增角色，或从 gamekee、nkas、gamewith 三个来源补齐、刷新 zh_CN、en、ja 的咨询选项。适用于用户提出「新增角色咨询选项」「更新某角色的好感度对话」「导入某角色的咨询数据」「补齐/同步 en、ja 咨询数据」等需求。
---

# NIKKE 咨询数据导入

## 概述

维护 `data/nikke_advises_i18n.json`（游戏内咨询/好感对话答案的唯一真源，随仓库版本管理），并与三个外部来源保持同步。每条咨询同时保存五种语言，所有语言共用同一行序号，基准顺序来自 zh_CN。

运行时数据库 `dist/advise.db` 由 `scripts/build_advise_db.py` 生成，是派生产物；导入工具是 `scripts/import_advise.py`。两者都是仓库级工具（纯标准库、任意 Python 3.12、路径锚定仓库根）。下载的数据落在已被 gitignore 的 `cache/` 目录。发布是指把 `dist/advise.db` 复制覆盖 ok-nikke 的 `assets/db/advise.db`（同级检出 `../ok-nikke`）并在那边提交——ok-nikke 只消费数据库。

## 数据来源

| 语言 | 来源 | 形态 | 定位方式 | good / bad |
|---|---|---|---|---|
| zh_CN | gamekee 角色条目（新旧两代并存，见下） | 单角色页面 | 旧版数字内容 id / v3 codex 短 id | 明确分 120 好感度（good）/ 100 好感度（bad），顺序即基准 |
| en | nkas 全量 JSON `https://nkas.pages.dev/nk_data/advise-answers.json` | 全量导出 | 角色英文名 | 源已分 goodanswer / badanswer |
| ja | gamewith 全量页 `https://gamewith.jp/nikke/article/show/411638` | 全量导出 | 角色日文名 | 每条自带 ◯ 标识；标「調査中」时回退本地文本反推 |

zh_TW 没有外部来源（近期角色保持为空）；ko 完全没有来源。

### gamekee 新旧两代条目（zh_CN）

GameKee 正在从旧 wiki 页面迁移到 v3 图鉴，两套页面并存，导入工具按定位串自动识别：

- **旧版**：`https://www.gamekee.com/nikke/<数字内容id>`，内容 JSON 的 `baseData` 表格里有「好感度对话」，明确分 120/100。
- **v3**：`https://v3.gamekee.com/nikke/codex/<6位短id>`（如 `j03jn3`），对应接口
  `/api/games/nikke/catalog-entries/<短id>?view=detail`，数据在
  `entry.detail.profile.counseling[]`：每期咨询一条，`points=120` 的记录是 good、`points=100` 的是 bad。
  v3 没有独立的「问题」字段，导入工具直接取选项前最后一句角色台词作 prompt。这是既定规则：
  不挑选问句、不逐条润色、不询问用户。

新角色通常只存在于 v3，老角色多半仍在旧版；同一角色迁移后两套 id 完全不同（例：红莲：弑神
旧 `727427` → 新 `ick4xz`）。v3 详情里的 `nikkeLegacy.comparisonReview.legacyUrl` 保留旧页面地址，
可据此做新旧对照。**两代都必须可用**：数字 id 走旧接口，短 id / 页面 URL 走 v3。

## 何时使用 / 先确认什么

导入前先确认（无法确认就说明假设再继续）：

- **动作**：新增角色，还是更新/补齐已有角色的某个语言。
- **角色**：最好用 zh_CN 名、英文名或从 1 开始的序号（`--char`）指定。
- **语言**：zh_CN 和/或 en 和/或 ja。zh_TW、ko 不在本技能覆盖范围内。

新角色：先用 zh_CN（gamekee）建条目，再按需补 en、ja。
只有某个语言过期：单独刷新该语言（单个角色或 `--all`）。

## 工作流程

所有脚本的路径都锚定仓库根，任意工作目录均可运行。导入工具默认只做试运行，不加 `--apply` 不会写入。

### 1. 新增角色（zh_CN 基准）

```powershell
# 旧版：数字内容 id
python scripts\import_advise.py zh_CN 719742 [--at 麦斯威尔：平凡技师]
# v3：codex 短 id 或整条页面 URL 都行
python scripts\import_advise.py zh_CN j03jn3
python scripts\import_advise.py zh_CN "https://v3.gamekee.com/nikke/codex/j03jn3"
```

`--at` 锚点可选，默认追加到末尾。新角色通常没有旧版页面——用页面地址里的 v3 短 id。

gamekee 的 CDN 对 Python 的 urllib 会返回 HTTP 567（旧版 CDN），导入工具会自动改用系统
`curl.exe` 重试（TLS 指纹不同），无需手工处理。只有 curl 也失败时才走离线通道：把 JSON 存到
`cache/` 后用 `--file` 导入：

```powershell
# 旧版：detail 接口给出 content_cdn（api-cdn.gamekee.com/wiki2.0/pro/1253/content/<id>.json）
curl.exe -s -o cache\<id>.json "<content_cdn URL>" -H "User-Agent: Mozilla/5.0 ... Chrome/120 Safari/537.36" -H "Referer: https://www.gamekee.com/"
python scripts\import_advise.py zh_CN 719742 --file cache\<id>.json

# v3：直接保存接口返回的 JSON
curl.exe -s -o cache\<短id>.json "https://v3.gamekee.com/api/games/nikke/catalog-entries/<短id>?view=detail" -H "User-Agent: Mozilla/5.0 ... Chrome/120 Safari/537.36" -H "Referer: https://v3.gamekee.com/nikke/codex/<短id>"
python scripts\import_advise.py zh_CN <短id> --file cache\<短id>.json
```

只有 curl 也失败时，才请用户从浏览器保存 JSON 再用 `--file`。
v3 接口对突发请求会短暂返回 `404 ROUTE_NOT_FOUND`（限流伪装），导入工具已内置退避重试；
仍失败就等几十秒再试。

### 2. 补齐 / 刷新英文

```powershell
python scripts\import_advise.py en "Drake: Great Villain"
python scripts\import_advise.py en --all
```

新角色刚建时 en 名为空，用 `--char` 指定中文名/序号并显式给出源名；加 `--apply` 时若该语言
角色名为空，导入工具会用源名自动补上（否则建库会因「有译文但角色名为空」报错）：

```powershell
python scripts\import_advise.py en Sky --char 思凯
```

新角色没有本地译文可对齐，试运行会按源顺序回填（仅当条目数相同），**务必逐条核对语义**
后再 `--apply`。

### 3. 补齐 / 刷新日文

```powershell
# 日文直接传参在 Windows 控制台易乱码，优先用英文名/序号定位：
python scripts\import_advise.py ja --char "Drake: Great Villain"
python scripts\import_advise.py ja --all
```

新角色同理用 `--char` 加源名（`python scripts\import_advise.py ja スカイ --char 思凯`）；
日文来源顺序通常与 zh_CN 不同，且目标语言没有本地译文可反推 good/bad，需要用 `--map`
逐条给出「源序号:目标序号A/B」。先按语义对照 zh_CN 的 prompt、good、bad 排好映射再写入。
若目标语言来源暂无答案（题目/选项有、◯ 未标），而本地已有该角色的其他语言完整数据，可按 §4
自行交叉验证补齐，不必等来源更新。

### 4. 写入前交叉校验

- 检查试运行输出（`[源NN -> 条目NN]` 差异，以及 ja 的 good 侧）。
- 三个来源的内部顺序不同，已有译文时必须按文本对齐，绝不能按索引。很多条目的问题文本完全相同
  （例如两条都是「今天吃什么？」），所以导入工具按（prompt、good、bad）→（good、bad）→
  prompt 的顺序匹配。
- v3 的 prompt 直接取选项前最后一句角色台词，可能与旧表的人工改写不同；与旧页面/旧数据对照时
  以 good/bad 为准，prompt 按规则抽取即可，不要询问是否调整。
- 核对语义而不是位置：有些英文问题只是后半句片段；来源缺 ◯ 时，ja 的 good/bad 会用本地
  文本反推。gamewith 使用 `<br>`、`<span>` 等行内标签，导入工具会统一处理（去标签、`<br>` 转换行）。
- 新角色导入时，某语言的选项缺失（或来源答案未标注）而本地已有该角色其他语言的完整
  prompt/good/bad 时，可自行做交叉验证补齐：同一条目在各语言中的 good/bad 必须指向同一个
  目标语言选项（good 对 good、bad 对 bad），全部条目无矛盾才可写入。此类数据属于交叉验证
  补齐，不是来源页面的标注，汇报时要注明。
- 全新角色目标语言全空、无法自动对齐时，先跑一次看对照（源与目标条目的 prompt/选项），再给出映射：
  en 用 `--map "1:4,2:8"`；ja 用 `--map "1:4A,2:8B"`（A/B 表示哪一侧是 good）。
- 确认后加 `--apply` 写入。

### 5. 校验并重建运行时数据库

```powershell
python scripts\build_advise_db.py
```

该脚本会校验（五种语言键齐全、各角色条目数一致、zh_CN 角色名唯一）并原子重建 `dist/advise.db`。
除非用户明确只要 JSON，否则不要跳过；若跳过要说明原因。

### 6. 发布到 ok-nikke

```powershell
Copy-Item dist\advise.db ..\ok-nikke\assets\db\advise.db
```

然后在 ok-nikke 提交数据库（它的测试直接查询真实文件，应用也随包发布该文件）。

### 7. 汇报

列出改动过的角色，以及哪些语言仍为空。可选：运行 `python scripts\gen_name_table.py`
刷新派生名称表 `data/character_names.md`。

## 规则

- i18n JSON 是唯一真源；数据库一律从 JSON 重建，绝不直接改数据库。
- zh_CN 两代 gamekee 都必须可用：数字 id 走旧 `baseData` 表格，短 id / URL 走 v3 `profile.counseling`；
  不要假设旧页会全部迁移或全部保留。
- v3 的 good/bad 只认 `points`（120/100），不要用选项先后顺序猜。
- v3 的 prompt 抽取规则固定：取选项前最后一句角色台词；不要挑选问句、不要手工润色、不要询问用户。
- 原样复制来源文本：不翻译、不改写、不「补全」片段式问题。保留原始标点（⋯、～、…、en/ja 的换行）。
  zh_CN 文本在导入时去掉换行。
- 目标语言已有译文时必须按文本对齐；en/ja 顺序与 zh_CN 不同且存在重复问题文本，按索引填会污染数据。
  新角色目标语言全空时只能按源顺序回填（仅当条目数一致），必须逐条核对语义后再写。
- 新角色某语言选项缺失时，若本地已有同角色其他语言数据，按 §4 交叉验证补齐；各语言结论不一致就停下询问。
- 默认试运行；未检查差异不要 `--apply`（用户也可能要求先审阅）。
- 优先用 `--char`（英文名或序号）定位，避免在控制台输入中文/日文。
- 新写入的角色必须是 20 条，否则导入工具会中止。
- `last_update` 会自动打时间戳，无需手工修改。
- 提交 `data/`（源 JSON 和生成的名称表）；下载的数据留在 gitignore 的 `cache/`，不要提交；
  `dist/` 也不提交，随时可从 JSON 重建。
