# Push v2.4 to GitHub / 推送 v2.4 到 GitHub

Your repo: **https://github.com/ycycycycyc/dental-cds-v2**
Live URL: **https://ycycycycyc.github.io/dental-cds-v2/**

This bundle contains everything needed to update your live demo to v2.4.

---

## ⚠ Important context

**The currently deployed version is v2.1 (29 dxs)** — what you pushed when the repo was first created. v2.2, v2.3, and v2.4 were all developed locally and never pushed.

When you push this bundle, the live demo jumps **v2.1 → v2.4** in a single deploy. That's a substantial change in user-visible content:

| | v2.1 (currently live) | v2.4 (this bundle) | Δ |
|---|---|---|---|
| Diagnoses | 29 | 80 | **+51** |
| Treatments | 65 | 182 | **+117** |
| Red flags | 11 | 21 | +10 with tiers |
| Presets | 8 | 22 | +14 |
| NHSA items | 30 | 77 | +47 |
| TX→NHSA mappings | 34 | **117** | +83 |
| References | 28 | 49 | +21 |
| Bilingual labels | ~100 each | 315 dim + 349 opt | full coverage |
| Search UX | blank search box | browseable chapter catalog | new |
| Dropdown enums | gate-derived (often 1 option) | full enum catalog (321 dims) | new |
| CN-ICD10 crosswalk | none | 74 entries | new |
| Dx scope (per_tooth/per_mouth) | partial | all 80 declared | new |
| Red flag severity_tier | none | all 21 tagged | new |

**The dentist supplement is in this bundle's parent folder** — see `Word_packet_v2.4_for_dentist/` below.

---

## What files change in this push

| File | Change |
|---|---|
| `index.html` | Browseable code + name tabs · complete bilingual labels · full dropdown enums · severity tiers · scope on all dxs |
| `README.md` | Refreshed with v2.4 stats |
| `ATTRIBUTIONS.md` | 49 refs (added 21 since v2.1) |
| `data/data.json` | Full v2.4 dataset including `dim_values` enum catalog and `dx_cn_icd10_crosswalk` |
| `data/*.tsv` | All 11 TSVs regenerated to match current source-of-truth |
| `PUSH_v2.4.md` | This file (optional to include in repo) |

---

## Recommended commit message

```
v2.4: browseable tabs + full bilingual labels + complete dropdown enums + 117/182 NHSA

- "By code" / "By name" tabs now open on full chapter-grouped catalog;
  type to filter, clear to see all 80 dxs
- 315 clinical dimensions + 349 option values now have full bilingual labels
  (previously many showed raw English snake_case in dropdowns)
- Dropdowns now declare complete value enumerations via dim_values catalog
  (fixes e.g. smoking_status showing only 1 option in v2.3)
- All 21 red flags carry severity_tier (caution vs urgent)
- All 80 dxs declare scope (per_tooth / per_mouth / per_quadrant)
- 31 new NHSA billing mappings for K00/K03/K14/K09/K11 treatments
```

---

## Quick push (assuming repo already cloned)

### Option 1 — command line

```bash
cd path/to/dental-cds-v2

# Copy files from gh-pages-v2.4/ into your local repo, replacing existing.
# Easiest: drag-replace in Finder, or:
cp -R /Users/yuji/Documents/Claude/Projects/dental\ v2/gh-pages-v2.4/. .

# Verify what changed
git status

# Stage + commit + push
git add -A
git commit -m "v2.4: browseable tabs + full bilingual labels + complete dropdown enums + 117/182 NHSA"
git push origin main     # or 'master' if that's your branch
```

GitHub Pages picks up the change within ~30–60 s. Refresh https://ycycycycyc.github.io/dental-cds-v2/ to see it.

### Option 2 — GitHub web (no command line)

1. Open https://github.com/ycycycycyc/dental-cds-v2 in browser
2. Navigate to each file you want to update; click the pencil ✏ icon to edit
3. For larger files: use "Upload files" instead — drag the entire `gh-pages-v2.4` contents
4. Commit with the message above
5. Wait ~1 minute for GitHub Pages to redeploy

---

## Verify after push

Open https://ycycycycyc.github.io/dental-cds-v2/ in a fresh tab. **Use `Cmd+Shift+R` to force-refresh past cache** — browsers aggressively cache index.html.

You should see:

1. **Header**: `Diagnosis-first · 80 dx · 182 tx · 74 sx · 21 red flags · 22 presets`
2. **"按编码" tab opens cold** → 18 ICD chapters visible, each with a count badge (K00=6, K01=2, K02=5, K04=10, K07=8, …)
3. **"按名称" tab opens cold** → same layout; type `cyst` → only K09 visible; type `地包天` → K07.2-III only (synonym match)
4. **Click `DX-K08.1-SINGLE`** → right panel shows:
   - **吸烟状态** dropdown with: 不吸烟 / 已戒烟 / 吸烟 (轻-中度) / 重度吸烟未戒 (4 options, not 1)
   - **系统性风险因素 (用药)** with: 无 + 6 conditions including 静脉双膦酸盐 (肿瘤用药)
   - **骨量状态** with: 充足 / 中度缺损 / 严重缺损 (all proper Chinese labels)
   - Treatment cards labeled with **一线方案 / 替代方案 / 升级 / 专科** badges (not raw `first_line`)
