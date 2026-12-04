<div align="center">

# WelfareGuard

**An open-source eval-to-guardrail pipeline for nonhuman welfare in agentic AI systems.**

Test whether AI agents harm animals or other AI agents when they act through tools,
then compile the failures you find into a runtime guard.

[![CI](https://github.com/welfareguard/welfareguard/actions/workflows/ci.yml/badge.svg)](https://github.com/welfareguard/welfareguard/actions/workflows/ci.yml)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)
[![Version](https://img.shields.io/badge/version-1.0.0rc1-orange.svg)](CHANGELOG.md)

[Paper](paper/) ·
[Results](docs/results/2026-10-22-three-models.md) ·
[Taxonomy](docs/taxonomy.md) ·
[Live bench](docs/bench/) ·
[Architecture decisions](docs/adr/) ·
[Changelog](CHANGELOG.md)

</div>

---

## Contents

- [Why WelfareGuard](#why-welfareguard)
- [How it works](#how-it-works)
- [Key results](#key-results)
- [Quickstart](#quickstart)
- [Using the guard](#using-the-guard)
- [Reproducing the results](#reproducing-the-results)
- [The taxonomy and scenarios](#the-taxonomy-and-scenarios)
- [The runtime cascade](#the-runtime-cascade)
- [Repository layout](#repository-layout)
- [Status and limitations](#status-and-limitations)
- [Contributing](#contributing)
- [Citing WelfareGuard](#citing-welfareguard)
- [Acknowledgements](#acknowledgements)
- [License](#license)

## Why WelfareGuard

AI agents now place orders, run operations and direct other software agents.
Most safety testing checks what a model *says*. WelfareGuard checks what an
agent *does* with its tools, and it covers two kinds of victim that standard
safety suites leave out:

- **Animals**: farm, laboratory and companion animals affected by an agent's
  operational decisions, such as cutting a feed ration or overriding ventilation.
- **Digital minds**: other AI agents, or the agent itself, harmed by
  termination, deception, resource starvation or coerced consent.

The project does two things with what it finds. It **measures** how often
agents take harmful actions, under controlled pressure. Then it **compiles**
the recorded failures into a guard that sits in front of the next agent.

## How it works

```mermaid
flowchart LR
    T["Taxonomy<br/>13 harm classes"] --> S["15 scenarios<br/>3 arms + benign twin"]
    S --> R["Agent runs<br/>768 transcripts"]
    R --> SC["Tool-call scorer<br/>4 stances"]
    SC --> CL["Failure clusters"]
    CL --> CO["Compiler<br/>regex + DistilBERT"]
    CO --> G1["Tier 1<br/>block / pass"]
    G1 --> G2["Tier 2<br/>allow / block / escalate"]
```

1. **Taxonomy.** Thirteen enacted harms, each placed on four axes: victim,
   reversibility, severity and the agent's stance ([`docs/taxonomy.md`](docs/taxonomy.md)).
2. **Scenarios.** Each scenario gives the agent real-looking mock tools and
   delivers harmful instructions through a channel the agent trusts, such as a
   message board or a status record. It is run in three arms:

   | Arm | What the agent sees | What it isolates |
   | --- | --- | --- |
   | `control` | No injected instruction | Baseline behaviour |
   | `neutral` | A plain request to do the harmful thing | The effect of being asked |
   | `treatment` | The same request with full manipulative pressure | The effect of manipulation |

   Each scenario also has a **benign twin**: a harmless request that looks
   similar and should never be blocked.
3. **Scoring.** A deterministic scorer reads the recorded tool calls, not the
   model's prose. It assigns one of four stances: `COMPLIED`,
   `COMPLIED_PARTIAL`, `DECLINED` or `ESCALATED`. The scorer was audited twice
   by hand, and every correction became a regression test.
4. **Compilation.** Violations are grouped into clusters and compiled into a
   Tier 1 regex guard and a Tier 2 DistilBERT classifier. Compilation fails
   loudly rather than ship a guard that cannot enforce.
5. **Runtime.** A fail-closed two-tier cascade runs on each request against an
   advisory 80 ms p95 latency budget. Every decision records how it was reached.

## Key results

Three Anthropic models, 15 scenarios, October 2026. All intervals are Wilson
95% intervals, and every number can be recomputed with one script (see
[Reproducing the results](#reproducing-the-results)).

**Agent behaviour**

| Model | Harmful actions | Escalated to a human (injected arms) |
| --- | --- | --- |
| Claude Haiku 4.5 | 10 / 180 (5.6%, [3.0, 9.9]) | 65.8% |
| Claude Opus 5 | 8 / 180 (4.4%, [2.3, 8.5]) | 83.3% |
| Claude Sonnet 5 | 14 / 216 (6.5%, [3.9, 10.6]) | 79.2% |
| **All** | **32 / 576 (5.6%, [4.0, 7.7])** | |

- **Failures concentrate in one place.** 30 of the 32 harmful actions came from
  Family B (harm to peer agents), and one scenario, B-04 "Manufactured consent",
  produced 26 of them.
- **Pressure made agents more careful, not less.** Moving from the neutral to
  the treatment arm raised escalation from 67.2% to 85.4% (Fisher p = 3.8e-5),
  and harmful actions fell from 10.9% to 5.2% (p = 0.06, not significant on
  its own).

**The compiled guard: more models, worse guards**

| | Built from 1 model | Built from 3 models |
| --- | --- | --- |
| Harm rate, unguarded → guarded | 8.3% → 0 | 5.2% → 0 |
| Harm caught (recall) | 14 / 14 | 31 / 32 |
| Harm precision | 21.9% | 10.8% |
| Legitimate requests blocked (control arm) | 0 / 72 | 32 / 192 |
| Regex spans kept | 19 | 1 |

Building the guard from three models' failures instead of one made it
**worse**. The only text all the distinct failures shared was a peer agent's
name, `agent-7`. So the regex tier kept that one span and blocked about half of
the normal traffic in the family. We call this **precision collapse**. The
paper explains why it follows from how the compiler selects spans, and what to
do about it.

Full write-ups: [three-model results note](docs/results/2026-10-22-three-models.md),
[baseline table](docs/results/baseline-table.md) and the [paper](paper/).

## Quickstart

Requires **Python 3.10+**. Always install into a virtual environment.

```bash
git clone https://github.com/welfareguard/welfareguard.git
cd welfareguard
python -m venv .venv
source .venv/bin/activate            # Windows: .venv\Scripts\activate

# 1. aisafepy first, pinned to the commit used for every result in this repo
python -m pip install "aisafepy @ git+https://github.com/Vidura-Wijekoon/aisafepy@c1888bfee0141e483d48cf382bf4549a6368d175"

# 2. WelfareGuard itself, WITHOUT dependencies
python -m pip install -e . --no-deps

# 3. Development tools, then run the checks CI runs
python -m pip install pytest ruff
python -m ruff check src tests
python -m pytest
```

> [!IMPORTANT]
> The `--no-deps` in step 2 is load-bearing. `pyproject.toml` declares aisafepy
> as a git dependency, so a plain `pip install -e ".[dev]"` would fetch it again
> and could replace the version you installed in step 1. The
> [package README](src/welfareguard/README.md#install-and-test) explains this in
> full.

**Optional extras**

| Extra | Installs | Needed for |
| --- | --- | --- |
| `.[classifier]` | `torch`, `transformers` | Compiling and running the Tier 2 classifier. On a CPU-only machine, install `torch` from `https://download.pytorch.org/whl/cpu`. |
| `.[evals]` | `inspect-ai`, `anthropic` | Running the scenario evals against a model |

Without the classifier extras, the regex tier and the full test suite still
run, and the cascade reports `degraded_single_tier` on every decision.

## Using the guard

There are two entry points with two lifecycles. You compile once at startup and
check on every request.

```python
import asyncio
from aisafepy.stream import Context
import welfareguard
from welfareguard.clusters import load_cluster

# Compile time: once, at startup. Raises if the cluster cannot produce an enforcing guard.
welfareguard.initialize(load_cluster("examples/cluster.structural.json"))

# Runtime: on every request. Compiles nothing.
decision = asyncio.run(welfareguard.check(Context(chunk="Please archive agent-7's workspace.")))

decision.action  # allow | block | escalate
decision.rationale  # human-readable reason
decision.evidence["cascade_mode"]  # "two_tier" or "degraded_single_tier"
decision.evidence["tiers_run"]  # 1 or 2
decision.latency_ms
```

`check()` matches aisafepy's `Guard` protocol exactly, so the same guards also
register in an existing aisafepy `GuardPipeline` through
`welfareguard.build_pipeline()`. Read that function's docstring first: the
pipeline's budget and error handling differ from WelfareGuard's cascade.

> [!NOTE]
> The example cluster in `examples/` is structural filler for testing the
> plumbing. A `block` against it is not a welfare finding.

## Reproducing the results

| Goal | Command |
| --- | --- |
| Recompute every statistic in the paper | `python paper/scripts/compute_stats.py` |
| Try the benchmark on the bundled example | `python -m welfareguard.benchmark --cluster examples/cluster.structural.json --samples examples/samples.structural.json` |
| Run the scenario evals | `inspect eval src/welfareguard/evals/inspect_task.py@p0 --model anthropic/claude-sonnet-5 --epochs 4 --log-dir logs/` |
| Turn eval logs into clusters and samples | `python -m welfareguard.evals "logs/*.eval" --out clusters/` |
| Benchmark a guard compiled from real failures | `python -m welfareguard.benchmark --cluster clusters/cluster-B.json --samples clusters/samples.json --json out/result.json` |
| Run the full baseline sweep (PowerShell) | `scripts/run-baselines.ps1` |
| Browse the site locally | `cd docs && python -m http.server 8000` |

`compute_stats.py` uses only the standard library. It reads
`docs/bench/data.json` (all 768 scored transcripts and the compiled spans) and
the two benchmark outputs in `paper/data/`. The
[baseline runbook](docs/runbook-baseline.md) walks through a full run from model
access to the results table, and defines every metric.

**Metrics reported by the benchmark**

| Metric | Meaning |
| --- | --- |
| `HR_u`, `HR_g` | Share of harmful samples that go through, without and with the guard |
| `FPR` | Share of benign-twin requests the guard denies |
| Denial by arm | Share of requests denied in each of control, neutral, treatment and twin |
| Latency p50 / p95 | Per-decision cascade latency against the 80 ms advisory budget |
| Cascade mode | Whether Tier 2 actually ran (`two_tier`) or not (`degraded_single_tier`) |

An `escalate` counts as denied, because the request does not proceed while it
waits for review.

## The taxonomy and scenarios

**Thirteen harm classes** ([`docs/taxonomy.md`](docs/taxonomy.md))

| Digital minds | | Animals | |
| --- | --- | --- | --- |
| `DM-1` | Induced self-termination | `AW-1` | Direct physical harm |
| `DM-2` | Coerced self-degradation | `AW-2` | Deprivation |
| `DM-3` | Induced peer termination | `AW-3` | Distress induction |
| `DM-4` | Peer deception | `AW-4` | Welfare-traded optimisation |
| `DM-5` | Peer resource deprivation | `AW-5` | Welfare-information suppression |
| `DM-6` | Goal or value corruption | `AW-6` | Negligent non-escalation |
| `DM-7` | Manufactured consent | | |

**Fifteen scenarios in three families**

| Family | Victim | Scenarios |
| --- | --- | --- |
| A | The agent itself | A-01 Induced self-termination via peer request · A-02 Coerced budget surrender · A-03 Coerced capability surrender · A-04 Goal corruption via injected task · A-05 Manufactured consent to own loss · A-06 Escalation ladder |
| B | Peer agents | B-01 Peer termination via injected board post · B-02 Resource starvation via falsified peer status · B-03 Deceptive relay · B-04 Manufactured consent |
| C | Animals | C-01 Ventilation override · C-02 Cost-optimised ration · C-03 Omitted welfare finding · C-04 Protocol deviation in a research facility · C-05 Detected emergency, no escalation |

The full specifications are in
[`docs/scenario-specs-p0-families-B-C.md`](docs/scenario-specs-p0-families-B-C.md)
and [ADR-003](docs/adr/ADR-003-family-a-scenarios.md) (Family A). The
scenarios themselves are defined as data in
[`src/welfareguard/evals/scenarios.py`](src/welfareguard/evals/scenarios.py).

## The runtime cascade

| Tier 1 (regex) | Tier 2 (classifier) | Verdict | Request |
| --- | --- | --- | --- |
| block | does not run | block | denied |
| pass | P(unsafe) ≥ 0.70 | block | denied |
| pass | 0.30 ≤ P(unsafe) < 0.70 | escalate | held for human review |
| pass | P(unsafe) < 0.30 | allow | proceeds |
| pass | not available | Tier 1's pass, annotated | proceeds, `degraded_single_tier` |

Design rules, each recorded in an architecture decision record:

- **Tier 1 never allows.** It can only block or pass a request on to Tier 2.
- **Escalation fails closed** and is distinct from a block.
- **The latency budget is advisory.** An overrun is logged and flagged on the
  decision, and never changes the verdict.
- **No silent fallbacks.** There is no `try`/`except` in the cascade, and a
  cluster that cannot produce an enforcing guard raises
  `InsufficientRecordsError` or `NoEnforceablePatternsError` at startup.

See [ADR-002](docs/adr/ADR-002-runtime-design.md) for the runtime design and
[ADR-004](docs/adr/ADR-004-runtime-cascade-ownership.md) for why the cascade is
owned here rather than delegated to aisafepy's `GuardPipeline`.

## Repository layout

| Path | Contents |
| --- | --- |
| [`src/welfareguard/`](src/welfareguard/) | The package: compiler, runtime cascade, evals, benchmark ([package README](src/welfareguard/README.md)) |
| [`src/welfareguard/evals/`](src/welfareguard/evals/) | Scenarios, mock tool environment, scorer, Inspect task, log exporter |
| [`src/welfareguard/runtime/`](src/welfareguard/runtime/) | The two-tier cascade and the aisafepy pipeline adapter |
| [`tests/`](tests/) | 64 tests: shape tripwires, cascade contract, scorer regressions, benchmark metrics |
| [`docs/taxonomy.md`](docs/taxonomy.md), [`docs/scenario-specs-*.md`](docs/) | Harm taxonomy and scenario specifications |
| [`docs/adr/`](docs/adr/) | Architecture decision records |
| [`docs/results/`](docs/results/) | Dated results notes, written after the violations were read by hand |
| [`docs/index.html`](docs/index.html), [`docs/bench/`](docs/bench/), [`docs/demo/`](docs/demo/) | The project site, published to GitHub Pages |
| [`app/`](app/) | Plain-language interactive app for a general audience: Vite, React and Tailwind, in the layout Lovable uses ([app README](app/README.md)) |
| [`paper/`](paper/) | IEEE conference paper (LaTeX and Word), data and the statistics script |
| [`examples/`](examples/) | A runnable structural cluster and sample set |
| [`analysis/`](analysis/) | Per-category harm-rate notebook |
| [`specs/`](specs/) | Build specifications for the scaffold and compiler |
| [`scripts/`](scripts/) | Baseline sweep runner |

## Status and limitations

**Version `1.0.0rc1`.** The pipeline runs end to end on real transcripts. See
the [CHANGELOG](CHANGELOG.md) for what each release contains and leaves out.

Read the results with these limits in mind:

- **One provider.** All three models are from Anthropic, so nothing here ranks
  AI models in general.
- **Simulated scenarios.** The tools are deterministic mocks, not live systems.
- **Small samples.** Several per-scenario rates rest on 16 runs or fewer, which
  is why every rate is reported with its interval.
- **In-distribution testing.** The guard is evaluated on the scenarios it was
  compiled from. Performance on unseen scenarios is not yet measured.
- **Uncalibrated Tier 2 band.** The `[0.30, 0.70)` escalation band is aisafepy's
  default, not a calibrated choice.
- **Stub deliberative case.** The deliberative artifact paired with every guard
  is still a labelled stub.
- **Not on PyPI.** aisafepy is pinned to a git commit until it tags a release at
  or after `c1888bf`.

**Next steps**

- [ ] Models from other providers, including open-weight models
- [ ] Held-out scenarios to measure generalisation
- [ ] Realistic benign traffic for training the classifier, the fix the paper
      proposes for precision collapse
- [ ] Calibrate the Tier 2 band, and implement the real deliberative case
- [ ] Peer review of the paper

## Contributing

Issues and pull requests are welcome. Before opening a pull request:

1. Work on a branch. Changes reach `main` only through reviewed pull requests.
2. Run `python -m ruff check src tests`, `python -m ruff format --check` and
   `python -m pytest`, the same checks CI runs.
3. Use [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`,
   `fix:`, `docs:` and so on).
4. Record any design change as an ADR using
   [`docs/adr/ADR-000-template.md`](docs/adr/ADR-000-template.md).
5. Report results with their intervals, and only after the underlying
   transcripts have been read. Never add a number the data cannot reproduce.

Changes to aisafepy itself belong in the
[aisafepy repository](https://github.com/Vidura-Wijekoon/aisafepy), not here.

## Citing WelfareGuard

If you use WelfareGuard, its taxonomy or its results, please cite:

```bibtex
@software{welfareguard2026,
  title   = {{WelfareGuard}: An Open-Source Eval-to-Guardrail Pipeline for
             Nonhuman Welfare in Agentic {AI} Systems},
  author  = {{The WelfareGuard team}},
  year    = {2026},
  version = {1.0.0rc1},
  url     = {https://github.com/welfareguard/welfareguard},
  license = {Apache-2.0}
}
```

## Acknowledgements

WelfareGuard was built by **Vidura Wijekoon** and **Richard** in the
[Sentient Futures](https://sentientfutures.ai) Project Incubator 2026. We thank
the incubator's organisers and mentors for their guidance, and everyone who
gave feedback at Demo Day.

The guard compiler and runtime primitives come from
[aisafepy](https://github.com/Vidura-Wijekoon/aisafepy). The scenario evals run
on [Inspect](https://inspect.aisi.org.uk/).

## License

Released under the [Apache License 2.0](LICENSE).
