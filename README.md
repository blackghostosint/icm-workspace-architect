# ICM Workspace Architect

A Claude Code skill that transforms any manual, sequential workflow into a staged, observable AI pipeline — no frameworks, no code, no server. Just folders and markdown files that tell Claude exactly where to go and what to do.

Built on the [Interpretable Context Methodology (ICM)](https://github.com/RinDig/Model-Workspace-Protocol-MWP-) and Model Workspace Protocol (MWP).

> Learn the full system at **[Clief Notes](https://www.skool.com/quantum-quill-lyceum-1116/about?ref=826881671d1f46f8947262af2de90128)** — the community where ICM was developed and taught.

---

## The Problem

Every time you open a new Claude session, you re-explain your project. Claude reads everything in the folder whether it's relevant or not. There's no way to steer the output between steps. The results are inconsistent.

## The Solution

A layered folder structure where Claude reads only what it needs, at the stage it's at, with a human review gate between every step.

```text
workspace/
├── CLAUDE.md              # Routing table — tells Claude where to go
├── AGENTS.md              # One-line pointer to CLAUDE.md (other harnesses)
├── CONTEXT.md             # Workspace overview
├── stages/
│   ├── 01_research/
│   │   ├── CONTEXT.md     # Stage contract: Inputs → Process → Outputs → Check
│   │   ├── references/    # Stable rules and guidelines (Layer 3)
│   │   └── output/        # ← Human edits here before next stage runs
│   ├── 02_script/
│   │   ├── CONTEXT.md
│   │   ├── references/
│   │   └── output/
│   └── 03_production/
│       ├── CONTEXT.md
│       ├── references/
│       └── output/
├── _config/               # Global voice, brand, and style guides
├── shared/                # Cross-stage reference material
└── setup/
    └── questionnaire.md   # One-time onboarding form
```

Each `output/` folder is an edit surface. Claude writes to it. You review it, edit it if needed, then run the next stage. The stage's `## Check` names what gets verified there; a check that isn't a person writes `check.md` beside the output with `pass` or `fail: <why>` on the first line, and a fail stops the run at that stage. That's the whole system.

---

## Install

```bash
claude plugin install your-username/icm-workspace-architect
```

## Usage

In any Claude Code session:

```text
Use the icm-workspace-architect skill to build a workspace for [your workflow].
```

Claude will ask you three questions before creating anything — your Product, your Factory, and your Process — then design the folder tree, show it to you for approval, and build every file.

---

## What Gets Built

| File | Purpose |
| --- | --- |
| `CLAUDE.md` | Layer 0 — routing table, under 50 lines, no project content buried in it |
| `AGENTS.md` | One-line pointer to `CLAUDE.md` so any harness reaches the same map |
| `CONTEXT.md` | Layer 1 — workspace overview with stage map |
| `stages/0N_name/CONTEXT.md` | Layer 2 — stage contract (Inputs / Process / Outputs / **Check**) |
| `stages/0N_name/references/` | Layer 3 — stable rules the model internalizes as constraints |
| `stages/0N_name/output/` | Layer 4 — working artifacts, the human edit surface |
| `_config/` | Global Layer 3 (voice guide, brand, conventions) |
| `shared/` | Cross-stage Layer 3 reference |
| `setup/questionnaire.md` | Onboarding Q&A so the workspace runs without re-explanation |

---

## Use Case Archetypes

The skill recognizes three common starting points:

- **Content Creator** — idea → script → production → distribution
- **Freelancer / Consultant** — client intake → delivery → admin
- **Developer** — planning → src → docs → ops

Pick the closest one, or describe your own. The skill adapts the folder structure to fit.

---

## Why It Works

The folder structure replaces the framework. One agent reads different context at each stage rather than multiple agents coordinating through code. The `AGENTS.md` pointer means switching harnesses needs no edit to the workspace — the folder survives the model. Local scripts handle anything mechanical. Every intermediate output is a file you can open, read, and edit.

For workflows that are sequential, reviewable, and repeatable — this gives you full pipeline capability with no framework to learn, no server to maintain, and no developer needed for day-to-day operation.

The research behind this approach traces back to Unix pipeline design (McIlroy, 1978), multi-pass compiler theory, and context engineering principles articulated by Karpathy (2025) and the LangChain team. The full paper — **Interpretable Context Methodology: Folder Structure as Agent Architecture**, Van Clief & McDermott, [arXiv:2603.16021v2](https://arxiv.org/abs/2603.16021v2) — is included in this repo as [`Interpretable-Context-Methodology.md`](./Interpretable-Context-Methodology.md). Earlier drafts called the same method Model Workspace Protocol (MWP).

---

## Learn More

This skill was built as part of the **Clief Notes** curriculum — a community focused on practical AI workflows for creators, consultants, and builders.

**[Join Clief Notes on Skool →](https://www.skool.com/quantum-quill-lyceum-1116/about?ref=826881671d1f46f8947262af2de90128)**

The full Foundation course (Sections 3.1–3.3) walks through the three-layer architecture, how to customize it for your use case, and the seven most common mistakes to avoid.

---

## License

MIT
