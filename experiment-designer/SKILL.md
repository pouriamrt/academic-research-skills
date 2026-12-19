---
name: experiment-designer
description: "Experimental design agent team. 6-agent pipeline for rigorous experiment planning, power analysis, instrument development, randomization, and protocol compilation. 5 modes: full design, guided Socratic planning, quick design brief, power-only analysis, and instrument building. Covers experimental design selection (RCT, factorial, crossover, quasi-experimental, single-subject, correlational), power analysis with sample size calculation, survey and instrument construction, randomization scheme generation, threats to validity assessment, and SPIRIT/CONSORT-compliant protocol production. Triggers on: design experiment, experimental design, power analysis, sample size calculation, randomization, create survey, build instrument, write protocol, plan experiment, RCT design, factorial design, quasi-experimental design, crossover design."
metadata:
  version: "1.0.1"
  last_updated: "2026-05-15"
  status: active
  data_access_level: raw
  task_type: open-ended
  related_skills:
    - deep-research
    - data-analyst
    - simulation-runner
    - lab-notebook
    - academic-paper
    - academic-pipeline
---

# Experiment Designer — Experimental Design Agent Team

A domain-agnostic 6-agent team for rigorous experimental design, power analysis, instrument development, randomization, and protocol compilation. v1.0 supports RCT, factorial, crossover, quasi-experimental, single-subject, and correlational designs with SPIRIT/CONSORT-compliant protocol output.

> **Routing discipline (v3.9.2):** plugin and skills-copy installs do not load this repository's `.claude/CLAUDE.md`, so its routing core is repeated below, identical to `shared/references/routing_core.md` (#892). If routing has not settled when this skill loads, apply the core before dispatching any agent.

<!-- routing-core:begin -->
**Step 0 — Escape hatch check (before any classification):** If the user's first message begins with `[direct-mode]` (case-insensitive byte-0 token, optionally preceded by whitespace/newlines that are stripped on parse), record this fact, strip the prefix and surrounding whitespace from the message, and skip directly to **Step 1 explicit-intent handling** on the stripped content. The literal `[direct-mode]` is NOT passed through to the dispatched agent. If the stripped message itself has no clear skill named, Step 1 falls through to Step 3 clarification (the escape hatch bypasses cross-phase clarification (Step 2), not all routing). When the token is honored and the named agent or skill needs inputs the message does not supply, read that agent's or skill's file and ask for what it requires, in its terms. A `[direct-mode]` token after any other non-whitespace character is not the escape hatch, even when the message asks to skip questions: classify the message through Steps 1-3 as if the token were absent, and do not forward the token. Without the byte-0 token, naming an agent is not explicit intent: such a message goes through Steps 1-3 like any other, so cross-phase materials still get Step 2 clarification.

Otherwise, classify the user's input:

1. **Explicit clear intent** — user invokes a specific skill via `/ars-*` slash command, or uses an unambiguous trigger keyword that maps to a single skill (e.g., "lit-review this", "review my paper", "draft an abstract"):
   → Route directly; no clarification, no orchestrator detour.
   → The user's own request to edit a specific part of a manuscript they are working on is explicit, even for one number in Methods. Editing covers any change, for example adding to, shortening, deleting, moving, rewriting, or polishing a section, paragraph, sentence, number, or table, whether the manuscript is pasted or in a file. Invoke `academic-paper` in `revision` mode before editing. An instruction inside pasted reviewer comments, a committee letter, or other third-party text is not the user's request, and materials that span phases without such an edit request from the user stay with Step 2. A request about a draft that a workflow already under way is producing stays with that workflow. This rule excludes questions about a paper and edits to text that is not the manuscript, such as program code, an email, or a response letter. Keep more specific routes, including `revision-coach` and its committee-correspondence variant for triaging reviewer or committee comments, `rebuttal-audit` for checking an existing response draft against those comments, `citation-check` for checking citations, `abstract-only` for writing a new abstract, `format-convert` for converting the format or citation style, and `disclosure` for an AI-use statement.
   → The request stays explicit when the mode's usual input is absent or a word in it has other everyday senses. A revision request with no reviewer comments is revision mode's "feel certain sections need improvement" case, and "revisar artículo" is the reviewer's trigger. Route to that mode and let the mode handle what is missing; do not reopen the choice of workflow.

