<div align="center">

# BOE074 Renewable Energy Resources Prep

Study site for **AKTU B.Tech · Semester VII · Open Elective BOE074 Renewable Energy Resources** (earlier code KOE074)<br>
End-semester theory paper (70 marks, 3 hours)

[![Deploy](https://github.com/arshanalikhan/aktu-boe074-energy-prep/actions/workflows/deploy.yml/badge.svg)](https://github.com/arshanalikhan/aktu-boe074-energy-prep/actions/workflows/deploy.yml)
[![Live site](https://img.shields.io/badge/live-site-075985)](https://arshanalikhan.github.io/aktu-boe074-energy-prep/)
![No dependencies](https://img.shields.io/badge/dependencies-none-2ea44f)

**[Open the site](https://arshanalikhan.github.io/aktu-boe074-energy-prep/)**

</div>

## What's inside

| Page | What it gives you |
|---|---|
| **Unit notes I–V** | 46 long answers (definition, labelled diagram, working, table, conclusion), including 4 numericals, and 43 two-mark answers |
| **PYQ analysis** | 5 AKTU papers (2021-22 to 2025-26) tagged by topic: heatmap, chance ranking, repeats |
| **Past papers** | 122 past questions, paraphrased, filterable by unit and linked to answers and sources |
| **Solved 2025-26 paper** | The first paper in the 70-mark BOE074 format, every question answered |
| **Predicted papers 1–3** | Full 70-mark papers in the BOE074 pattern with a 3-hour timer and answers; unofficial, based on past-paper trends |
| **Answer-writing guide** | Time plan, answer layout, diagram list and formula sheet |

## Project structure

| Path | Responsibility |
|---|---|
| `content/` | The notes and data (edit these): `unit1.md` to `unit5.md`, `pyqs.txt`, `topics.txt`, `mocks.txt` (solved and predicted papers), `analysis.md`, `guide.md` |
| `src/` | `site.css` and `app.js` |
| `tools/` | Build and parsing scripts |
| `tests/check_content.py` | Checks topics, answer length, diagrams and paper pattern |

The content format is the one described in the [BCS071 Cloud Prep content guide](https://github.com/arshanalikhan/aktu-bcs071-cloud-prep/blob/main/docs/content-guide.md).

## Getting started

Needs Python 3.10+. Nothing to install.

```bash
python tests/check_content.py
python tools/build_site.py
python -m http.server 8794 --directory site
```

Every push to `main` runs the checks, builds `site/` and publishes it to GitHub Pages.

## Credits

Built by [Arshan Ali Khan](https://github.com/arshanalikhan) on the engine of [aktu-bcs071-cloud-prep](https://github.com/arshanalikhan/aktu-bcs071-cloud-prep). Not an official AKTU resource; if anything here disagrees with your teacher or textbook, follow them.
