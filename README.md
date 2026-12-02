# ghostcite

<p align="center"><img src="examples/assets/logo.png" alt="ghostcite" width="380"></p>

[![PyPI](https://img.shields.io/pypi/v/ghostcite.svg)](https://pypi.org/project/ghostcite/)
[![CI](https://github.com/musharna/ghostcite/actions/workflows/ci.yml/badge.svg)](https://github.com/musharna/ghostcite/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue.svg)](https://www.python.org/downloads/)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.21636354.svg)](https://doi.org/10.5281/zenodo.21636354)

> **No longer maintained (December 2026).** Use [paper-preflight](https://github.com/amos689/paper-preflight) instead. It does what ghostcite does (DOI author, year and retraction checks, no LLM) against six databases instead of one, and also catches duplicate entries, correction notices and shortened author lists. It reads `.bib`, Word, Markdown, LaTeX and PDF, and has a pre-commit hook, a GitHub Action and an MCP server. On one 25-reference bibliography with five planted errors, both tools caught all five; ghostcite raised two false alarms on correct entries and paper-preflight one. ghostcite stays installable from PyPI, but it will get no further fixes.

**Catch ghost citations — right DOI, wrong author.**

<p align="center"><img src="examples/assets/demo.gif" alt="ghostcite catching a ghost citation" width="800"></p>

`ghostcite` is a deterministic, **no-LLM** command-line tool that cross-checks a
bibliography's _claimed_ author and year against CrossRef's canonical record for
each DOI. It catches a common ghost-citation failure mode — a reference whose
cited authorship doesn't match the paper the DOI actually points to — and flags
retracted or expression-of-concern works along the way.

## The problem

LLM-assisted writing (and plain copy-paste drift) routinely produces references
that _look_ right but attribute the cited DOI to the wrong authors or year. A
manuscript cites "Li et al. 2024," but DOI `10.3390/plants13060869` is actually
**Chen et al.** A reviewer catches it; an automated check catches it first.

> Does the metadata you wrote for this citation match what CrossRef says the DOI actually is?

No model, no API key, **no GPU**, no download — just CrossRef's REST API and a
comparison. It runs on any CI runner. Of the LLM-based checkers, sciwrite-lint
needs a local GPU and RefChecker calls cloud LLM APIs by default (see
[Related work](#related-work--faq)).

## Install

```bash
pip install ghostcite          # into the current environment
pipx install ghostcite         # isolated CLI install (recommended)
uv tool install ghostcite      # if you use uv
```

## Usage

```bash
ghostcite refs.bib                                    # check a BibTeX file (or .md / DOI list)
ghostcite manuscript.docx                             # or the reference list of a Word manuscript
ghostcite paper.pdf                                   # or of a typeset PDF (pip install 'ghostcite[pdf]')
ghostcite refs.bib --cross-check pubmed               # corroborate against PubMed
ghostcite refs.bib --cross-check pubmed,openalex      # two independent sources of truth
ghostcite refs.bib --badge badge.json                 # write a shields.io citation-health badge
ghostcite refs.bib --json                             # machine-readable output (for CI)
ghostcite refs.bib --fail-on author,year,retraction   # tune the CI gate
cat refs.bib | ghostcite -                            # read from stdin
```

Input format is auto-detected (BibTeX, Markdown reference list, or bare DOI list);
override with `--format {auto,bibtex,markdown,doi,document}`. A `.docx` or `.pdf`
is read as a manuscript: the text after its last "References" / "Bibliography" /
"Literature Cited" heading is split into entries (numbered lists, author-year,
wrapped and hyphenated typeset columns, small-caps surnames), and each entry is
checked by DOI when one is printed, else by author + year search. DOCX needs
nothing extra; PDF needs `pypdf` (`pip install 'ghostcite[pdf]'`). A scanned PDF
with no text layer yields no entries, and says so.

**Real example** — `refs.bib` cites "Li (2024)" for a DOI CrossRef says is Chen:

```text
$ ghostcite refs.bib
ghostcite: 1 entries, 1 with DOIs
  retractions: CrossRef live
  ✗ A  L1  Li (2024)  →  DOI resolves to Chen (2024) — possibly wrong DOI  [10.3390/plants13060869]
  1 A
$ echo $?
1
```

<details>
<summary><b>All flags &amp; the anatomy of a finding</b></summary>

```text
  ✗ A   L1    Li (2024)        →  DOI resolves to Chen (2024)…   [10.3390/plants13060869]
  │ │   │     │                    │                               │
  │ │   │     │                    │                               └─ DOI that was checked
  │ │   │     │                    └─ what CrossRef actually records
  │ │   │     └─ what you cited (claimed first author + year)
  │ │   └─ source line in your bibliography
  │ └─ tier: A author · T title · B year · C cosmetic · R retraction · U unresolvable · V venue
  └─ glyph: ✗ fails CI · ⚠ retraction · · informational
```

- **`--cross-check pubmed`** — adds PubMed/NCBI as a _second source of truth_.
  When PubMed backs CrossRef a finding is annotated `↳ corroborated by PubMed`;
  when PubMed instead agrees with what you _cited_, it's flagged as a CrossRef↔PubMed
  conflict (the tier is kept so you don't silently trust either source). PubMed can
  also _raise_ a finding CrossRef missed, or supply a record for a DOI absent from
  CrossRef. Optional `--ncbi-email` / `--ncbi-api-key` (or `NCBI_EMAIL` /
  `NCBI_API_KEY`) follow NCBI E-utilities etiquette and unlock a higher rate limit;
  neither is required. `--cross-check` accepts a comma-separated list:
  **`--cross-check pubmed,openalex`** runs both PubMed and OpenAlex in the same pass
  (OR-combining retraction, mirroring the PubMed corroborate/conflict/raise logic).
  Optional `--openalex-mailto` / `OPENALEX_MAILTO` for the OpenAlex polite pool.
- **`--badge <path>`** — write a [shields.io endpoint](https://shields.io/badges/endpoint-badge)
  badge JSON to `<path>`. Green when the run is clean; red with a count when findings
  at the current `--fail-on` threshold are present. Warn-only tiers (`C`, `U`, `V`)
  do not turn the badge red. Serve the file from any static host and embed it with:
  `https://img.shields.io/endpoint?url=<raw-url-to-badge.json>`.
- **`--no-doi-probe`** — skip the best-effort `HEAD https://doi.org/<doi>` probe that
  ghostcite performs when a DOI is absent from CrossRef. The probe distinguishes
  "dead/fabricated DOI" from "resolves but not in CrossRef" and refines the Tier U
  message; pass `--no-doi-probe` for fully offline or air-gapped runs.
- **`--max-rps <n>`** — cap outbound requests per second. ghostcite already
  self-throttles to CrossRef's advertised rate limit (read from the response
  headers); `--max-rps` lets you be _more_ conservative (the stricter of the two wins).
- **`--color {auto,always,never}`** — colorize the tier glyphs. `auto` (default)
  colorizes only on a TTY. [`NO_COLOR`](https://no-color.org/) is honored and wins
  even over `always`. `--json` output is never colorized.
- **stdin (`-`)** — pass `-` as the filename to read from stdin, e.g.
  `cat refs.bib | ghostcite -` or `ghostcite - --format doi < dois.txt`.
- **`--dry-run`** — parse + classify + count only, no network.

See [`examples/`](examples/) for ready-to-run sample inputs and captured output.

</details>

## How it works

```mermaid
flowchart TD
    A["Citation: claimed author + year (+ DOI)"] --> B{"Has DOI?"}
    B -- yes --> C["GET CrossRef /works/{DOI}"]
    B -- no --> D["CrossRef bibliographic search<br/>(low-confidence)"]
    C --> E{"DOI resolves?"}
    E -- no --> U["Tier U — unresolvable"]
    E -- yes --> F["Compare claimed vs. canonical record"]
    D --> F
    F --> G{"First-author surname matches?"}
    G -- no --> TA["Tier A — author mismatch"]
    G -- yes --> H{"Year matches?"}
    H -- no --> TB["Tier B — year mismatch"]
    H -- yes --> OK["OK"]
    C --> R{"Retracted / expression of concern?"}
    R -- yes --> TR["Tier R — retraction (orthogonal)"]
    F -. "--cross-check pubmed" .-> P["PubMed second opinion"]
```

No language model is involved at any step. ghostcite resolves each DOI at CrossRef
(and optionally PubMed), then does a pure, deterministic comparison of the claimed
first-author surname (Unicode-folded, punctuation-stripped) and year against the
canonical record, plus a retraction / expression-of-concern check. Only the HTTP
client touches the network. It uses CrossRef's public pool, sending a descriptive
`User-Agent` with the project URL and no email address.

<details>
<summary><b>Severity tiers, input formats &amp; exit codes</b></summary>

| Tier   | Meaning                                                                                             | Fails CI?                       |
| ------ | --------------------------------------------------------------------------------------------------- | ------------------------------- |
| **A**  | author-mismatch — claimed first author isn't CrossRef's first author (absent from the byline, or listed at another position) | Yes                             |
| **T**  | title-mismatch — DOI resolves to a different paper (identifier hijack)                              | Yes                             |
| **B**  | year-mismatch — author matches, claimed year differs                                                | Yes                             |
| **C**  | cosmetic — matches only after diacritic/initials fold (Bürger≈Burger); also a cited year CrossRef has no record to check (preprint variant, online date with no print date, container named for the year) | No (info) |
| **R**  | retraction / expression-of-concern per CrossRef                                                     | Yes (fires regardless of A/B/C) |
| **U**  | unresolvable — DOI 404s, or no-DOI entry search was inconclusive                                    | No (warn)                       |
| **V**  | venue-mismatch — cited journal/venue differs from CrossRef's record (abbreviation-tolerant; always reported) | Only with `--fail-on venue` |
| **OK** | first author + year match                                                                           | —                               |

Tier **T** catches "identifier hijacking": the DOI resolves, but to a _different
paper_ than the one cited — even when the claimed author coincidentally matches the
real first author. It compares the claimed title against CrossRef's canonical title
with a conservative token overlap, so subtitle/formatting variance on a correct
citation does not trip it. (When the author _also_ mismatches, the wrong-DOI signal
is folded into the Tier A finding instead, to avoid double-reporting.)

| Format       | Detection                                       | Yields claimed author/year?            |
| ------------ | ----------------------------------------------- | -------------------------------------- |
| **BibTeX**   | `@article{…}` / `@…{…}` entries                 | Yes (`author`, `year`, `doi`, `title`) |
| **Markdown** | bullet refs `- **AuthorList (YYYY).** … 10.x …` | Yes                                    |
| **DOI list** | newline-delimited bare DOIs / `doi:` / DOI URLs | No — lookup + retraction sweep only    |

| Exit code | Meaning                                            |
| --------- | -------------------------------------------------- |
| `0`       | clean — no findings at or above the fail threshold |
| `1`       | findings present at/above the threshold            |
| `2`       | tool error (network down, unparseable input, …)    |

`--fail-on` (default `author,title,year,retraction`) selects which tiers force exit `1`;
`--fail-on none` runs as a passive reporter. Tiers `C` and `U` never force exit `1`.

</details>

## Use it in CI

A clean run is quiet and exits `0`:

<p align="center"><img src="examples/assets/demo-clean.png" alt="ghostcite clean run" width="520"></p>

Drop in the composite **GitHub Action**:

```yaml
- uses: musharna/ghostcite@v1
  with:
    paths: paper/refs.bib
    fail-on: "author,title,year,retraction"
```

…or the **[pre-commit](https://pre-commit.com/) hook**:

```yaml
repos:
  - repo: https://github.com/musharna/ghostcite
    rev: v0.6.5
    hooks:
      - id: ghostcite
        # Staged .bib/.md files are appended automatically; args carries flags only.
        args: [--fail-on, "author,title,year,retraction"]
```

Either way, a finding at or above the `--fail-on` threshold returns a non-zero
exit, blocking the merge or commit before submission.

### Retraction Watch snapshot

By default ghostcite reads retraction status from CrossRef live. For broader
coverage, add a
[Retraction Watch](https://www.crossref.org/labs/retraction-watch/) snapshot:

```bash
ghostcite fetch-retractions --mailto you@org      # → ~/.cache/ghostcite/retractions.csv
ghostcite refs.bib                                # auto-uses the cached snapshot
ghostcite refs.bib --retraction-db vendor/rw.csv  # or pin an exact snapshot in CI
ghostcite refs.bib --retraction-db none           # force live CrossRef
```

When a snapshot is active, a work is reported retracted if **either** the
snapshot or CrossRef's live record says so, and each finding names its source.
The snapshot can add a retraction CrossRef has not recorded; it cannot hide one
CrossRef reports, so a paper retracted after the snapshot was taken still fails
`--fail-on retraction`. A DOI the snapshot does not list counts as unknown, not
clean.

The auto-loaded cache prints a warning on stderr once it is more than 30 days
old (`DEFAULT_CACHE_MAX_AGE_DAYS`) and is still used; re-run
`fetch-retractions` to refresh it. A snapshot pinned with `--retraction-db <path>`
is not age-checked. `fetch-retractions` replaces the cache atomically, so an
interrupted download leaves the previous snapshot in place.

Retraction data: Crossref + Retraction Watch (The Center for Scientific
Integrity). ghostcite downloads it on demand and does not redistribute it; see
[`NOTICE`](NOTICE).

### Opt-in semantic claim-support (BYO backend)

ghostcite's defaults are deterministic and need no GPU. If you also want
"does the cited paper actually support this sentence?", bring your own LLM:

    ghostcite --claims claims.json \
      --semantic-backend openai \
      --semantic-base-url http://localhost:11434/v1 \
      --semantic-model llama3.1

`claims.json` is a list of `{"claim": "...", "doi": "10.x/y"}`. Results are
abstract-grounded and marked non-deterministic; they never fail CI unless you add
`--fail-on support`.

## Scope &amp; limitations

`ghostcite`'s deterministic core checks **metadata correctness** (does the DOI's
record match what you wrote), not deep claim support. It _does_ offer an **opt-in,
abstract-grounded** claim-support check (`--claims claims.json` with a
bring-your-own LLM backend, still no local GPU — see above; `--semantic` on a
bibliography without `--claims` only prints a warning), but that stays
intentionally lightweight:
full-text entailment, internal-consistency, statistics, and figure checks are a
heavier, GPU-bound concern best served by
[**sciwrite-lint**](#related-work--faq). ghostcite deliberately stays on the
deterministic, no-GPU side so it can gate every commit and CI run in seconds. It
does no auto-fixing and no citation-style linting. CrossRef is the source of truth;
`--cross-check pubmed` adds PubMed as an optional second opinion, and
`--cross-check pubmed,openalex` layers in OpenAlex as well.

- CrossRef stores particle surnames inconsistently (`van der Berg` vs `Berg`), so a
  correctly-cited prefixed surname can rarely produce a Tier A false positive.
- No-DOI entries are resolved by bibliographic search. A hit is used only when
  it is recognisably the cited work (title, and the cited author somewhere in its
  byline); otherwise the entry is Tier U with the closest match named. Books and
  software manuals are mostly not in CrossRef and land there. Findings on this
  path are marked low-confidence — hints, not verdicts. Most PDF reference lists
  print no DOIs, so a PDF run is mostly this path.
- Manuscript input reads the reference _list_, not in-text citations; an entry
  is recognised by an author-shaped line start and a year, so a running footer
  or an editor's byline that happens to carry a year can appear as one stray
  unresolved entry.
- Some preprints, datasets, and protocols carry no author metadata in CrossRef and
  surface as Tier U rather than a mismatch.

<a id="related-work--faq"></a>

<details>
<summary><b>Related work &amp; FAQ</b></summary>

ghostcite's niche is **deterministic, no-GPU, CLI-first** checking focused on the
**byline-mismatch** failure mode (right DOI, wrong author/year) plus **retraction**
flagging — built to run unattended, in seconds, on any CI runner. Its core never
calls an LLM (an opt-in `--claims` layer adds abstract-grounded claim support via
a bring-your-own backend). The LLM-based tools below verify _more_: sciwrite-lint
checks full-text claim support and internal consistency but needs a local GPU and
minutes-to-tens-of-minutes per paper; RefChecker uses cloud LLM APIs by default.
ghostcite is the lightweight gate you can run on every commit.

| Tool                                                                                                                                 | What it does                                                                                                                                          | How ghostcite differs                                                                                                                                                                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [sciwrite-lint](https://github.com/authentic-research-partners/sciwrite-lint) ([arXiv 2604.08501](https://arxiv.org/abs/2604.08501)) | Local-LLM scientific-writing linter — byline + retraction **plus** full-text claim-support entailment, internal-consistency, stats, and figure checks | a capability superset, but needs an NVIDIA GPU (16 GB+) and runs minutes-to-30 min/paper; ghostcite is no-GPU, deterministic, and CI-native (network-bound: at most about 5 CrossRef requests/s on the public pool) — its `--claims` check is abstract-only and backend-optional. **Complementary:** ghostcite gates every commit, sciwrite-lint deep-audits before submission |
| [RefChecker](https://github.com/markrussinovich/refchecker)                                                                          | Web-search reference validator, LLM-assisted by default (has a `--no-llm` mode)                                                                       | ghostcite never calls an LLM in its core checks and needs no model or API key                                                                                                                                                                                                                                               |
| claude-skill-citation-checker                                                                                                        | A Claude Code skill for an LLM agent                                                                                                                  | ghostcite is a standalone CLI + Action — no agent or LLM host needed                                                                                                                                                                                                                                                 |
| [BibTeX Verifier](https://merfanian.github.io/Bibtex-Verifier/)                                                                      | In-browser BibTeX checker                                                                                                                             | ghostcite is scriptable from the CLI and also flags retractions                                                                                                                                                                                                                                                      |
| [CERCA](https://github.com/lidianycs/cerca)                                                                                          | Java / AGPL citation checker                                                                                                                          | ghostcite is Python / MIT / `pip install`-able                                                                                                                                                                                                                                                                       |
| [scite Reference Check](https://scite.ai/)                                                                                           | Commercial, PDF-oriented, retraction focus                                                                                                            | ghostcite is free / open-source, BibTeX-native, and catches byline mismatch                                                                                                                                                                                                                                          |
| [doimgr](https://github.com/dotcs/doimgr)                                                                                            | Formats and manages DOIs (doesn't validate)                                                                                                           | ghostcite verifies byline and retraction status, not just formatting                                                                                                                                                                                                                                                 |

**Does it call an LLM?** Not by default. The core byline / year / retraction checks
are a deterministic comparison of the metadata you wrote against CrossRef's (and
optionally PubMed's) canonical record — no model, no prompt, no API key. Only the
opt-in `--claims` claim-support layer calls an LLM, and only through a
bring-your-own backend you configure.

**Will it hit rate limits?** It self-throttles to CrossRef's advertised rate limit
(read from the live response headers); use `--max-rps` to be more conservative.

**Does it catch fabricated DOIs?** Indirectly — a DOI absent from CrossRef surfaces
as Tier U. ghostcite performs a best-effort `HEAD https://doi.org/<doi>` probe to
distinguish "dead/fabricated DOI" (does not resolve at all) from "resolves but not
indexed in CrossRef" and surfaces that distinction in the Tier U message. Pass
`--no-doi-probe` to skip the probe for fully offline or air-gapped runs. The core
check is byline-vs-DOI _consistency_, so it catches the common case of a real DOI
attached to the wrong citation.

</details>

## License

MIT — see [LICENSE](LICENSE).