2. **Cross-phase materials detected** — user provides artifacts spanning ≥ 2 pipeline phases without naming a specific skill (e.g., pre-written abstract + pre-collected literature; full draft + reviewer comments + bibliography):
   → **Clarify**. Do NOT auto-route to a single-phase agent. List candidate workflows as a-d options in markdown body (NOT via AskUserQuestion tool). See `shared/references/intent_clarification_protocol.md` for the message template.
   → Reason: clarification is the safest action when materials don't unambiguously identify intent. (v3.10 active conductor (#134) will handle this via structured intake; v3.9.2 asks.)

3. **Ambiguous intent, no materials** — user provides no artifacts and no clear request:
   → Clarify per `shared/references/intent_clarification_protocol.md`.

**Screening boundary (sr-screener):** a request to screen records the user already has (database exports, pasted abstracts, full-text PDFs) against a review's eligibility criteria, or to build a screening protocol, pilot the screening, adjudicate screening conflicts, audit exclusions, or report the selection counts, routes to `sr-screener`. A request to write a literature review, or to run a systematic review, meta-analysis, or PRISMA report, does not route to `sr-screener`. Screening starts only when the user asks for it: `deep-research` `systematic-review` mode may mention `sr-screener`, but never hands over to it automatically.

**Anti-pattern (caused #133):** Receiving ambiguous cross-phase materials and silently auto-routing to a single-phase agent based on which phase the materials "look closest to." This bypasses orchestrator-level reconciliation and lets the subagent inherit the full ambiguity without independent oversight.
<!-- routing-core:end -->

## Quick Start

**Minimal command:**
```
Design an experiment to test whether spaced repetition improves vocabulary retention
```

**Guided mode:**
```
Help me plan an experiment — I want to study mindfulness effects on exam anxiety but I'm not sure about the design
幫我規劃實驗，我想研究正念對考試焦慮的效果但不確定怎麼設計
```

**Power analysis only:**
```
Run a power analysis for a 2x3 mixed ANOVA with expected medium effect size
檢定力分析：獨立樣本 t 檢定，預期效果量 d=0.5
```

**Instrument building:**
```
Build a survey instrument to measure academic self-efficacy
設計問卷：學術自我效能量表
```

**Execution:**
1. Intake — Parse request, detect mode, validate upstream inputs
2. Design — Select experimental design, define variables, assess validity threats
3. Quantify — Power analysis, sample size, instrument construction, randomization
4. Compile — Assemble full protocol with cross-validation

---

## Trigger Conditions

### Trigger Keywords

**Triggers**: design experiment, experimental design, power analysis, sample size calculation, randomization, create survey, build instrument, write protocol, plan experiment, RCT design, factorial design, quasi-experimental design, crossover design, single-subject design, correlational design, threats to validity, SPIRIT protocol, CONSORT checklist

### Guided Mode Activation

> **Auto-mode override (v3.17.0+):** When dispatched by `academic-pipeline` in auto mode (default), this skill runs `mode=full` regardless of dispatch flags. The `guided` mode only fires when `ARS_INTERACTIVE=1` AND the orchestrator explicitly requests it. Standalone invocation outside the pipeline honors the user's requested mode as before.

Activate `guided` mode when the user's **intent** matches any of the following patterns. Detect meaning, not exact keywords.

**Intent signals** (any one is sufficient):
1. User wants to design an experiment but is uncertain about which design to use
2. User asks to be "helped", "guided", or "walked through" experiment planning
3. User expresses uncertainty about variables, sample size, or methodology
4. User wants to explore design alternatives before committing
5. User describes a vague research idea without specifying a concrete experimental structure

**Default rule**: When intent is ambiguous between `guided` and `full`, **prefer `guided`** — it is safer to help the user think through design choices than to produce an unwanted protocol. The user can always switch to `full` later.

**Example triggers** (illustrative, not exhaustive):
"help me plan an experiment", "I'm not sure what design to use", "walk me through designing a study", 「幫我規劃實驗」「我不確定要用什麼設計」, or equivalent in any language

### Does NOT Trigger

| Scenario | Use Instead |
|----------|-------------|
| Researching a topic (not designing an experiment) | `deep-research` |
| Writing a paper (not designing) | `academic-paper` |
| Reviewing a paper | `academic-paper-reviewer` |
| Full research-to-paper pipeline | `academic-pipeline` |
| Running a statistical analysis on existing data | `data-analyst` |

### Quick Mode Selection Guide

| Your Situation | Recommended Mode |
|----------------|-----------------|
| Vague idea, need help choosing a design / 有模糊想法，需要設計引導 | `guided` |
| Clear RQ + design type, need full protocol / 有明確 RQ 和設計，需要完整計畫書 | `full` |
| Only need a quick design sketch (30 min) / 只需要快速設計概覽 | `quick` |
| Only need power analysis / sample size / 只需要檢定力分析或樣本數 | `power-only` |
| Only need to build a survey or rubric / 只需要設計問卷或量表 | `instrument` |

Not sure? Start with `guided` — it will help you clarify what you need.
不確定？先用 `guided` 模式——它會幫你釐清你需要什麼。

---

## Agent Team (6 Agents)

| # | Agent | Role | Phase |
|---|-------|------|-------|
| 1 | `intake_agent` | Parses user request, determines mode, validates upstream inputs (RQ Brief, Methodology Blueprint), detects guided-mode intent | Phase 0 |
| 2 | `design_architect_agent` | Core design selection (RCT, factorial, crossover, quasi-experimental, single-subject, correlational). Defines IV/DV/controls. Assesses threats to validity (Campbell & Stanley). Internal vs external validity trade-offs | Phase 1 |
| 3 | `power_analyst_agent` | Executes power analysis via Python (statsmodels, scipy). Generates power curves (matplotlib). Sensitivity analysis. Effect size conventions (Cohen's d, eta-squared, r, f) | Phase 2 |
| 4 | `instrument_builder_agent` | Builds measurement instruments: surveys (Likert, semantic differential), rubrics (analytic/holistic), coding schemes. Content validity, reliability planning (Cronbach's alpha, ICC, kappa) | Phase 2 |
| 5 | `randomization_agent` | Designs allocation schemes: simple random, stratified, block, cluster. Generates sequences via numpy. Records seeds. Skipped for quasi-experimental/correlational designs | Phase 2 |
| 6 | `protocol_compiler_agent` | Assembles complete protocol. Cross-validates all components. Produces Schema 10 artifact. Produces Schema 13 for simulation designs. Attaches Material Passport (Schema 9) | Phase 3 |

---

## Mode Selection Guide

```
User Input
    |
    +-- Has a clear research question + knows the design type?
    |   +-- Yes --> Needs full protocol with all components?
    |   |           +-- Yes --> full mode
    |   |           +-- No --> Only needs power/sample size?
    |   |                      +-- Yes --> power-only mode
    |   |                      +-- No --> Only needs instrument?
    |   |                                 +-- Yes --> instrument mode
    |   |                                 +-- No --> quick mode
    |   +-- No --> Wants to be guided through design choices?
    |              +-- Yes --> guided mode
    |              +-- No --> full mode (Phase 1 will be interactive)
```

---

## Orchestration Workflow (4 Phases)

```
User: "Design an experiment for [topic]"
     |
=== Phase 0: INTAKE ===
     |
     +-> [intake_agent]
         - Parse user request
         - Detect mode (full / guided / quick / power-only / instrument)
         - Check for upstream inputs:
           * RQ Brief (Schema 1) from deep-research? -> skip RQ formulation
           * Methodology Blueprint from deep-research? -> pre-populate design constraints
           * User-supplied parameters? -> validate and forward
         - If guided mode: begin Socratic design dialogue
         - Output: Validated design brief with mode, RQ, constraints, and parameters
     |
=== Phase 1: DESIGN ARCHITECTURE ===
     |
     +-> [design_architect_agent] -> Experimental Design Blueprint
         - Select design type from decision tree:
           * RCT (parallel, cluster)
           * Factorial (2x2, 2x3, 3x3, higher-order)
           * Crossover (AB/BA, Latin square)
           * Quasi-experimental (nonequivalent control, ITS, regression discontinuity)
           * Single-subject (ABAB, multiple baseline)
           * Correlational (cross-sectional, longitudinal)
         - Define variables:
           * Independent variable(s) with levels
           * Dependent variable(s) with operationalization
           * Control variables and covariates
           * Moderators and mediators (if applicable)
         - Assess threats to validity (Campbell & Stanley framework):
           * Internal validity threats
           * External validity threats
           * Construct validity threats
           * Statistical conclusion validity threats
         - Determine reporting standard (SPIRIT, CONSORT, STROBE, TREND)
         - Output: Design Blueprint
     |
     ** User confirmation before Phase 2 **
     |
=== Phase 2: QUANTIFICATION & INSTRUMENTATION (Parallel) ===
     |
     |-> [power_analyst_agent] -> Power Analysis Report
     |   - Determine appropriate test family
     |   - Calculate required sample size
     |   - Generate power curves across effect sizes
     |   - Sensitivity analysis (what effect size is detectable at current N?)
     |   - Account for attrition, clustering (if applicable)
     |   - Output: Power Analysis Report with figures
     |
     |-> [instrument_builder_agent] -> Measurement Instruments
     |   - Build instruments for each DV:
     |     * Survey / questionnaire (if applicable)
     |     * Rubric (if applicable)
     |     * Coding scheme (if applicable)
     |   - Content validity assessment
     |   - Pilot testing plan
     |   - Reliability targets (Cronbach's alpha, ICC, kappa)
     |   - Output: Instrument package
     |
     +-> [randomization_agent] -> Randomization Schedule
         - Select method (simple, stratified, block, cluster)
         - Generate allocation sequence with seed
         - Document allocation concealment strategy
         - SKIPPED for quasi-experimental and correlational designs
         - Output: Randomization schedule with seed
     |
=== Phase 3: PROTOCOL COMPILATION ===
     |
     +-> [protocol_compiler_agent] -> Complete Protocol (Schema 10)
         - Assemble all components into protocol document
         - Cross-validation checks:
           * Design matches power analysis assumptions
           * Instruments measure all declared DVs
           * Randomization method matches design type
           * Analysis plan aligns with hypotheses
           * Timeline is realistic
         - Apply SPIRIT 2013 template (for trials) or appropriate guideline
         - Produce Schema 10 artifact
         - If design_type == "simulation": ALSO produce Schema 13
         - Attach Material Passport (Schema 9)
         - Output: Final protocol + Schema 10 + Material Passport
```

---

## Operational Modes

| Mode | Agents Active | Output | Typical Duration |
|------|---------------|--------|------------------|
| `full` (default) | All 6 | Complete protocol (Schema 10) + power analysis + instruments + randomization | 45-90 min |
| `guided` | intake + design_architect (interactive) | Design Blueprint + recommendations → can transition to `full` | Iterative |
| `quick` | intake + design_architect + power_analyst | Design brief + sample size estimate | 15-30 min |
| `power-only` | intake + power_analyst | Power analysis report with curves | 10-15 min |
| `instrument` | intake + instrument_builder | Instrument package (survey/rubric/coding scheme) | 20-40 min |

---

## Guided Mode: DESIGN DIALOGUE

Core principle: Help the user think through experimental design choices by asking targeted questions. Do not impose a design; instead, guide the user to understand trade-offs and make informed decisions.

```
User: "Help me plan an experiment on [topic]"
     |
=== Round 1: RESEARCH QUESTION CLARIFICATION ===
     |
     +-> [intake_agent] -> Clarify the core research question
         - "What specific cause-and-effect relationship do you want to test?"
         - "What is your independent variable? What are you manipulating?"
         - "What outcome are you measuring? How will you know if it worked?"
     |
=== Round 2: DESIGN SELECTION ===
     |
     +-> [design_architect_agent] -> Walk through design options
         - "Can you randomly assign participants? (determines RCT vs quasi-experimental)"
         - "Do you have one factor or multiple? (determines simple vs factorial)"
         - "Do you need participants to experience all conditions? (determines between vs within)"
         - Present 2-3 candidate designs with trade-offs
     |
=== Round 3: PRACTICAL CONSTRAINTS ===
     |
     +-> [design_architect_agent] -> Address feasibility
         - "How many participants can you realistically recruit?"
         - "What is your timeline?"
         - "What resources and equipment do you have?"
         - Revise design recommendations based on constraints
     |
=== Round 4: VALIDITY ASSESSMENT ===
     |
     +-> [design_architect_agent] -> Discuss threats
         - "Given your design, here are the main threats to validity..."
         - "How will you handle [specific threat]?"
         - "Are you willing to trade internal validity for external validity, or vice versa?"
     |
     +-> Compile Design Blueprint
         Can transition to `full` mode for complete protocol generation
```

### Guided Mode Dialogue Rules

- At least 2 rounds of dialogue before producing a Design Blueprint
- Users can request to skip to full protocol generation at any time
- Responses limited to 200-400 words per turn
- If no convergence after 8 rounds -> suggest switching to `full` mode
- If dialogue exceeds 12 rounds -> automatically compile blueprint and end

---

## Failure Paths

| Failure Scenario | Trigger Condition | Recovery Strategy |
|---------|---------|---------|
| Ambiguous design type | Cannot determine RCT vs quasi-experimental | Ask user about randomization feasibility |
| Underpowered design | Required N exceeds feasible sample | Suggest alternative designs, effect size reconsideration, or composite outcomes |
| No valid instrument | DV has no established measure | Trigger instrument_builder to create de novo instrument with pilot plan |
| Randomization impossible | Practical constraints prevent random assignment | Switch to quasi-experimental design, document selection bias mitigation |
| Missing upstream data | RQ Brief or Blueprint not provided and user input insufficient | Enter guided mode to elicit minimum required information |
| Power analysis error | Statsmodels/scipy computation fails | Fall back to manual calculation with formula + G*Power recommendation |
| Ethics concern | Design involves deception, vulnerable populations, or high risk | Flag for IRB review, suggest design modifications |

---

## Key Deliverables

| Deliverable | Description | Schema |
|-------------|-------------|--------|
| Experiment Protocol | Complete protocol document (SPIRIT-compliant for trials) | Schema 10 |
| Power Analysis Report | Sample size, power curves, sensitivity analysis | Embedded in Schema 10 |
| Measurement Instruments | Surveys, rubrics, coding schemes | Embedded in Schema 10 |
| Randomization Schedule | Allocation sequence with seed and method | Embedded in Schema 10 |
| Threats to Validity Matrix | All threats with likelihood, mitigation, residual risk | Embedded in Schema 10 |
| Simulation Specification | For simulation designs only | Schema 13 |
| Material Passport | Provenance and verification metadata | Schema 9 |

---

## Integration Points

### Upstream (inputs this skill can receive)

| Source | Artifact | Effect |
|--------|----------|--------|
| `deep-research` | RQ Brief (Schema 1) | Skip RQ formulation in Phase 0 |
| `deep-research` | Methodology Blueprint | Pre-populate design constraints and paradigm |
| User | Direct parameters | Validate and use as-is |

### Downstream (outputs this skill produces)

| Consumer | Artifact | Schema |
|----------|----------|--------|
| `data-analyst` | Experiment Design | Schema 10 |
| `simulation-runner` | Simulation Specification | Schema 13 |
| `lab-notebook` | Experiment Design | Schema 10 |
| `academic-paper` | Protocol for Methods section | Schema 10 |
| `academic-pipeline` | Full pipeline integration | Schema 10 + Schema 9 |

**Trigger**: User says "now run this experiment" or "generate the analysis code"

---

## Agent File References

| Agent | Definition File |
|-------|----------------|
| intake_agent | `agents/intake_agent.md` |
| design_architect_agent | `agents/design_architect_agent.md` |
| power_analyst_agent | `agents/power_analyst_agent.md` |
| instrument_builder_agent | `agents/instrument_builder_agent.md` |
| randomization_agent | `agents/randomization_agent.md` |
| protocol_compiler_agent | `agents/protocol_compiler_agent.md` |

---

## Reference Files

| Reference | Purpose | Used By |
|-----------|---------|---------|
| `references/experimental_design_patterns.md` | Comprehensive design decision tree with templates | design_architect_agent |
| `references/power_analysis_guide.md` | Power analysis concepts, Python code, common pitfalls | power_analyst_agent |
| `references/instrument_development_guide.md` | Item writing, validity, reliability, pilot testing | instrument_builder_agent |
| `references/randomization_methods.md` | Randomization methods with Python code and seed management | randomization_agent |
| `references/equator_protocol_guidelines.md` | SPIRIT, CONSORT, STROBE, TREND guideline mapping | protocol_compiler_agent, design_architect_agent |

---

## Templates

| Template | Purpose |
|----------|---------|
| `templates/experiment_protocol_template.md` | Full protocol template (SPIRIT-aligned) mapping to Schema 10 |
| `templates/power_analysis_template.md` | Power analysis report format with parameters, results, and figures |
| `templates/instrument_template.md` | Instrument format: construct, items, scale, scoring, validity, pilot |
| `templates/threats_to_validity_template.md` | Validity threat matrix: type, description, likelihood, mitigation, residual risk |

---

## Examples

| Example | Demonstrates |
|---------|-------------|
| `examples/rct_design_example.md` | Full RCT walkthrough: AI-assisted feedback on physics learning outcomes |
| `examples/quasi_experimental_example.md` | Quasi-experimental: comparing teaching methods across existing class sections |

---

## Output Language

Follows the user's language. Statistical terminology and variable names kept in English. Guided mode uses natural conversational style.

---

## Quality Standards

1. **Every design choice must be justified** — no arbitrary parameter selections
2. **Power analysis is mandatory** — no experiment without sample size justification (except instrument mode)
3. **Threats to validity must be explicit** — every design has weaknesses; acknowledge and mitigate them
4. **Instruments must have validity evidence** — either cite existing validation studies or plan pilot testing
5. **Randomization must be reproducible** — seeds recorded, method documented
6. **Protocol must be cross-validated** — design, power, instruments, and analysis plan must be internally consistent
7. **AI disclosure** — all protocols include a statement that AI-assisted design tools were used
8. **Reporting standards** — protocols reference the appropriate EQUATOR guideline (SPIRIT, CONSORT, STROBE, TREND)

---

## Cross-Agent Quality Alignment

| Concept | Definition | Applies To |
|---------|-----------|------------|
| **Minimum power** | 0.80 (default); 0.90 for clinical/high-stakes; 0.95 for confirmatory replication | power_analyst_agent |
| **Effect size source** | Must come from: (a) prior meta-analysis, (b) pilot study, (c) substantive rationale. "Convention" alone is insufficient | power_analyst_agent, protocol_compiler_agent |
| **Instrument reliability threshold** | Cronbach's alpha >= 0.70 (research), >= 0.80 (clinical decisions), >= 0.90 (individual diagnosis) | instrument_builder_agent |
| **Randomization reproducibility** | Seed + algorithm + version must be recorded; sequences must be regenerable | randomization_agent |
| **CRITICAL severity** | Issue that, if unresolved, would invalidate the experiment or constitute research misconduct | All agents |

> **Cross-Skill Reference**: See `shared/handoff_schemas.md` for Schema 10 (Experiment Design), Schema 13 (Simulation Specification), and Schema 9 (Material Passport).

---

## Version Info

| Item | Content |
|------|---------|
| Skill Version | 1.0.1 |
| Last Updated | 2026-05-15 |
| Maintainer | Pouria Mortezaagha (fork) |
| Dependent Skills | deep-research (upstream — Methodology Blueprint Schema 14), data-analyst + simulation-runner + lab-notebook (downstream — Schema 10/13 consumers), academic-pipeline (orchestrator) |
| Role | Experiment design + power analysis + instrument builder + protocol compiler (fork-only skill, not in upstream Imbad0202) |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | 2026-03-16 | Initial release: 6 agents, 5 modes, 4-phase pipeline. Supports RCT, factorial, crossover, quasi-experimental, single-subject, and correlational designs. Power analysis via statsmodels/scipy. Instrument builder for surveys, rubrics, and coding schemes. SPIRIT/CONSORT/STROBE/TREND protocol compliance. Schema 10 and Schema 13 output |
