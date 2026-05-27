# Dental Knowledge Base v2 — Interactive Demo (v2.4)
## 牙科诊疗知识库 v2 — 交互演示 (v2.4)

A **diagnosis-first** dental clinical decision support pilot. Single-file interactive demo, all logic runs locally in the browser, no server required.

以**诊断为入口**的牙科决策支持试点。单文件交互演示，全部逻辑在浏览器本地运行，无需后端服务。

**👉 Live demo:  https://ycycycycyc.github.io/dental-cds-v2.4/**

---

## What's new in v2.4 (2026-05-27)

### Coverage & data
- ✅ **K-chapter coverage complete** — K00–K14 (15 sub-chapters) + S02/S03 trauma + M26.6 TMJ — **80 diagnoses** across 18 ICD chapters
- ✅ **NHSA billing mappings expanded** — 117 of 182 treatments now map to 国家医保局《立项指南》items (vs 34 in the v2.1 baseline; +83 mappings since the initial deploy)
- ✅ **K00 developmental** (fluorosis, MIH, AI, DI, hypodontia, supernumerary) — paediatric and prosthodontic-relevant
- ✅ **K03 hard-tissue non-caries** (attrition, abrasion, erosion, resorption, cracked tooth) — adult chairside common
- ✅ **K09 oral cysts** (radicular, dentigerous, OKC + Gorlin screen, nasopalatine)
- ✅ **K11 salivary glands** (xerostomia, mucocele, sialolithiasis, sialadenitis, ranula)
- ✅ **K14 tongue** (glossitis, geographic, hairy, burning mouth syndrome)

### UX & UI fixes
- 🎉 **Browseable code + name tabs** — the "按编码" and "按名称" tabs now open onto a full catalog grouped by ICD chapter (no more blank search boxes). Type to filter; clear to see all 80 dxs again
- 🎉 **Bilingual label completeness** — all 315 clinical dimensions and 349 option values now have proper Chinese + English labels (no more raw English `snake_case` showing in dropdowns)
- 🎉 **Full dropdown enumerations** — previously dropdowns only showed values mentioned in gate expressions (e.g., smoking_status had ONE option). Now declares full enum so all clinically-plausible values appear: non_smoker / ex_smoker / smoker / heavy_smoker_uncontrolled, etc.
- 🎉 **Red flag severity tiers visible** — all 21 red flags now carry `caution` or `urgent` tier classification
- 🎉 **Diagnosis scope visible** — all 80 dxs declare `per_tooth` / `per_mouth` / `per_quadrant`

### Architecture
- ✅ **CN-ICD10 crosswalk** (74 entries) — bridges WHO 5-char codes to Chinese 6-digit + x-extension codes from the 645-row catalogue
- ✅ **`severity_tier` on red flags** — caution vs urgent distinction modeled across all 21 alerts
- ✅ **`DIM_VALUES` enum catalog** (321 dims) — dropdowns no longer restricted to gate-mentioned values

更新摘要：K00–K14 全章节诊断覆盖完成；按编码 / 按名称选项卡现在默认展示全部 80 个诊断分组浏览；下拉框补全完整的临床候选值（不再只显示门控表达式提到的值）；315 个临床维度和 349 个选项值的中文标签全部补全；NHSA 立项指南映射从 86 / 182 提升至 117 / 182；红色警报 caution / urgent 两档分级。

---

## ⚠ Disclaimer / 免责声明

**This is a pilot / educational demo only.** Use for clinical-review and teaching purposes. **Not a substitute for clinical judgment. Not approved for actual patient care.**

The diagnostic logic, treatment options, and NHSA billing items have **not** been signed off by a licensed clinician for production use. Some referenced data points were extracted by OCR with low confidence and require re-verification against original sources.

**本系统仅供试点与教育演示。** 用于临床审阅与教学。**不可替代临床判断，未经批准用于实际诊疗。**

诊断逻辑、治疗方案及 NHSA 收费项目**均未**经执业医师签字确认。部分 OCR 提取数据置信度较低，需对照原始资料复核。

---

## What it does / 功能概述

- **80 diagnoses** across 18 ICD chapters (K00–K14, S02/S03, M26)
- **182 treatments** gated by clinical answers (multi-axis: stage × class × complexity etc.)
- **74 symptoms** in 15 categories with weighted differential mapping
- **21 red flags** with two-tier severity (caution vs urgent):
  - MRONJ / ORN / spreading infection / cellulitis / cancer-suspicious lesion (urgent)
  - Anticoagulant / uncontrolled diabetes / immunosuppression / smoker+severe perio (caution)
  - Primary tooth avulsion · safeguarding · severe closed lock · cleft team coordination · IV bisphosphonate + implant · HbA1c ≥9% + implant
  - Two-tier oral-cancer screening (14-day caution → 21-day NICE NG12 urgent)
