---
name: nikke-advise-import
description: Add a new character or update existing characters in the NIKKE advise/conversation database for the repository, filling zh_CN/en/ja from gamekee, nkas, and gamewith. Use when the user wants to add or refresh a character's advise/conversation options or a specific language for advise data, e.g. 新增角色咨询选项, 更新xx的好感度对话, 导入xx的咨询数据, fill/update the advise answers for a character, sync en/ja advise data.
---

# Nikke Advise Data Import

## Overview

Keeps `data/nikke_advises_i18n.json` (the single source of truth for in-game
advise/conversation answers, versioned in this repository) in sync with three external
sources. Each advise entry holds all five locales together and shares one row index whose
baseline order comes from zh_CN.

The runtime DB `dist/advise.db` is a derived artifact built by `scripts/build_advise_db.py`;
the importer is `scripts/import_advise.py`. Both are repo-level tools (pure stdlib, any
Python 3.12, paths anchored to the repo root). Download dumps land in gitignored `cache/`.
Publishing means copying `dist/advise.db` over ok-nikke's `assets/db/advise.db` (sibling
checkout `../ok-nikke`) and committing it there — ok-nikke only consumes the DB.

## Sources (order and structure differ per source)

| Locale | Source | Type | Lookup | Good/bad |
|---|---|---|---|---|
| zh_CN | gamekee 角色条目（新旧两代并存，见下） | single page | 旧版数字内容 id / v3 codex 短 id | 120好感度(good)/100好感度(bad)，顺序=基准 |
| en | nkas 全量 JSON `https://nkas.pages.dev/nk_data/advise-answers.json` | full dump | English char name | 源已分 goodanswer/badanswer |
| ja | gamewith 全量页 `https://gamewith.jp/nikke/article/show/411638` | full dump | Japanese char name | 每条自带 ◯ 可选；标「調査中」时回退本地文本反推 |

zh_TW has no external source here (recent characters keep it empty); ko has none at all.

### gamekee 新旧两代条目（zh_CN）

GameKee 正在从旧 wiki 页面迁移到 v3 图鉴，两套页面并存，importer 按定位串自动识别：

- **旧版**：`https://www.gamekee.com/nikke/<数字内容id>`，内容 JSON 的 `baseData` 表格有「好感度对话」，明确分 120/100。
- **v3**：`https://v3.gamekee.com/nikke/codex/<6位短id>`（如 `j03jn3`），对应接口
  `/api/games/nikke/catalog-entries/<短id>?view=detail`，数据在
  `entry.detail.profile.counseling[]`：每期咨询一条，`points=120` 的记录是 good、`points=100` 是 bad。
  v3 没有独立「问题」字段，importer 取选项前角色连续台词中第一句问号句，否则最后一句作 prompt。
  这是既定规则：抽到陈述句（如「嗯嗯，原来是圣诞蛋糕啊。」）也直接采用，不逐条润色、不询问用户。

新角色通常只存在于 v3，老角色多半仍在旧版；同一角色迁移后两套 id 完全不同（例：红莲：弑神
旧 `727427` → 新 `ick4xz`）。v3 详情里的 `nikkeLegacy.comparisonReview.legacyUrl` 保留旧页面地址，
可据此新旧对照。**两代都要能取**：数字 id 走旧接口，短 id / 页面 URL 走 v3。

## When to use / ask first

Before importing, confirm (or infer with a stated assumption):
- **Action**: add a brand-new character vs. update/fill an existing character's language.
- **Character**: best given as the zh_CN name, English name, or 1-based index (`--char`).
- **Locales**: zh_CN and/or en and/or ja. zh_TW/ko are not covered by this skill.

If the character is new: first create it with zh_CN (gamekee), then optionally fill en and ja.
If only a language is stale: refresh that locale (single character or `--all`).

## Workflow

All scripts anchor their paths to the repo root, so they run from any working directory.
The importer defaults to dry run; nothing is written until `--apply`.

### 1. Add a new character (zh_CN baseline)

```powershell
# 旧版：数字内容 id
python scripts\import_advise.py zh_CN 719742 [--at 麦斯威尔：平凡技师]
# v3：codex 短 id 或整条页面 URL 都行
python scripts\import_advise.py zh_CN j03jn3
python scripts\import_advise.py zh_CN "https://v3.gamekee.com/nikke/codex/j03jn3"
```

The `--at` anchor is optional; characters default to the end. New characters usually have no
旧版 page — use the v3 short id from the page address.

If gamekee's CDN blocks Python's urllib (旧版 CDN 会返回 HTTP 567), the importer automatically
retries with the system `curl.exe` (TLS fingerprint differs) — 无需手工。只有 curl 也失败时才走
离线通道，把 JSON 保存到 `cache/` 后 `--file` 导入：

```powershell
# 旧版：detail API 给出 content_cdn（api-cdn.gamekee.com/wiki2.0/pro/1253/content/<id>.json）
curl.exe -s -o cache\<id>.json "<content_cdn URL>" -H "User-Agent: Mozilla/5.0 ... Chrome/120 Safari/537.36" -H "Referer: https://www.gamekee.com/"
python scripts\import_advise.py zh_CN 719742 --file cache\<id>.json

# v3：直接保存接口返回的 JSON
curl.exe -s -o cache\<短id>.json "https://v3.gamekee.com/api/games/nikke/catalog-entries/<短id>?view=detail" -H "User-Agent: Mozilla/5.0 ... Chrome/120 Safari/537.36" -H "Referer: https://v3.gamekee.com/nikke/codex/<短id>"
python scripts\import_advise.py zh_CN <短id> --file cache\<短id>.json
```

