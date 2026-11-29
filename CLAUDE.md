# Notes for Claude sessions

Project: digital edition of the Smṛti-kaustubha (NSP 1931). Read `docs/spec.md` before changing structure.

## Conventions

- `source/` is raw input. Never edit files there; corrections go into `content/`.
- Page numbers: say "p.NNN" for **printed** pages and "scan NNN" for the `### NNN.json` markers in
  `source/ocr/`. They differ by a drifting offset; read the printed number from the running head.
- Master text: Devanāgarī Markdown, one file per topic, TOML front matter, shortcodes as in spec §4.
  Stable IDs are tied to printed pages (`#p87.3`, `#p87.v2`); never renumber after release.
- Never apply an OCR substitution blindly (see `docs/ocr-errors.md`); mark doubtful readings `[?]` for a
  human to check against the page image.
- Transliteration must use the `indic_transliteration` (sanscript) scheme tables so site and PDF agree.

## Current phase

Phase 0 pilot: Caitra-kṛtyam, printed pp.85–108 (scan 104–127), extended at the maintainer's request to the
Vaiśākha-kṛtyam (pp.108–117, scan 127–136), the Jyeṣṭha-kṛtyam (pp.117–137, scan 136–156), the
Āṣāḍha-kṛtyam (pp.137–148, scan 156–167), the Śrāvaṇa-kṛtyam (pp.148–200, scan 167–217; pp.150–151 are
not in the scan, marked `{{< gap 150 151 >}}`, and the offset drops from 19 to 17 there), the
Bhādrapada-kṛtyam (pp.201–287, scan 218–304), the Āśvina-kṛtyam (pp.287–357, scan 304–374; it ends at
"इत्याश्विनकृत्यम्", and pp.358–373, still headed आश्विनमासः, open the Kārttika-kṛtyam) and the Kārttika-kṛtyam
(pp.358–427, scan 375–444; it ends at "इति कार्तिकमासकृत्यम्" on p.427, where the Mārgaśīrṣa-kṛtyam begins; its
dark-fortnight topics on pp.367–373 are tagged month 7) and the Mārgaśīrṣa-kṛtyam (pp.427–432, scan 444–449; it
ends at "इति मार्गशीर्षकृत्यम्" on p.432, where the Pauṣa-kṛtyam begins) and the Pauṣa-kṛtyam (pp.432–439, scan 449–456; it ends at
"इति पौषकृत्यानि" on p.439, where the Māgha-kṛtyam begins; its aṣṭakā topics are tagged month 9) and the Māgha-kṛtyam
(pp.439–513, scan 456–530; it ends at "इति माघकृत्यम्" on p.513, where the Phālguna-kṛtyam begins; its Śivarātri topics
are amānta Māgha kṛṣṇa 14, month 11 tithi 29) and the Phālguna-kṛtyam (pp.513–519, scan 530–536; it ends at
"इति फाल्गुनकृत्यम्" on p.519). The rest of the Saṃvatsara-dīdhiti followed: the opening verses (section `upakramah`,
pp.83–84, scan 102–103, offset 19) and the chapters after the months, each closing with its own dīdhiti verse and each a
section without month tags: `adhimasa` (pp.520–529), `candrabda` (pp.529–530), `sankranti` (pp.530–548), `saurabda`
(pp.548–554), `savanabda` (pp.554–557), `barhaspatya` (pp.557–560), `nakshatra` (pp.560–566) and `kali` (pp.567–580,
ending "इति स्मृतिकौस्तुभे संवत्सरदीधितिः संपूर्णा"). The whole Saṃvatsara-dīdhiti (pp.83–580, scan 102–597) is now in.
The Āśauca-dīdhiti followed (pp.581–596, scan 598–613, offset 17; its opening verse names Jīvadeva as author): one
section `ashauca-nirnayah` under `content/ashauca/` (IDs `sk.a.*`), built as a separate PDF `sk-ashauca`. The
Tithi-dīdhiti (pp.1–82) and the appendix of variant readings (scan 614 on) are untouched; process them only when the
maintainer asks for them.

Pilot state (see `docs/pilot-report.md`): all twenty-one Saṃvatsara sections and the Āśauca section are in `content/` at status `cleaned`
(machine cleanup + tagging, no proof-reading against images). Site, PDF and indices build. Next: page images,
then proof-reading passes 1 and 2 from `docs/proofreading/<section>.md`.

The PDF has two modes: the default reading copy hides corrections and `[?]` (they stay in the `.tex` and in
`build/pdf/<name>-corrections.tsv`); `--draft` prints the OCR apparatus. Circulate the reading copy.
`make pdf` builds both as `sk-samvatsara` (all finished months); the site also serves them under the
earlier circulated names `sk-caitra-vaisakha*.pdf`. A new month: add it to `SECTIONS` in the Makefile
and extend `OFFSETS` in `tools/extract_pages.py` after checking the running heads. A correction must not split
a sandhi (`…म्{{< /corr >}}उ…`); extend it over the next word (the validator checks this).

## Commands

- `python3 tools/validate.py` before every commit (CI runs it). `--fix-sources` rewrites front-matter `sources`.
- `make generated` after editing content: regenerates `data/pages.toml` and the proof-reading checklist (CI diffs them).
- `make pdf` (reading and draft copies), `make site` (needs Hugo ≥ 0.158 extended, pandoc, LuaLaTeX; see `pdf/README.md`).
- `python3 tools/extract_pages.py 104 127` prints a mechanical draft of scan pages as a starting point.
