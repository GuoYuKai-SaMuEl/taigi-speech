# Taigi Research

Research on Taiwanese Hokkien (Taigi) speech and language technology by Yu-Kai Guo, National Taiwan University.

Website: https://guoyukai-samuel.github.io/taigi-speech/

## Projects

| Project | Venue | Links |
|---|---|---|
| Fantastic Taiwanese Hokkien Corpora and Where to Find Them: Bootstrapping Low-Resource Speech and Text via Off-the-Shelf LLMs and TTS | ROCLING 2026 | [Demo](rocling2026/) · [ACL Anthology](https://aclanthology.org/2026.rocling-main.10/) |
| STONE: Soft-Label Tone Classification for Taiwanese Hokkien via CTC-Guided Contrastive Prototypes on Self-Supervised Models | ISCSLP 2026 (Oral) | [Demo](stone/) · [Paper (PDF)](stone/paper.pdf) |

## Preview locally

The site is plain HTML, CSS, and JavaScript with no build step. Demo pages load `data.json` with
`fetch`, so open them through a local server rather than as `file://`:

```bash
python -m http.server
```

Then open http://localhost:8000.

## Repository layout

```
index.html            # landing page; projects are listed in the PROJECTS array
sitemap.xml           # page list for search engines (submit in Google Search Console)
assets/style.css      # shared styles
assets/demo.js        # renders results table and audio cards from a page's data.json
assets/stone.js       # renders the STONE demo (waveform, tone marks, syllable tables)
rocling2026/          # ROCLING 2026 demo page
  index.html
  paper.pdf           # authors' copy, kept for earlier links; the paper is in the ACL Anthology
  data.json           # sentences, audio paths, and aggregated scores
  audio/              # synthetic clips: {sentence_id}_{han|tl|both}.mp3
  audio_human/        # SuíSiann human recordings (CC BY-SA 4.0)
stone/                # STONE (ISCSLP 2026) demo page
  index.html
  paper.pdf
  data.json           # tone predictions and reliability; numbers only, no transcripts
  audio/              # SuíSiann recordings, original WAV (CC BY-SA 4.0)
```

## Adding a demo page for a new paper

1. Copy `rocling2026/` to a new folder, e.g. `stone2027/`.
2. Replace the audio files in `audio/` (and `audio_human/` if any).
3. Edit `data.json`:
   - `summary.conditions`: overall mean scores per condition.
   - `sentences`: one entry per sentence with `hanji`, `tailo`, `english` (may be empty),
     `group` (`"featured"` or `"more"`), and `clips` per condition with `audio`, the scores, and
     their standard deviations (`pron`, `pron_sd`, …). Set a clip's `audio` to `null` to show its
     scores without a player.
   - If the new paper uses different conditions or rating aspects, update `CONDITIONS` and
     `ASPECTS` at the top of `assets/demo.js` (or give the page its own script).
4. Edit the new `index.html`: title, authors, venue, paper link, overview, Chinese summary, citation,
   and license notes. Also update the metadata in `<head>`: description, canonical URL, the
   Open Graph tags, and the JSON-LD block.
   For a page without audio samples, drop the `#results`, `#featured`, and `#more` sections and the
   `demo.js` script.
5. Add an entry to the `PROJECTS` array in the root `index.html` (including its `bibtex`, which the
   landing page's BibTeX link copies), a row to the table above, and the new page to `sitemap.xml`.

When a paper's citation changes (e.g. it appears in the ACL Anthology or on arXiv), update its
BibTeX in both places: the `bibtex` field in the root `index.html` and the citation block on the
paper's demo page, if it has one.
6. Update `LICENSE-CONTENT.md` for any new content.

Keep large source files (WAV, original exports) out of the repository. GitHub Pages does not serve
Git LFS files.

## License

- Code: [MIT License](LICENSE).
- Content: the ROCLING 2026 paper PDF, synthetic audio, rating data, and STONE tone predictions are
  CC BY 4.0; the STONE paper PDF is © the authors, all rights reserved; sentence texts follow the
  SuíSiann text terms. See [LICENSE-CONTENT.md](LICENSE-CONTENT.md).
  The SuíSiann human recordings in `rocling2026/audio_human/` and `stone/audio/` are CC BY-SA 4.0.
  The STONE demo shows no SuíSiann transcripts, since their license permits speech-synthesis use
  only.

## Analytics

Page views go to GoatCounter (no cookies), site `guoyukai-pages`
(<https://guoyukai-pages.goatcounter.com>), shared with the rest of
`guoyukai-samuel.github.io`. Paper links carry `data-goatcounter-click`
(`paper-stone`, `paper-rocling`); on the home page this comes from the `track`
field of each link in the project list. GoatCounter ignores visits from localhost.
