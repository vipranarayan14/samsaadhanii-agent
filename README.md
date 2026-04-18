# Samsaadhanii Sanskrit Skill for AnythingLLM

Queries the [Samsaadhanii Sanskrit Computational Linguistics APIs](https://sanskrit.uohyd.ac.in/cgi-bin/scl/) from the University of Hyderabad to generate:

- **Noun declension tables** (all 8 cases × 3 numbers)
- **Verb conjugation tables** (all lakāras)
- **Sandhi** (word joining with Pāṇinian sūtras)

## Installation

Copy the `samsaadhanii-sanskrit/` folder into your AnythingLLM agent-skills directory:

| Platform | Path |
|----------|------|
| Desktop (Mac) | `~/Library/Application Support/anythingllm-desktop/storage/plugins/agent-skills/` |
| Desktop (Windows) | `%APPDATA%\anythingllm-desktop\storage\plugins\agent-skills\` |
| Docker | `<STORAGE_LOCATION>/plugins/agent-skills/` |

Then reload AnythingLLM and enable the skill in **Settings → Agent Skills**.

## Usage

Invoke via `@agent` in any workspace chat:

```
@agent give me the declension of देव (masculine)
@agent conjugate the verb gam in present tense parasmepada
@agent apply sandhi to join रामः and आलयः
```

## Notes

- **Input**: Nouns can be given in Devanāgarī. The skill automatically converts to WX encoding internally.
- **Verbs**: Currently require the WX verb code (e.g. `gam1_gamLz_BvAxiH_gawO`). See the Samsaadhanii dhātupāṭha for codes.
- **No API key required** — the Samsaadhanii API is free and open.
- **No CORS issues** — runs server-side in Node.js, unlike browser-based tools.

## WX Encoding (key mappings)

The skill handles Devanāgarī → WX conversion automatically, but if you need to know:

| Common mistake | Wrong | Correct |
|----------------|-------|---------|
| dental द | `d` | `x` |
| dental ध | `D` | `X` |
| dental त | `t` | `w` |
| ṛ (ऋ) | `f` | `q` |
| ṣ (ष) | `z` | `R` |
