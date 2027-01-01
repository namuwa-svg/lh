---
name: brunch-series-manager
description: Fast lookup, incremental sync, and Brunch-format manuscript preparation for 온형근 (@namuboss) Korean garden heritage serializations (`한국정원문화 답사` and `06시의 경지로 읽는 한국정원문화`). Use when checking whether a garden/site is already published on brunch.co.kr/@namuboss, updating the catalog in namuwa-svg/lh, or adapting Maily/Lafent/Wolgan drafts into ready-to-publish Brunch episodes.
---

# Brunch Series Manager (`@namuboss` 한국정원문화 연재 관리)

## Key Locations & Channels
- **Master Catalog (local, instant lookup):**
  - `namuwa-svg/lh/brunch/catalog.json`
  - `namuwa-svg/lh/brunch/catalog.md`
- **Brunch Profile:** `https://brunch.co.kr/@namuboss` (`@@G9a`, 온형근 / II나무와함께II)
- **Completed Brunch Book (30 chapters):** `https://brunch.co.kr/brunchbook/kochla01` (`한국정원문화 답사`)
- **Active Magazine (ongoing):** `https://brunch.co.kr/magazine/dal-a` (`06시의 경지로 읽는 한국정원문화`)
- **Maily Newsletter:** `https://maily.so/namuwa` (`월간 조경헤리티지`)

---

## Workflow 1: Fast Site / Duplicate Lookup (1–2 seconds)
When the user asks whether a specific garden/site (e.g., `종학당 원림`, `소쇄원`, etc.) is already on Brunch:
1. **Read `namuwa-svg/lh/brunch/catalog.json` (or `catalog.md`) FIRST.** Never launch a full browser scroll of all 366+ posts on `@namuboss`.
2. Check both `series.kochla01.episodes` (30 completed chapters), `series["dal-a"].episodes` (ongoing magazine), and `series["dal-a"].planned`.
3. Report immediately:
   - Whether the site exists (with exact series, episode number, title, subtitle, and URL if found),
   - If absent, the next episode number in `06시의 경지로 읽는 한국정원문화` and total unique garden site count.
4. **Only if** the user asks to verify live recent publications since `meta.last_full_audit` (or if `catalog.json` may be stale), run **Workflow 2 (Incremental Sync)** against `https://brunch.co.kr/magazine/dal-a` only.

---

## Workflow 2: Incremental Catalog Sync (Fast Live Refresh)
Only check the top of the ongoing magazine — do NOT re-audit completed `kochla01` or scroll all 366 profile posts unless explicitly requested:
1. Inspect `https://brunch.co.kr/magazine/dal-a` (only the newest episodes above the highest `post_id` recorded in `catalog.json`).
2. Add any newly published episodes to `series["dal-a"].episodes`, remove matching entries from `planned`, update `meta.unique_garden_sites_published`, `works[0].count`, and `meta.last_full_audit`.
3. Keep `brunch/catalog.json` and `brunch/catalog.md` strictly in sync.

---

## Workflow 3: Brunch Manuscript Editing & Adaptation (`06시의 경지로 읽는 한국정원문화`)
When preparing a manuscript (adapting an existing Maily/Lafent/Wolgan article or drafting anew):

### 1. Source Discovery
- Check `namuwa-svg/lh/maily/` and `namuwa-svg/lh/wolgan/` for existing image assets or post IDs (e.g., `maily/<post_id>/`).
- If a Maily post ID is found, retrieve the full verbatim source from `https://maily.so/namuwa/posts/<post_id>` before editing so the author's voice, classical citations, and poem are preserved faithfully.

### 2. Brunch Editorial Structure & Styling (`@namuboss/510` & `@namuboss/480` standard)
- **Main Title (`H1`):** Poetic / philosophical thesis capturing the garden's aesthetic essence (e.g., `정수루 호연지기에서 비롯된 문중 교육의 조경 미학`).
- **Subtitle:** `<지역명> <원림/누정명>` without episode numbers (e.g., `논산 종학당 원림`).
- **Tags (max 3 on Brunch):** Choose up to 3 core tags aligning with `#전통조경`, `#한국정원답사`, `#시경`, and `#<지역+원림명>`.
- **Section Headings (`H2`):** Bold + Green (`#16b06d`).
- **Emphasis & Hanja:**
  - Bold key thesis sentences at paragraph openings/closings.
  - Parenthetical/bracketed Hanja colored teal (`#12887a`).
- **Classical Poetry / Chinese Quotations:**
  - Line format: `한자독음(漢字), 한글번역` (line color orange `#f89009`, Hanja inside parentheses teal `#12887a`).
  - Attribution line (orange `#f89009`): `-저자, 「작품명」, 『문집명』, 출전.`
  - Inline quotes: `“번역문”[漢字原文]`.
- **Original Poem (`시경`):** Preserve exact line breaks and stanzas; separate clearly from accompanying prose commentary (`<온형근의 시의 상상도>` slot if applicable).
- **Image Captions:** `<대상/장소> – <설명> (YYYY.MM.DD.)` with explicit insertion slots and source URLs/paths.
- **Membership Paywall Cut Point:** Recommend a natural section break after ~3,000–5,000 characters (consistent with recent membership episodes in `dal-a`).
- **Footer Block:**
  - External links (Maily / Lafent / YouTube as relevant).
  - Author credit: `(온형근, 시인::조경학박사, 한국정원문화콘텐츠연구소[茶敦])`
  - Standard blurb: `『월간::조경헤리티지』는 한국정원문화를 새로운 시각으로 당대의 삶에서 향유할 수 있는 방안을 찾습니다. 다양한 접근 방법으로 짧은 단상과 긴 글을 포함하여 발행합니다. 감성적이고 직관적인 설계 언어를 창발創發합니다. 진행하면서 더 나은 콘텐츠를 개발하고 생산하면서 주체적, 자주적, 독자적인 방향을 구축합니다.`

### 3. Proofreading Checklist (Before Delivery)
- Remove any stray draft caption markers (e.g., `[사진 08]...`) duplicated above images.
- Check for repeated explanatory sentences across adjacent paragraphs.
- Verify every Hanja reading (음독) in classical poems matches the Chinese character (e.g., `衰` = `쇠`).
- Verify historical/architectural terms (e.g., `흥학(興學)`, dates, names) and Korean particle/spacing accuracy (`『월간::조경헤리티지』는`).
- List all edits transparently in an editing summary so the author can accept or revert any change.
- Deliver the complete copy-paste-ready manuscript as a Markdown artifact (`UserFacing: true`).
