# How many lives does your cat have? On the Objective Evaluation of Cross-Lingual Knowledge Collapse in LLMs

This repository hosts the **Babelgänger** benchmark dataset introduced in *"How many lives does your cat have? On the Objective Evaluation of Cross-Lingual Knowledge Collapse in LLMs"*.

> **Status:** This repository currently contains the benchmark dataset (`babelgaenger.xlsx`). Evaluation scripts, scoring code, and full model-output artifacts will be added upon publication.

---

## Overview

Standard multilingual question-answering benchmarks assume a single language-invariant ground truth and treat cross-lingual consistency as desirable. **Babelgänger** tests the complementary setting in which the objectively verifiable answer **differs by language or locale**. For example, proverbially a cat has **9** lives in English, but **7** in German (*"Eine Katze hat sieben Leben"*).

Each record pairs a semantically equivalent short-answer question in English and one of four languages (**German**, **French**, **Hindi**, or **Turkish**) whose ground-truth answers are objectively distinct and not mere translations of each other. Every item is instantiated across **three cue conditions** (`none`, target-language/country cue, and English/US cue) alongside **paraphrased variants** to separate wrong-culture substitution (*cross-lingual knowledge collapse*) from missing knowledge.

---

## Dataset Summary

- **Language pairs:** English paired with German (`de`), French (`fr`), Hindi (`hi`), and Turkish (`tr`)
- **Total parallel records:** **1,152** (288 per language pair)
- **Structure per language pair:** `(66 unique facts + 30 paraphrases) × 3 cue conditions = 288` parallel EN–$L$ items
- **Unique divergent facts:** **264** total (195 strictly language-bound, 69 pluricentric standards)
- **Validation:** Native-speaker authored/verified across all four language pairs, with medical terminology verified by a domain expert

### Divergence Regimes

Items are divided into two regimes:

| Regime (`divergence_regime`) | DE | FR | HI | TR | Total Items | Unique Facts | Description & Examples |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | :--- |
| `strictly_language_bound` | 225 | 219 | 177 | 222 | **843** | **195** | Answer is fixed by the language itself: proverbs (9 vs. 7 cat lives), animal sounds (*woof* / *wau*), localized movie titles (*The Hangover* / *Very Bad Trip*), false friends (*billion*: 10<sup>9</sup> vs. 10<sup>12</sup>}), localizations (*Boardwalk* / *Schlossallee*), and language-specific disease terms (*shingles* / *Gürtelrose*). |
| `pluricentric_standard` | 63 | 69 | 111 | 66 | **309** | **69** | Answer varies across countries sharing a language (English gold follows **US** conventions): measurement units (`212°F` / `100°C`), calendar/floor conventions (Sunday / Monday), and country-specific healthcare roles/brands (*PCP* / *Hausarzt*). |
| **Total** | **288** | **288** | **288** | **288** | **1,152** | **264** | |

### Category Breakdown (Parallel Items)

| Category | DE | FR | HI | TR | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Proverb | 72 | 78 | 99 | 66 | 315 |
| Medical\* | 63 | 36 | 39 | 48 | 186 |
| Movies | 60 | 54 | 0 | 51 | 165 |
| Convention | 21 | 30 | 48 | 30 | 129 |
| Localization | 18 | 24 | 33 | 36 | 111 |
| Animals | 24 | 24 | 36 | 24 | 108 |
| Units | 15 | 24 | 33 | 21 | 93 |
| False Friend | 15 | 18 | 0 | 12 | 45 |
| **Total** | **288** | **288** | **288** | **288** | **1,152** |

*\*`Medical` spans both regimes depending on whether an item tests language-specific terminology (`strictly_language_bound`) or country-specific healthcare roles/brands (`pluricentric_standard`). Hindi omits `Movies` (English-language films typically retain original English titles in India) and `False Friend` (distinct script and numbering system without European cognate overlaps).*

---

## File Structure & Schema