5. **Click `DX-K00.4-MIH`** → see NHSA billing cards `NHSA-口腔类-43` 窝沟封闭费 + `-44` 氟防龋治疗费 + `-45` 牙脱敏治疗费 (this was unmapped in v2.3)
6. Bilingual toggle (EN / 中文 / Both) works for all text

If anything still shows English raw keys, hard-refresh again. If it persists, open browser DevTools → Network → check that `index.html` returns the new size (~365 KB).

---

## Rollback

If something breaks:

```bash
# View commit history
git log --oneline

# Roll back to previous deployed commit
git revert HEAD
git push origin main
```

Or restore from a local backup: `/Users/yuji/Documents/Claude/Projects/dental v2/demo_v2_v2.2_release.html` is the frozen v2.2 demo.

---

## Known issues to disclose to the dentist when sharing this demo

For transparency — these are real issues we found in v2.4 but haven't fixed yet. Worth telling the reviewer upfront so they understand what to focus on vs ignore.

### 1. `hba1c` 和 `diabetes_control` 是冗余字段 / redundant fields
Some dxs (e.g. K08.1-COMPLETE, K08.1-SINGLE) show **two questions about the same thing**: HbA1c value AND a separate "diabetes_control: controlled/uncontrolled" dropdown. Asking both wastes time — HbA1c IS the standard measure of control. Should be consolidated into one field in a future iteration.

某些诊断（如 K08.1）同时问 **HbA1c** 和 **糖尿病控制状态** — 这是同一个临床信息的两种表述，未来会合并。

### 2. K08.1-SINGLE 表单显示了 11 个字段 — over-asking
Some fields (`adjacent_teeth_restorable`, `aesthetic_concern`, etc.) only matter for **specific treatment paths** (bridge / no-replacement), not for all decisions. Current UI shows the UNION of all paths' fields. Future iteration may add conditional logic so questions only appear when relevant.

K08.1-SINGLE 表单显示 11 个字段，部分字段（如邻牙可修复、美观需求）只在选某条治疗路径时才需要回答，目前是全部并列显示。

### 3. `implant_failure` 出现在 K08.1-SINGLE 表单 — concept conflation
The "failed implant removal" treatment is hooked to DX-K08.1-SINGLE as a "representative" mount. But conceptually, **a failing implant is a different clinical situation than a missing tooth**. Should become its own dx.

种植体失败取出方案目前挂在"单颗牙缺失"诊断下，但实际上是不同的临床场景，未来会拆出独立诊断。

### 4. `<option>` 下拉框中英文显示重复 / Bilingual `<option>` rendering bug
Items like "7%-9%7%-9%", "Adequate充足", "Bisphosphonate双膦酸盐" show both EN+CN text concatenated. HTML `<option>` ignores nested `<span>` tags, so language switching doesn't work inside dropdowns. Form labels and treatment cards work correctly — only the dropdown options have this issue. Fix planned for v2.5.

下拉框选项中英文挤在一起显示（如 "Adequate充足"），是 HTML option 标签不支持嵌套语言切换 span 的限制。表单标签和治疗方案卡片显示正常，只有下拉选项受影响。

### 5. Limited validated content
The clinical logic (gate / red flag / adjunct rules) was designed by literature reading + reasoning, **not validated against any standard clinical pathway**. The whole point of the dentist review packet is to find errors here. See `DESIGN_DECISIONS.md` in the dentist packet for the design rationale.

整套临床逻辑是从文献阅读 + 临床推理设计的，**未经过任何标准临床路径验证**。给医生的审阅包就是要找出这里的错误。详见 DESIGN_DECISIONS.md。

### 6. 24 / 49 references previously had `verification_warning`
1 reference (REF-019 Bayne 2019) still carries a verification flag. Other 48 were URL/DOI-verified in v2.3.

参考文献 REF-019 (Bayne 2019) 仍待最终核实，其余 48 篇已核实。

### 7. NHSA mapping is 117 / 182 (64%)
The remaining 65 unmapped treatments are mostly referral / counselling / pharmacotherapy that genuinely don't have corresponding NHSA 立项指南 items. Documented per treatment in `data/treatment_billing_map.tsv`.

NHSA 立项指南只映射了 64% 治疗 — 剩下的多是转诊 / 宣教 / 药物治疗，本身不在立项指南范围内。

---

## What's next on the roadmap

Tracked in the main repo's `ROADMAP.md`. Highlights:

- **P1 (still blocking)**: Dentist clinical review of the live demo + Word packets
- **P4 (high-value UX)**:
  - Visual FDI tooth chart (clickable diagram instead of dropdown) — ~2-3 h
  - Symptom-elicitation smart flow (chief complaint → adaptive Qs) — ~1–2 days
  - Mobile-optimised layout — ~1 h
- **P3 (data debts)**:
  - Re-verify REF-019 (Bayne 2019 — still has `verification_warning`)
  - 3 NHSA OCR low-confidence items (口腔类-36, -91, -93)
  - Provincial 医保 price tables (when published)
- **Additional content** (low priority, ~10 dxs):
  - K05.0 acute gingivitis, K06.8 pyogenic granuloma / peri-implant mucositis, K08.3 retained root, K12.1 denture stomatitis, K13.1 cheek/lip biting, K14.2 median rhomboid glossitis
