# Transcription guide for Commission base-text extracts

Internal standard for every file in `extracts/commission/`: a faithful, diffable transcription of the Commission proposal
**COM(2026) 1100 final** (CELEX 52026PC1100), so that
`git diff --no-index ../commission/COM-2026-1100_<slice>.md ../council/ST-<nnnn>-<yyyy>_<slice>.md`
shows what a compromise text changes.

## Source of truth
- Proposal: `../../sources/commission/COM-2026-1100_proposal_2026-11-11.pdf` (memorandum, 125 recitals, Arts 1–40).
- Annexes 1 and 2: `../../sources/commission/COM-2026-1100_annexes-1-2_2026-11-11.pdf`.

Both are the English versions published on EUR-Lex. Work from the files on disk, never from memory or a web summary.

## How these files were made
A script read the English HTML text on EUR-Lex and wrote the Markdown. No text was retyped. Checks: every article 1–40, recital 1–125 and
Annex I point 1–62 is present once and in order; all 60 footnotes are placed; the words of the extracts match the words of the two PDFs,
page headers, the cover pages and the signature block left out. There is no legislative financial statement: the memorandum says that
none is needed.

## Faithfulness rules
- Keep the proposal's own article, paragraph and point numbering.
- Keep placeholders exactly: `[12 months after the entry into force]` (Art 40), `[60 months after the date of application]` (Art 39),
  `[EU KIDS Act]`, `[New CPC Regulation]`, `[Payment Services Regulation]`, `Regulation (EU) 2027/(..)` (Art 3).
- Typos in the source stay as printed. They are listed in
  [`../../docs/commission-proposal.md`](../../docs/commission-proposal.md#drafting-quirks-in-the-source).

## Structure and anchors
- One file per slice in [`../../tracker.yaml`](../../tracker.yaml) `extract_slices`, named `COM-2026-1100_<slice>.md`.
- Anchors: `article-N`, `recital-N`, `annex-N`; in Annex I also `annex-1-part-N` and `annex-1-point-N`. Council versions reuse them.
- Footnotes: `[fn N]` in the text, the footnote text at the end of the slice.
- Each file opens with a blockquote: source, date, file number, "working transcription, not an official text", link to `NOTICE`.

## Links
Relative links only. Run `python3 .claude/skills/transcribe-council-extract/linkcheck.py .` from the repo root before committing.
