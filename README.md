<div align="center">

<sub>AYRTON PORTO · FORMAL METHODS / RESEARCH ENGINEERING</sub>

# AViD Journal

### From theorem-bearing LaTeX to Lean-checked artifacts and evidence-aware novelty assessments.

<p>
  A research prototype that separates machine-checked formalization<br>
  from heuristic claims about mathematical novelty.
</p>

<p>
  <a href="https://avidjournal.com.ar">Public project page</a> ·
  <a href="paper/AViD_Journal_Paper.pdf">Preprint manuscript</a> ·
  <a href="docs/QUICKSTART.md">Quick start</a>
</p>

[![License: MIT](https://img.shields.io/badge/license-MIT-7a1f2b.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-3776AB.svg)](https://www.python.org/)
[![Lean 4.29](https://img.shields.io/badge/Lean-4.29-0f766e.svg)](https://lean-lang.org/)

</div>

---

> **The research problem**
> A proof assistant can check a formal artifact, but it cannot by itself establish
> that the artifact faithfully represents a paper, that the result is non-trivial,
> or that no equivalent result exists in the mathematical literature.

**AViD Journal (Automated Verification in Demonstrations)** parses a LaTeX paper,
asks a language-model agent to translate its mathematical blocks into
[Lean 4](https://lean-lang.org/), checks the generated code with
[Mathlib](https://leanprover-community.github.io/mathlib4_docs/), and assembles
evidence for a novelty assessment.

The system is designed as an auditable pipeline, not an automated proof of
originality. Lean checks the generated formal representation; retrieval systems,
similarity measures, and an LLM judge contribute fallible evidence about novelty.
Human review remains necessary at both boundaries.

## Four boundaries that matter

| Do not confuse | With | What AViD establishes |
|---|---|---|
| Lean compilation | Faithful translation | The generated declaration type-checks; it may still misrepresent the source statement. |
| Tactic closure | Mathematical triviality | One tactic from a fixed screening set closed the formal goal under a budget. |
| Retrieval failure | Proof of novelty | No match was found in the queried corpora; their coverage is incomplete. |
| Premise-set distance | A new mathematical idea | Two formal proofs use different recorded premises under the current metric and threshold. |

This separation is the central design decision of the project.

## End-to-end pipeline

```mermaid
flowchart LR
    T[LaTeX paper] --> P[Parser<br/>blocks + dependencies]
    P --> F[LLM formalizer<br/>candidate Lean]
    F --> L[Lean 4 + Mathlib<br/>compile check]
    L --> D2[D2 · tactic screen<br/>operational non-triviality]
    D2 --> D1[D1 · prior-existence search<br/>formal + informal corpora]
    D1 --> D3[D3 · premise-set distance<br/>when a formal match exists]
    D1 --> V[Evidence-tagged verdict]
    D3 --> V
    V --> H[Human review]
    H --> PUB[Publication workflow]

    classDef checked stroke-width:3px;
    classDef heuristic stroke-dasharray:5 5;
    class L,D2 checked;
    class F,D1,D3,V heuristic;
```

The novelty dimensions run cheapest-first: **D2 → D1 → D3**.

- **D2 — tactic screen.** AViD tries `decide`, `norm_num`, `simp`, `omega`,
  `tauto`, and `aesop` against the formal goal. Success is reproducible evidence
  about this tactic set, not a universal definition of triviality.
- **D1 — prior existence.** The formal branch searches Mathlib through
  [Leandex](https://leandex.projectnumina.ai/). The informal branch retrieves
  candidates from arXiv and can opt into
  [TheoremSearch](https://www.theoremsearch.com/) and
  [Matlas](https://matlas.ai/), then uses a DeepSeek judge for pairwise
  classification.
- **D3 — proof distance.** When D1 finds a formal match and premise extraction is
  available, AViD computes Jaccard distance between filtered premise sets.

External search and judge calls have timeouts and fail open. A skipped or failed
source therefore must not be interpreted as evidence that no prior result exists.
See [`src/novelty/README.md`](src/novelty/README.md) for the decision tree and
[`src/novelty/types.py`](src/novelty/types.py) for the serialized evidence.

## Verdicts

The current enum exposes eight outcomes:

| Outcome | Meaning |
|---|---|
| `NO_NOVEDOSO_trivial` | D2 closed the goal with a configured tactic. |
| `NOVEDAD_ENUNCIADO` | D1 found no match in the queried formal or informal corpora. |
| `CONOCIDO_LITERATURA` | D1 found an informal-literature match but no Mathlib match. |
| `ZONA_GRIS` | The LLM judge classified the relation as a generalization or specialization; human review is required. |
| `MATCH_ENCONTRADO_PENDIENTE_D3` | A Mathlib match exists, but proof-distance evidence is not yet available. |
| `NOVEDAD_DEMOSTRACION` | D3 classified the two premise sets as structurally distant. |
| `NO_NOVEDOSO_redundante` | D3 classified the two premise sets as structurally close. |
| `INCONCLUSIVE` | D3 ran but did not have enough usable premise evidence to decide. |

These names are pipeline decisions, not certificates that a theorem is globally
new or mathematically uninteresting.

## Evidence ledger

Audited from a clean checkout of commit `07cb08b` on 2026-11-28.

| Component | State | Evidence and boundary |
|---|---|---|
| LaTeX parser | **reproduced** | The committed fixture produces three ordered blocks: one definition, one lemma, and one theorem. |
| Formalization loop | **implemented** | Eight provider routes are registered; the default uses DeepSeek V4 Pro through OpenCode Go. A full run requires an API key and a working Lean project. |
| Lean layer | **implemented** | The repository pins Lean and Mathlib `v4.29.0`. Compilation checks the generated representation, not semantic fidelity to the source paper. |
| Novelty metric | **implemented, heuristic** | D1/D2/D3 and all eight outcomes are present. Corpus coverage, LLM classification, filters, and the D3 threshold limit the conclusions. |
| Web application | **implemented** | FastAPI server, upload UI, queue, progress events, Google sign-in, and a publication store are present. |
| Offline test command | **red** | `176 passed, 13 failed, 12 skipped` (`14` live/slow tests deselected). Eleven failures reference a removed example; two require generated Mathlib AST artifacts absent from a clean clone. |
| Public deployment | **unavailable at audit** | `avidjournal.com.ar` returned Cloudflare status `530` during the 2026-11-28 link check. |
| Preprint | **repository manuscript** | The PDF and LaTeX source are versioned under `paper/`; no arXiv identifier is claimed yet. |

The red test state is intentionally visible. Passing subsystems do not make the
whole checkout reproducible.

## Reproduce the parser example

Requirements: Git and Python 3.11 or later. This example exercises the deterministic
LaTeX parser only; it does **not** run an LLM, Lean, or the novelty metric.

```bash
git clone https://github.com/ayrtonporto/avid-journal.git
cd avid-journal
python -X utf8 src/parser/parse_tex.py tests/fixtures/sample_paper.tex --stats
```

Expected core output:

```text
3 blocks extracted
Definition  1
Lemma       1
Theorem     1
```

This command was reproduced on Python 3.11.15. The `-X utf8` flag keeps the CLI
output portable on Windows terminals.

## Run the full web application

The container bundles Python, Lean 4, Mathlib, and the resident Lean REPL. Copy
the environment template and set at least `OPENCODE_GO_API_KEY`:

```bash
cp .env.example .env
docker build -f deploy/Dockerfile -t avid-journal .
docker run --rm -p 7860:7860 --env-file .env avid-journal
```

Then open `http://localhost:7860` and check `http://localhost:7860/api/health`.
On PowerShell, replace the first command with
`Copy-Item .env.example .env`.

Important operating constraints:

- the image is approximately 4.5 GB and the first build downloads Mathlib;
- each resident REPL worker is documented to require roughly 4–6 GB of RAM;
- formalization and the D1 judge consume a paid external API;
- full results also depend on external search services;
- `docker-compose.yaml` describes the Cloudflare-tunnel deployment topology and
  requires `CLOUDFLARE_TUNNEL_TOKEN`; it is not the local-port quick start;
- this Docker path was audited against the configuration but was not executed in
  the 2026-11-28 review because Docker was unavailable on the audit machine.

## Testing

Install the Python dependencies, then run the offline, non-slow subset:

```bash
python -m venv .venv
python -m pip install -r requirements.txt
python -m pytest tests -m "not live and not slow"
```

Tests marked `live` call Leandex, arXiv, TheoremSearch, or an LLM. Slow and D3
integration tests may also require a populated `lean_project/.lake/` tree and
generated extraction artifacts. The current clean-checkout result is recorded in
the evidence ledger rather than represented as green.

## Repository map

```text
avid-journal/
├── app.py                 pipeline and web-demo backend
├── server.py              FastAPI server, auth, queue, and progress events
├── src/
│   ├── parser/            LaTeX blocks and dependency extraction
│   ├── formalization/     model providers and Lean verification loop
│   ├── novelty/           D1/D2/D3 evidence and verdict orchestration
│   ├── lean_repl/         resident Mathlib process pool
│   ├── publication/       accepted-submission storage
│   └── auth/, users/      web authentication and local user state
├── lean_project/          pinned Lean 4 + Mathlib project and example artifacts
├── deploy/                container, frontend, and hosting configuration
├── tests/                 offline, integration, slow, and live tests
├── docs/                  setup and architecture notes
└── paper/                 manuscript PDF and LaTeX source
```

Start with [`docs/QUICKSTART.md`](docs/QUICKSTART.md), then use the module-level
README files as implementation indexes. [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)
contains useful historical detail but explicitly notes that parts of its design
description are outdated.

## Current limitations and roadmap

AViD is active research software, not a production journal or an automated
referee. The next reproducibility milestones are:

1. restore or replace the missing `examples/tiny_even_numbers/paper.tex` fixture
   and make the offline suite green from a clean clone;
2. make Mathlib/D3 generated artifacts reproducible through a documented setup step;
3. publish a versioned end-to-end result and representative interface capture;
4. measure autoformalization fidelity against independently reviewed translations;
5. calibrate D2 budgets and the D3 distance threshold on larger external datasets;
6. report retrieval recall separately for every corpus and failure mode;
7. restore and continuously monitor the public deployment.

The primary research limitation is semantic fidelity: Lean can reject malformed
formal code, but it cannot determine whether an LLM translated the original
mathematics correctly without an independently validated specification.

## Preprint and citation

The repository includes the manuscript
[*Beyond Correctness: Toward Automated Novelty Verification with Lean 4*](paper/AViD_Journal_Paper.pdf)
and its [LaTeX source](paper/avid_journal_arxiv.tex). It is a repository preprint;
an arXiv identifier is forthcoming.

```bibtex
@unpublished{porto2026avid,
  author = {Ayrton Porto},
  title  = {Beyond Correctness: Toward Automated Novelty Verification with Lean 4},
  year   = {2026},
  note   = {Preprint manuscript},
  url    = {https://github.com/ayrtonporto/avid-journal}
}
```

## License and contact

The software is released under the [MIT License](LICENSE).

**Ayrton Porto** · [personal site](https://ayrtonporto.github.io/) ·
[ayrporto@gmail.com](mailto:ayrporto@gmail.com)

---

<div align="center">

<sub>COMPILATION ≠ FIDELITY · RETRIEVAL ≠ EXHAUSTIVENESS · DISTANCE ≠ NOVELTY</sub>

</div>
