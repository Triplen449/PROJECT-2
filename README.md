# Journal Lens (`journal-lens`)

**Open-Access Claude AI Plugin for Academic Journal Analysis, User-Language Translation, and Structured Conclusion Synthesis.**

> *Plugin open-source untuk Claude AI (Claude.ai, Claude Desktop / Cowork, dan Claude Code) yang membantu menganalisis jurnal ilmiah, menerjemahkan ke dalam bahasa yang digunakan oleh pengguna secara akurat, serta menyusun kesimpulan yang terstruktur.*

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Claude Plugin](https://img.shields.io/badge/Claude-Plugin%20%26%20Skills-blueviolet)](plugins/journal-lens/.claude-plugin/plugin.json)

---

## Features / Fitur Utama

1. **Deep Journal Analysis (`Analisis Jurnal`)**
   - Extracts bibliographic metadata, research gaps, study design (RCT, observational, qualitative, benchmark, systematic review), sample/dataset details, and quantitative/qualitative results.
   - Evaluates methodological rigor, limitations, and potential biases without fabricating missing numbers.
2. **Automatic User-Language Translation (`Terjemahan Otomatis sesuai Bahasa Pengguna`)**
   - Automatically detects the language of your prompt (Indonesian, English, Japanese, Arabic, Malay, etc.) or follows an explicit language request.
   - Preserves academic terminology (e.g., *pembelajaran terawasi (supervised learning)*), mathematical equations, citations, DOIs, and statistical metrics intact.
3. **Structured Conclusion & Synthesis (`Kesimpulan & Sintesis`)**
   - Generates an executive summary (TL;DR), direct answers to the paper's research questions, practical/academic implications, and open future research directions.
   - Supports multi-paper comparison matrices via `/journal-lens:compare`.

---

## Installation / Cara Pemasangan

### Option 1: Claude.ai / Claude Desktop / Claude Cowork (ZIP / `.plugin` Upload)
1. Download `journal-lens.zip` (or `journal-lens-v1.0.0.plugin`) from the **GitHub Releases** page — or build it locally with:
   ```bash
   python scripts/build_release.py
   ```
2. Open **Claude** (web or desktop app) -> **Customize / Settings -> Plugins**.
3. Click **Upload plugin** and select `journal-lens.zip`.

### Option 2: Claude Code (Direct from GitHub)
Inside Claude Code (or terminal):
```bash
claude plugin marketplace add YOUR_USERNAME/journal-lens
claude plugin install journal-lens@journal-lens-marketplace
```
Or test directly from a cloned repository:
```bash
git clone https://github.com/YOUR_USERNAME/journal-lens.git
claude --plugin-dir ./journal-lens/plugins/journal-lens
```

### Option 3: Universal Agent Skills CLI
```bash
npx skills add YOUR_USERNAME/journal-lens
```

---

## Slash Commands & Components

| Command / Component | Purpose | Example |
| :--- | :--- | :--- |
| `/journal-lens:analyze` | Full IMRaD analysis + translation + structured conclusion | `/journal-lens:analyze paper.pdf` |
| `/journal-lens:translate` | Faithful academic translation + terminology glossary | `/journal-lens:translate abstract.txt ke bahasa Indonesia` |
| `/journal-lens:summarize` | Concise TL;DR, key takeaways, limitations, and conclusion | `/journal-lens:summarize paper.pdf` |
| `/journal-lens:compare` | Multi-paper comparison matrix & cross-study synthesis | `/journal-lens:compare paper1.pdf paper2.pdf` |
| `journal-assistant` (Skill) | Auto-triggers whenever you upload or paste a journal | *"Tolong analisis jurnal ini dan simpulkan"* |
| `journal-reviewer` (Agent) | Peer-review & methodological validity audit subagent | *"Lakukan peer review kritis pada manuskrip ini"* |

---

## Quick Example (Bahasa Indonesia)

Upload or paste a paper (see [examples/sample-abstract.txt](examples/sample-abstract.txt)) and ask:
> *"Tolong analisis jurnal ini, terjemahkan bagian abstraknya ke Bahasa Indonesia, dan buatkan kesimpulannya."*

See a complete example output in [examples/sample-output-id.md](examples/sample-output-id.md).

---

## Repository Structure

```text
journal-lens/
├── .claude-plugin/
│   └── marketplace.json              # Claude Code GitHub marketplace catalog
├── .github/workflows/
│   ├── validate.yml                  # Automated manifest & structure validation
│   └── release.yml                   # Auto-builds .zip and .plugin on version tags
├── plugins/journal-lens/
│   ├── .claude-plugin/plugin.json    # Plugin manifest
│   ├── commands/                     # /analyze, /translate, /summarize, /compare
│   ├── agents/                       # journal-reviewer subagent
│   └── skills/journal-assistant/     # SKILL.md, references/, and extract_journal.py
├── examples/                         # Sample input abstract & Indonesian output
├── scripts/
│   ├── validate_plugin.py            # Local & CI validator
│   └── build_release.py              # Builds dist/journal-lens.zip & .plugin
├── CONTRIBUTING.md
└── LICENSE
```

---

## Before Publishing to GitHub / Sebelum Upload ke GitHub

Replace `YOUR_USERNAME` in:
- `.claude-plugin/marketplace.json`
- `plugins/journal-lens/.claude-plugin/plugin.json`
- `README.md`

Then validate, build, and push a release tag:
```bash
python scripts/validate_plugin.py
python scripts/build_release.py
git init
git add .
git commit -m "feat: initial release of journal-lens Claude plugin"
git tag v1.0.0
git push -u origin main --tags
```

---

## License

Released under the [MIT License](LICENSE) for open-access academic and community use.