- **77 NHSA 立项指南 items** (62 口腔类 + 15 种植类) — real codes from 国家医保局 2024–2025 publications
- **117 / 182 treatments** mapped to NHSA items (64% coverage; remainder are referral / counselling / pharmacotherapy that don't map to dental NHSA codes)
- **52 FDI tooth lookup** with anatomical alerts (MB2, C-shape, etc.)
- **74 CN-ICD10 crosswalk entries** → `data/dx_cn_icd10_crosswalk.tsv`
- **49 references** — 48 URL/DOI-verified
- **22 preset scenarios** covering every domain
- **3 + 1 entry points**: scenarios · ICD code (browsable) · name (browsable) · symptom-driven differential
- Bilingual (EN / 中文 / Both) with **315 dim labels + 349 option labels**

80 项诊断 · 182 项治疗 · 74 项症状 · 21 项分级红色警报 · 77 项 NHSA 立项指南 (62 口腔类 + 15 种植类) · 117 / 182 治疗映射 NHSA · 52 颗 FDI 牙位 · 74 项中国 ICD-10 对照 · 49 篇参考文献 · 22 个场景 · 4 种入口 · 中英完整双语

---

## How to use / 使用方法

1. **Open `index.html`** in any modern browser (Chrome, Safari, Firefox, Edge).
2. Pick a **scenario** to instantly load a worked example, OR
3. **Browse by ICD code** — expand any K-chapter (K04, K07, K09, K11 …) to see all dxs in that chapter
4. **Browse by name** — same chapter view; filter by typing code, EN/CN name, or synonym (`地包天` → K07.2-III; `RCT` → K04.01; `干槽` → K10.3)
5. **Symptom-driven** — check symptoms in 15 categories → see ranked differential
6. Fill clinical answers on the right; output updates in real time.
7. (Optional) Select an FDI tooth (e.g., `36`) — `tooth_type` / `tooth_position` / `quadrant` are auto-derived; anatomical alerts surface (MB2, C-shape, etc.).
8. (Optional) Enter `canal_count` for RCT-class billing quantification.

任意现代浏览器打开 `index.html`。点"场景"一键载入示例，或在"按编码 / 按名称"中按章节浏览全部 80 个诊断 — 默认展开 18 个 ICD 章节，输入任意关键词实时过滤（支持代码、中英文名称、同义词）。右侧填写临床应答，输出实时更新。

---

## Architecture / 架构

- **Diagnosis-first**: each diagnosis is the primary node; treatments hang off it, gated by clinical answers
- **`scope` field** on each Dx: `per_tooth` / `per_quadrant` / `per_mouth` (every dx declares scope)
- **`severity_tier` on red flags**: `caution` vs `urgent` (visualizes which alerts can wait vs require immediate action)
- **`DIM_VALUES` enum catalog**: declares full plausible value sets per clinical dimension (independent of gates)
- **Adjunct protocols** for cross-cutting concurrent care (anticoagulant, immunosuppression, diabetes)
- **Concurrent dx hints**: when one Dx is selected, suggest other Dxs commonly co-occurring
- **FDI auto-derivation**: selecting an FDI tooth fills `tooth_type` / `tooth_position` / `quadrant` automatically; canal count remains a clinician-observed input (NOT pre-filled from population averages, to avoid automation complacency)
- **Multi-axis gating**: K07 ortho gated by `dental_stage × angle_class × complexity`; K08 by `edentulous_span × bone_volume × systemic_risk`; K03 by `wear_pattern × wear_severity`
- **Exclusion-diagnosis encoding**: K14.6 burning mouth and K03.81 cracked tooth gate on workup completion / provisional response — models their exclusion-dx nature
- **CN-ICD10 semantic crosswalk**: maps each v2 dx to its CN-ICD-10 6-digit + x-extension equivalent (645-row catalogue)
- **Bilingual everywhere**: dx names, summaries, treatment names, treatment rationales, red flag actions, adjunct protocol actions, concurrent dx hint reasons — all in both EN + 中文

以诊断为一级节点；治疗作为受门控筛选的子节点；通过 `scope` 字段区分单颗牙 / 单象限 / 全口；红色警报分 caution / urgent 两档分级；显式声明每个临床维度的完整候选枚举；引入辅助方案作为跨诊断的并行管理；并发诊断提示协助同时记录相关诊断；FDI 自动派生牙位属性；多轴门控；中国 ICD-10 语义对照；EN + 中文完整双语。

---

## Data sources / 数据来源

See `ATTRIBUTIONS.md` for full citations. Key sources:

| Domain | Source |
|---|---|
| NHSA billing | 国家医保局《口腔类立项指南（试行）》2025-03-03 + 《口腔种植类...》2024-11-18 |
| Endodontic / periapical | AAE 2009/2020, Cohen's Pathways 12th ed. |
| Periodontal | EFP S3 2020, Tonetti 2018, Chapple 2018 |
| Trauma | IADT 2020 guidelines (Parts 1–3) |
| TMJ / TMD | DC/TMD 2014 (Schiffman), AAOP 6th ed. |
| Orthodontic | Proffit Contemporary Orthodontics 6th ed., 傅民魁 口腔正畸学 8th ed. |
| Implant / prosthodontics | Misch Contemporary Implant Dentistry 4th ed. |
| Mucosal / oncology | WHO OPMD consensus 2020, NICE NG12 |
| Hard-tissue wear | BEWE 2008, ETW European consensus 2017, ADA cracked tooth review 2021 |
| Cysts | Shear's Cysts of the Oral Regions 4th ed., WHO 2017 odontogenic classification |
| Developmental | Witkop AI/DI 1988, EAPD MIH 2001 |
| Salivary | AAFP salivary review 2014, ADA xerostomia consensus 2014 |
| CN ICD-10 | 645-row K00–K14 catalogue with 6-digit codes + x-extensions |

完整引用见 `ATTRIBUTIONS.md`。

---

## Known limitations / 已知缺口

| 项 | 状态 |
|---|---|
| K-chapter clinical coverage (K00–K14) | ✓ COMPLETE (v2.4) |
| Trauma S02/S03 (IADT 2020) | ✓ v2.2 |
| TMJ/TMD (M26.6) | ✓ v2.2 |
| 正畸 (K07.x — 23 NHSA orphans) | ✓ v2.2 — all closed |
| 种植 (15 NHSA orphans) | ✓ v2.2 — all closed |
| Browseable code + name tabs | ✓ v2.4 |
| Full bilingual labels | ✓ v2.4 |
| Full dropdown enumerations | ✓ v2.4 |
| Red flag severity tiers | ✓ v2.4 |
| References URL/DOI verification | ✓ 48/49 (REF-019 warning) |
| 中国 ICD-10 6位 + x 扩展对照 | ✓ v2.2 → `data/dx_cn_icd10_crosswalk.tsv` |
| Word review packets | ⏳ Only first 27 of 80 dxs in supplement |
| NHSA OCR 低置信度项目 | 口腔类-36, -91, -93 待原文复核 |
| 省级价格 | 国家立项指南不含价格，待省级 |
| **临床医师签字** | **未完成 (P1 blocker)** |
| Visual FDI tooth chart UI | ⏳ Planned (P4) |
| Symptom-elicitation smart flow | ⏳ Planned (P4) |
| Mobile-optimised layout | ⏳ Planned (P4) |

---

## License / 许可证

MIT License — see `LICENSE`. You may use, copy, modify, and redistribute this code, with attribution.

MIT 许可证 — 详见 `LICENSE`。允许使用、复制、修改和再发布，需保留版权声明。

**Note**: NHSA 立项指南 data is reproduced from public government publications. AAE / Cohen's / WHO / IADT / etc. citations are bibliographic references, not redistributed content.

---

## Repository structure / 仓库结构

```
/
├── index.html           # The single-file interactive demo (open this)
├── README.md            # This file
├── LICENSE              # MIT
├── ATTRIBUTIONS.md      # Full citation list (49 refs)
├── DEPLOY.md            # GitHub Pages / Netlify deployment guide
├── PUSH_v2.4.md         # Push instructions for this update
├── .nojekyll            # Disables Jekyll on GitHub Pages
├── .gitignore           # Excludes .DS_Store
└── data/                # Raw TSV + JSON exports of the knowledge base
    ├── diagnoses.tsv
    ├── treatments.tsv
    ├── symptom_differential.tsv
    ├── red_flags_v2.tsv
    ├── adjunct_protocols.tsv
    ├── concurrent_dx_hints.tsv
    ├── tooth_properties.tsv
    ├── billing_nhsa.tsv
    ├── treatment_billing_map.tsv
    ├── references.tsv
    ├── dx_cn_icd10_crosswalk.tsv
    └── data.json         # Combined JSON export of all of the above
```

---

## Feedback / 反馈

This is a research-preview pilot. Feedback from clinicians, billing specialists, and developers is welcome — please open a GitHub Issue or contact the maintainer.

本项目为研究预览试点。欢迎临床医师、医保编码专家、开发者的反馈——请在 GitHub Issues 提交，或联系维护者。