Only if curl also fails, ask the user to save the JSON from the browser and use `--file`.
v3 接口对突发请求会短暂返回 `404 ROUTE_NOT_FOUND`（限流伪装），importer 已内置退避重试；
仍失败就等几十秒再试。

### 2. Fill / refresh English

```powershell
python scripts\import_advise.py en "Drake: Great Villain"
python scripts\import_advise.py en --all
```

新角色刚建时 en 名为空，用 `--char` 指定中文名/序号并显式给出源名；`--apply` 时若该语言
角色名为空，importer 会用源名自动补上（否则 build 会因「有译文但角色名为空」报错）：

```powershell
python scripts\import_advise.py en Sky --char 思凯
```

新角色无本地译文可对齐，dry run 会按源顺序回填（仅当条目数相同），**务必逐条核对语义**
后再 `--apply`。

### 3. Fill / refresh Japanese

```powershell
# 日文直接传参在 Windows 控制台易乱码，优先用英文名/序号定位：
python scripts\import_advise.py ja --char "Drake: Great Villain"
python scripts\import_advise.py ja --all
```

新角色同理用 `--char` + 源名（`python scripts\import_advise.py ja スカイ --char 思凯`）；
日文源顺序通常与 zh_CN 不同，且新角色没有本地译文可反推 good/bad，需要用 `--map`
逐条给出「源序号:目标序号A/B」。先按语义对照 zh_CN 的 prompt/good/bad 排好映射再写。

### 4. Cross-validate before applying

- Inspect the dry-run output (`[源NN -> 条目NN]` diffs plus the good side for ja).
- The three sources use different internal orders; alignment is by text, never by index.
  Many entries share an identical question text (e.g. two `"What should I do?"`), so the
  importer matches on (prompt, good, bad) → (good, bad) → prompt, in that order.
- v3 的 prompt 是按规则从咨询脚本抽的（首句问号句，否则最后一句），可能与旧表的人工改写不同；
  与旧页面/旧数据对照时以 good/bad 为准。抽到陈述句属正常结果，直接采用，不要询问是否调整。
- Verify semantics rather than trusting position: some en questions are fragments (only the
  trailing half-sentence), ja good/bad may be inferred from the local text when the source lacks ◯.
  gamewith uses `<br>`/`<span>` inline markup; the importer normalizes it (tags stripped, `<br>`→newline).
- If a brand-new character has empty target-locale text and cannot align automatically, run once
  to see the对照 (prompt/options in source vs. the target entry), then give the mapping:
  en `--map "1:4,2:8"`；ja `--map "1:4A,2:8B"` (A/B = which option is good).
- Then write with `--apply`.

### 5. Validate and rebuild the runtime DB

```powershell
python scripts\build_advise_db.py
```

This validates (all 5 locale keys present, uniform 20-entry count, zh_CN names unique) and
atomically regenerates `dist/advise.db`. Skip only if the user asked for the JSON alone, and
say so explicitly.

### 6. Publish to ok-nikke

```powershell
Copy-Item dist\advise.db ..\ok-nikke\assets\db\advise.db
```

Then commit the DB in ok-nikke (its tests query the real file, and the app ships it).

### 7. Report

List which characters changed and which locales are still empty. Optionally refresh the derived
name table with `python scripts\gen_name_table.py` (regenerates `data/character_names.md`).

## Rules

- The i18n JSON is the source of truth; build the DB from it, never edit the DB directly.
- zh_CN 两代 gamekee 都要可用：数字 id 走旧 `baseData` 表格，短 id / URL 走 v3 `profile.counseling`；
  不要假设旧页会全部迁移或全部保留。
- v3 的 good/bad 只认 `points`（120/100），不要用选项先后顺序猜。
- v3 prompt 抽取规则固定（首句问号句，否则最后一句），抽到陈述句也照用；不要为此询问用户、不要手工润色。
- Copy source text verbatim: do not translate, paraphrase, or "complete" fragmentary prompts.
  Keep original punctuation (⋯、～、…、newlines in en/ja). zh_CN text is de-newlined on import.
- Align by text whenever the target language already has译文; en/ja orders differ from zh_CN and
  duplicate question texts exist, so index-based fills corrupt data. 新角色目标语言全空时只能按
  源顺序回填（仅当条目数一致），必须逐条核对语义后再写。
- Cross-verify good/bad for ja when the source lacks ◯; if uncertain, ask or require `--map`.
- Default is dry run; do not `--apply` without reviewing the diff (user may also ask to review).
- Prefer `--char` (English name or index) over typing Chinese/Japanese in the console.
- Newly written characters must have 20 entries; the importer aborts otherwise.
- `last_update` is stamped automatically; no need to edit manually.
- Commit `data/` (source JSON and the generated name table); keep download dumps in gitignored
  `cache/` and never commit them; `dist/` is not committed either (rebuildable on demand).
