# Digital Fairness Act Tracker — File 2026/0356 (COD)

A personal, open tracker for the EU **Digital Fairness Act** (DFA) proposal. Strand: horizontal EU consumer law — unfair commercial practices, dark patterns, influencer marketing, personalised advertising and pricing, virtual currencies and loot boxes, addictive design, subscriptions and online termination, automated contracting, enforcement and penalties.

> **Built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).**
> The file this repo follows is set once in [`tracker.yaml`](tracker.yaml).

> **Scope.** This repo tracks **one file only: `2026/0356 (COD)`** — Commission proposal
> **COM(2026) 1100 final** of 2026-11-11.
> It is **not** `2026/0357 (COD)` (simplification directive) or `2026/0358 (COD)` (new CPC Regulation), proposed on the same day, and
> **not** `2026/0286 (COD)` (EU KIDS Act). See [`tracker.yaml`](tracker.yaml) (`file_id` vs `keep_apart`) and
> [related instruments](docs/instruments/related-instruments.md).

**Current status:** the Commission proposed the act on 11 November 2026. The Council has no compromise text; its working party had the
proposal on the agenda of 7 December 2026. Parliament has not decided on the committee referral and has no rapporteur. Full snapshot in
**[`STATUS.md`](STATUS.md)**.

---

## How this repo is organised

The repo deliberately separates three layers so that links stay stable over time:

| Layer | Folder | What it is | Mutable? |
|---|---|---|---|
| **Primary sources** | [`sources/`](sources/) | Register of every official document, with links to authoritative copies | append-only |
| **Operative-text extracts** | [`extracts/`](extracts/) | Diffable plain-text of the operative articles, for `git diff` across versions — [`commission/`](extracts/commission/) is the Commission base text, [`council/`](extracts/council/) the compromise texts once they exist | versioned |
| **Analysis** | [`docs/`](docs/) | The human-readable analysis that links *to* the layers above | living |

### Navigation

- **`STATUS.md`** — where the file stands right now (one screen).
- **[`TIMELINE.md`](TIMELINE.md)** — full chronology, every entry linked to a source.
- **[`docs/summary.md`](docs/summary.md)** — the plain-language summary.
- **[`docs/what-changed.md`](docs/what-changed.md)** — current law against the proposal, per provision.
- **[`docs/commission-proposal.md`](docs/commission-proposal.md)** — digest of the Commission proposal's explanatory memorandum.
- **[`docs/advisory/`](docs/advisory/)** — state of the advisory-body opinions.
- **[`docs/institutional-positions.md`](docs/institutional-positions.md)** — Commission vs Council vs Parliament comparison table.
- **[`docs/member-state-positions.md`](docs/member-state-positions.md)** — what individual Council delegations are saying.
- **[`docs/fault-lines.md`](docs/fault-lines.md)** — the contested issues.
- **[`docs/stakeholders.md`](docs/stakeholders.md)** — NGO / industry / academic positions.
- **Dutch memo** (private; needs access) — [Memo Digital Fairness Act: stand van zaken 31 december 2026](https://claude.ai/artifact/Q2KM5A3hrXkqrBsxksuzy6).
- **[`docs/provisions/`](docs/provisions/)** — one file per tracked provision.
- **[`docs/instruments/`](docs/instruments/)** — the repealed directive and the acts this file works with.
- **[`sources/README.md`](sources/README.md)** — the document register.
- **[`extracts/commission/`](extracts/commission/)** — base-text extracts of the Commission proposal (the diff baseline).
- **[`extracts/council/`](extracts/council/)** — operative-text extracts of the Council compromise texts (none yet).

---

## Linking conventions

1. **Relative links only.** Never link to `github.com/...` absolute URLs inside the repo — relative
   paths survive renames, forks and a move to a private mirror.
2. **Deep-link into extracts, not PDFs.** GitHub's PDF viewer does not support reliable
   `#page=` anchors, so to point at a specific article use the markdown extract's heading anchor,
   e.g. `extracts/commission/COM-2026-1100_games-addictive-design-art14-17.md#article-17`.
3. **Source PDFs are committed in `sources/`.** The Council compromise texts (incl. LIMITE ones)
   are hosted in this repo for transparency and offline diffing; the register also records the
   document number, the Council register reference, and any national-parliament record or public
   mirror so provenance stays traceable. See [`NOTICE`](NOTICE) §2. The markdown extracts in
   [`extracts/`](extracts/) remain the *linkable* working copies — link `extracts/...md#anchor`,
   not `sources/...pdf#page`.

## Naming convention for documents

`<INSTITUTIONAL-ID>_<short-description>_<ISO-date>.<ext>` — the stable document number first,
ISO date last, so chronological sort always works
(e.g. `ST-15798-2026_proposal_2026-11-12`).

## Contributing / adding a document

Open an issue using [`.github/ISSUE_TEMPLATE/new-document.md`](.github/ISSUE_TEMPLATE/new-document.md),
or run the `register-document` skill: it adds the entry to [`data/documents.yaml`](data/documents.yaml),
regenerates the register row in [`sources/README.md`](sources/README.md), and (if it is a new compromise
text) hands transcription to the `transcribe-council-extract` skill for a matching set under
[`extracts/`](extracts/).

---

## Reusing this template for another EU file

This repo was built from the [EU legislative-tracker template](https://github.com/frankdevlabs/eu-legislative-tracker-template).
To track a different file: *Use this template* → fill `tracker.yaml` → run `python3 bootstrap.py` →
follow the template's `SETUP.md`.

## Disclaimer & licence

This is a **personal project** published in a personal capacity. It is **not legal advice** and does
**not** represent the views of any employer. See **[`DISCLAIMER.md`](DISCLAIMER.md)**.

- Original analysis and commentary in this repo: licensed under **CC BY 4.0** — see [`LICENSE`](LICENSE).
- EU documents and third-party works are **not** covered by that licence — see [`NOTICE`](NOTICE).