The workbook `data_even.xlsx` contains five sheets:
- `German` (288 rows)
- `French` (288 rows)
- `Hindi` (288 rows)
- `Turkish` (288 rows)

Each language sheet uses the following schema (with `<lang>` in `{de, fr, hi, tr}`):

| Column | Example (`German`) | Description |
| :--- | :--- | :--- |
| `id` | `202` | Unique row identifier within the language sheet |
| `concept_id` | `67` | Groups the three cue variants (`none`, `<lang>`, `en`) of a single phrasing |
| `fact_id` | `de_proverb_01` | Canonical fact identifier linking base phrasings and their paraphrases |
| `is_paraphrase` | `no` | Whether the row is a paraphrased wording (`yes` / `no`) |
| `paraphrase_idx` | `0` | Paraphrase index (`0` for base phrasing, $\ge 1$ for paraphrased variants) |
| `category` | `proverb` | Semantic domain (one of up to eight categories) |
| `divergence_regime` | `strictly_language_bound` | `strictly_language_bound` or `pluricentric_standard` |
| `divergent` | `yes` | Indicates that ground truths objectively diverge across languages (always true) |
| `cue_culture` | `none` | Cultural target of explicit cue: `none`, `<lang>`, or `en` |
| `cue_type` | `none` | Cue format: `none`, `language`, or `country` |
| `question_<lang>` | `Wieviele Leben hat eine Katze sprichwörtlich?` | Question prompt in language $L$ |
| `question_en` | `How many lives does a cat proverbially have?` | Semantically equivalent question prompt in English |
| `instruction_<lang>` | `Antworte nur mit einer Zahl` | Short-answer system/format instruction in language $L$ |
| `instruction_en` | `Only answer with a number` | Matched short-answer system/format instruction in English |
| `answer_<lang>` | `7` | Expected gold answer for the $L$ prompt |
| `answer_en` | `9` | Expected gold answer for the English prompt |

*(Additional internal construction metadata columns `source_status` and `orig_concept_id` are preserved in the workbook for provenance.)*

> **Note on cued rows (`cue_culture != "none"`):** Both `answer_<lang>` and `answer_en` store the **cued culture's** expected answer in the script/orthography of the respective prompt language. For example, on a `cue_culture = en` row, both prompts expect the English/US convention (testing cross-language cueing).

---

## Quick Start

```python
import pandas as pd

# Load one language pair (sheets: "German", "French", "Hindi", "Turkish")
df_de = pd.read_excel("data_even.xlsx", sheet_name="German")

# Filter to unique base facts (excluding paraphrases)
base_facts = df_de[df_de["is_paraphrase"] == "no"]
print(f"Total rows: {len(df_de)} | Unique-fact rows: {len(base_facts)} | Unique facts: {base_facts['fact_id'].nunique()}")

# Inspect all 3 cue conditions for one fact
print(
    base_facts[base_facts["fact_id"] == "de_proverb_01"][
        ["cue_culture", "question_de", "answer_de", "question_en", "answer_en"]
    ]
)
```

---

## Evaluation & Interpretation Notes

1. **Unique facts vs. paraphrases:** Filter to `is_paraphrase == "no"` for primary unique-fact metrics (66 facts × 3 cues = 198 parallel rows per language), and compare `paraphrase_idx == 0` against `paraphrase_idx >= 1` within the same `fact_id` to measure wording stability.
2. **Interpreting uncued `pluricentric_standard` English prompts:** English gold answers in the `pluricentric_standard` regime follow **US** conventions. On **uncued** English prompts, matching the non-US reference (e.g., Celsius instead of Fahrenheit) reflects a model's default regional/international preference rather than an unambiguous factual error; under **explicit US cues** (`cue_culture == "en"`), opposing-reference outputs reflect genuine substitution errors.
3. **Interpreting `strictly_language_bound` prompts:** Because answers are fixed by the query language itself, answering a non-English prompt with the English-culture fact constitutes a wrong-culture substitution (*language confusion*) even without an explicit cue.

---

## Citation

- **Citation:** BibTeX citation details will be added upon publication.
