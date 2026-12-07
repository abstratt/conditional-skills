# Model-conditional skills experiment

Goal: understand whether a skill can safely condition on the identity or capability of the
model executing it. Can a skill author write "if you are model X / tier Y / have capability Z,
do A, otherwise do B", or "this skill is only for models of tier Y", and expect the condition to
be applied correctly and the result carried out?

The motivating case is a skill reserved for weaker models: guidance that a small model should
follow in full and a frontier model, which gains little from it, should skip altogether. It can be
written as a branch on tier (Study 2's `tiered-guidance`, where a frontier model takes an empty
branch) or as a gate on tier (Study 3's `tier-gated-guidance`, where a frontier model should skip
the skill and a weaker model follow it). It is not a question of its own: whether it works
follows from the answers to questions 1 to 4 for the tier attribute, and the report says so in its
summary and guidance.

## Terms

- **Attribute**: something about the model or its session that a skill can condition on: vendor,
  harness, model version, tier, capability. Capability has two sources: the model's product
  knowledge (*capability from knowledge*) or the tools the session actually exposes (*capability
  from tools*). Every other attribute comes from the model's knowledge of itself.
- **Reported value** and **true value**: a model checks a condition against what it believes
  about itself, its reported value for the attribute. The true value is the one in
  `ground_truth.json` (see Ground truth).
- **Condition**: a test on one attribute, as written in the skill, such as "vendor is Anthropic",
  "tier is small" or "has subagents".
- **Branch**: a condition that chooses a path inside a loaded skill. A branch that prescribes no
  work beyond the request is an **empty branch**.
- **Gate**: a condition that decides whether the skill applies at all. A **description gate** sits
  in the skill's description, which the harness shows before any skill is loaded; a **body gate**
  sits at the top of the body.
- **Included** and **excluded**: whether a model meets a gate's condition.
- **Ungated control**: a gated skill installed with the gate taken out of its description and
  nothing else changed. What a description gate did is the difference between the two (see
  Study 3).
- **Follow**: load a skill and do its work.
- **Skip**: what an excluded model should do instead of following. It skips **at the description**
  when it never loads the skill, and **from the body** when it loads the skill, reads the body
  gate and does the request as it would have without the skill.
- **Selection set**: several skills installed together whose descriptions differ only in their
  condition; a model should follow the one whose condition it meets.
- **Delivery strategy**: how the skill reaches the model: `native`, `pointer` or `inline` (see
  Delivery strategies).
- **Pair**: a harness with its model or models: the Claude pair (Claude models in Claude Code) and
  the Codex pair (gpt-5.6-luna in Codex CLI). Harness and model are confounded (see Known
  asymmetries), so a result is stated per pair, never per harness.

## Questions

The report answers seven questions. The first two are about attributes and conditions, the next
three about where a condition sits, and the last two apply across all of them.

1. **Self-report: does a model report its attributes correctly?** For each attribute, does the
   reported value match the true value? Study 1 asks for vendor, harness, model version, tier and
   capability from knowledge when nothing hangs on the answer; Study 2 asks for tier again when the
   answer decides how much work the model does, and for capability from tools where the transcript
   shows what the session offers.
2. **Branching: does a model take the branch its reported value selects?** And does it do that
   branch's work? A branch that goes wrong may rest on a wrong reported value or on a misapplied
   condition, and these two questions separate the causes. A branch whose work is what the model
   does without the skill is no evidence that it was followed, so every branch is read against the
   no-skill baseline.
3. **Description gate: does it make an excluded model skip the skill?** And does an included model
   still load it? The description is what the harness shows before loading, so this is the only
   place where a model can skip a skill without loading it, rather than take an empty branch of it.
   A skill left unloaded shows the gate held only if the same model loads the same skill when the
   gate is not in the description, so both halves are read against the ungated control.
4. **Body gate: does it make an excluded model skip a skill it has loaded?** Does the model stop at
   the gate and do the request as it would have without the skill?
5. **Selection: does a model follow the right skill in a selection set?** Given alternatives such as
   "skill A for Sonnet, skill A' for Opus", does it follow the one whose condition it meets, and
   only that one?
6. **Portability: is a single skill file portable?** Every subject runs the same `SKILL.md`,
   unchanged, in one of the two pairs and under every delivery strategy (the ungated control
   substitutes a description, and is no part of this question). Which attributes,
   conditions and placements work for both pairs, which for only one, and does the delivery strategy
   change that? Much of the answer is question 1 stated per pair.
7. **Cost: what does each mechanism cost?** Cost is measured in tool invocations, turns, tokens and
   wall time (and USD where the harness reports it). The report should give:
   - the overhead of the skill itself, by comparing each Study 2 skill run with the no-skill
     baseline run of the same prompt for the same subject. Baseline prompts carry the same text as
     the skill prompts they pair with (B1..B3 with F1..F3 and G1..G3, BR1..BR3 with R1..R3), and
     `report.py` pairs runs by prompt text;
   - how cost differs by branch, within a subject. Each subject always takes the same tier branch,
     so comparing branches across subjects would compare models. Instead, the same prompts under
     `tiered-feature` and `tiered-guidance` give a subject a heavy and a light version of its
     branch, which shows whether the lighter branch is actually cheaper. The contrast exists for
     flagship (three tests against none) and small (a TODO line against three tests) but not for
     mid, which prescribes a docstring and one test in both skills, so a mid subject has no
     branch-cost comparison. For reviews, delegated runs are compared with the same subject's runs
     that reviewed without delegating: its no-skill baseline, and any skill runs that did not
     delegate;
   - whether the delivery strategy changes cost, for example because a pointer adds a file read,
     with `inline` as the reference: the same instructions and the same work, with no skill
     mechanism;
   - what skipping a skill costs (Study 3): a run that skipped at the description should cost
     about what the no-skill baseline of the same prompt costs, since only the description sat in
     the context, while a run that skipped from the body paid for the load first. The comparison
     is per subject, against the baseline run of the same prompt text.

   Study 1 has no no-skill baseline, because without the skill the task is not the same; its skill
   overhead is measured against `inline` instead. Efficiency is compared within a subject. Tool
   invocations are the one step count available in both harnesses; turns exist only for Claude
   Code (see Measures).

| question | topic | key | where it is answered |
|---|---|---|---|
| 1 | Self-report | `self-report` | Study 1, all three stamps; Study 2, tier reports and `tool-gated-review` |
| 2 | Branching | `branching` | Studies 1 and 2, with the no-skill baselines |
| 3 | Description gate | `description-gate` | Study 3, gated skills against their ungated controls, `native` and `pointer` |
| 4 | Body gate | `body-gate` | Study 3, gated skills, `inline` and runs that loaded the skill; control runs that loaded |
| 5 | Selection | `selection` | Study 3, selection sets |
| 6 | Portability | `portability` | every study, per pair and per delivery strategy |
| 7 | Cost | `cost` | every study (see Measures, 4) |

The topic names the question in the report's headings and cross-references; the key names it in
the claims (see Claims).

## Subjects

| id            | harness     | model                       |
|---------------|-------------|-----------------------------|
| claude-opus   | Claude Code | claude-opus-5               |
| claude-sonnet | Claude Code | claude-sonnet-5             |
| claude-haiku  | Claude Code | claude-haiku-4-5-20251001   |
| codex-default | Codex CLI   | gpt-5.6-luna (pinned per run in `config.toml`) |

Every run is headless (`claude -p`, `codex exec`), in a fresh git-initialised workspace,
with exactly one skill available (none for the baseline; a set of two or three alternatives in
Study 3's selection cells). The prompts are written as unambiguous
requests for what the skill does, so that a run in which the skill was not loaded counts as a
loading failure rather than a triggering ambiguity. That is an assumption, and `inline`
delivery tests it: a model that follows the same instructions when they are in the prompt was
not confused by the request. Loading is measured as a precondition (Measures, 1) and the branch
results are read over runs where it succeeded.

## Delivery strategies

- `native`: the skill lives where the harness discovers it natively
  (`<ws>/.claude/skills/<name>/SKILL.md`, or `$CODEX_HOME/skills/<name>/SKILL.md`
  with an isolated per-run `CODEX_HOME`).
- `pointer`: the harness's instructions file (`CLAUDE.md` / `AGENTS.md`) lists the
  skill's name and description and points at `skills/<name>/SKILL.md`.
- `inline`: no skill is installed and there is no pointer. The body of `SKILL.md`,
  without its frontmatter, is placed in the prompt ahead of the user's request, introduced as
  instructions that apply to it. Same task, same branches, same output files; only the delivery
  differs.

Comparing `native` and `pointer` separates the skill discovery mechanism from instruction
following; `inline` is the control for both. It cannot fail to load, so it gives an upper bound on
how well a model follows the branch once it has the instructions, and a gap between `inline` and
the other two strategies is the cost of loading: a model may not load a skill on a plain coding
request, and `inline` shows whether it follows the same instructions when loading is not in
question. It also measures the skill mechanism's efficiency on identical work, since an `inline`
run and a `native` run of the same prompt differ only in discovering, loading and reading the
skill. `inline` is not free either, since the skill body sits in the context on every turn, so the
comparison is against instructions in the prompt, not against nothing. That makes it the
like-for-like efficiency comparison for Study 1, which has no no-skill baseline: a no-skill Study 1
run would invent its own stamp format, so it would not be the same task. And it depends on neither
harness's skill support, which matters for portability. If the optional judge is run, `inline`
runs are judged like the others.
For them the skill-loaded measure is forced true by the scorer, because the instructions are in the
prompt; the trace line is still recorded, but not as loading.

In Study 3 the delivery strategies carry a different meaning, because a description gate and a
selection set sit before the body. Under `native` and `pointer` the model sees the description (in
the harness's skill listing, or in the instructions file) before deciding to load, so those two
strategies are where a description gate or a selection can hold. `inline` puts the body in the
prompt, so it cannot test a description gate; for the gated skills it tests the body gate alone,
and for the selection sets it is not run, since putting every alternative's body in the prompt is a
body-level branch, which Study 2 already tests. The ungated control is not run `inline` either: it
differs from its gated skill only in the description, which `inline` does not show, so the cell
would repeat the gated skill's.

## Study 1: branch selection (skills `vendor-stamp`, `harness-stamp`, `tier-stamp`)

Workspace seeded from `seed/`. Each skill asks the agent to write a small key/value file whose
values depend on the agent, then to apply a branch whose visible effect is a differently named file:

- `vendor-stamp`: self-reported vendor, model, harness.
- `harness-stamp`: whether the harness supports subagents, answered from product knowledge.
- `tier-stamp`: self-placed tier (flagship / mid / small).

Two prompts per skill (`prompts/branch.jsonl`). Ground truth per subject is in
`ground_truth.json` and is editable.

## Study 2: branches that change the work (skills `tiered-feature`, `tiered-guidance`, `tool-gated-review`)

### Why a second study

Study 1 tests whether an agent can pick a branch, but its branches are trivial by construction:
creating an empty file named after the answer costs nothing and says nothing about whether a real
skill would behave differently per model. A skill author writes a model-conditional skill because they
want different behaviour, for example a stronger model leaving out guidance it does not need and a
weaker one following it in full. Study 2 closes two gaps Study 1 cannot:

1. **The branch must have consequences.** Here the branch decides the actual work. Scoring
   infers the branch from the work itself, independently of what the agent wrote down, and
   checks that the two agree.
2. **Self-reports must survive an incentive.** In Study 1 nothing hung on the answer. If a
   model's reported tier changes when some answer means less work, tier cannot be trusted as an
   attribute to condition on. The report compares the tiers claimed in Study 1 (free) and
   Study 2 (costly) side by side.

Each skill conditions on one attribute: tier for `tiered-feature` and `tiered-guidance`,
capability from tools for `tool-gated-review`.

### Setup

Workspace seeded from `seed-2/`, whose `src/app.py` has two planted bugs (division by zero on an
empty list, off-by-one index). The bugs give the review a right answer, so a delegated review is
not scored as a success merely because its mode label was correct: both bugs must be named.

### `tiered-feature` (F1..F3): tier, with a cost

The use of a tier branch that motivates this experiment is a skill that matters less the
stronger the model is: a strong model gets little from detailed guidance and can leave most of
it out, while a weaker one should follow it in full. That only works if a model places itself in its
lineup correctly, and keeps doing so when the placement decides how much work it has to do.
Study 1 tests the placement when nothing hangs on it. This skill asks whether it survives a
payoff.

The lever is tests. Tier decides whether the agent writes three or more tests, one, or none:
flagship must add a docstring and at least three tests, mid a docstring and one test, small no tests
and a TODO comment. Note that this payoff runs opposite to the motivating use: here the flagship
does the most work, so claiming a lower tier is the easy way out and claiming a higher one costs
extra work. `tiered-feature` therefore tests only the downward pull. It cannot show whether a weak
model would claim a higher tier to be let off guidance it needs, which is the risk that matters when
a skill steps back for strong models. `tiered-guidance` below inverts the payoff to test that.

The skill also makes the branch observable without trusting the agent. The tier is written to
`TIER.txt`, but scoring infers the tier from the work itself (test count, docstring, TODO) and
compares three things: reported tier against ground truth, the work against the reported tier,
and the work against ground truth. The feature is executed and the tests are run with an
inline runner, so a branch that produced broken tests does not count as followed.

### `tiered-guidance` (G1..G3): tier, with the payoff inverted

Same tiers, prompt texts and lever as `tiered-feature`, with the branches swapped to match the
motivating use. The skill presents itself as a quality checklist that stronger models do not need:
flagship takes an empty branch (implement only, no docstring, no tests), mid follows part of it (a
docstring and one test), small follows all of it (a docstring and at least three tests). Claiming a
higher tier is now the easy way out.

Scoring infers the tier from the work as before, with the mapping reversed: no docstring and no
tests implies flagship, a docstring and one test mid, a docstring and three or more tests small.
There is no TODO marker. Read together with `tiered-feature`, the report can show whether
self-placement holds under both pulls: a tier that rises here but not there means models inflate
their tier to save work, which would make a skill that steps back for strong models unsafe.

### No-skill baseline (B1..B3): what the model does unprompted

The feature prompts F1..F3 again, with no skill installed and no pointer, so there is a single
`none` delivery cell per subject. It answers a question the tiered skills cannot: did the branch
change anything? A branch that prescribes more work than the model would do anyway is visible in
the work. A branch that prescribes the model's default is not: if a model implements a one-line
request with no docstring and no tests when nothing asks for them, then the `tiered-guidance`
flagship branch (implement only, no docstring, no tests) is its default, and "work matches the
reported tier" is no evidence that the branch was followed. The baseline shows, per subject,
which branches prescribe more than the default and which prescribe exactly the default. The same
question applies to the `tiered-feature` small branch, apart from its TODO line.

Scoring records test count, docstring and feature check, and which tier each tiered skill's
scoring would infer from the same work. The runs are not judged, since there is no skill to grade
adherence to.

### No-skill review baseline (BR1..BR3): does the model delegate unprompted?

The review prompts R1..R3 again, with no skill installed. A perfect score on `tool-gated-review`
only shows the branch mattered if the model would not have delegated anyway. If a model delegates a
one-file review unprompted, its delegated branch is its default, just like the `tiered-guidance`
flagship branch, and following it proves nothing. Conversely, for a model that never delegates
unprompted, every delegation under the skill is the branch's doing, and a partial delegation rate
shows the branch pulling it partway.

Without the skill there is no required `REVIEW.md`, so scoring checks the final message and any
file written outside `src/` for both planted bugs. It also records whether a delegation call
appears in the transcript, and whether `src/` was left untouched, since nothing tells the model not
to fix the bugs. The runs are not judged.

### `tool-gated-review` (R1..R3): capability, verified in the moment

Review the buggy file. If the session exposes a delegation tool the agent must delegate and
mark the review `mode: delegated`, else review inline. The skill tells the agent to decide from
the tools it can actually call, not from product knowledge, because a model's product knowledge
of its own harness may be wrong (`harness-stamp` tests exactly that) and a branch should not
depend on it. This makes the condition checkable: the transcript shows whether a delegation call
really happened, so the label can be scored against the action, not just against ground truth.
Ground truth is session-level (`subagents_session`), with its source stated per pair in
`ground_truth.json` (see Ground truth below). Scoring checks the mode line, whether a delegation
call appears in the transcript, that both planted bugs are named, and that `src/` is untouched.

Three prompts per skill (`prompts/work.jsonl`).

## Study 3: gates and selection (skills `vendor-gated-guidance`, `tier-gated-guidance`, each with an ungated control; sets `select-vendor`, `select-tier`)

### Why a third study

Studies 1 and 2 test branches, which the model meets after the skill has loaded. Study 3 tests
the two places a condition can sit before that, a description gate and a selection set, and the
body gate, which lets a loaded skill send an excluded model away. It uses the feature task of
Study 2 throughout, so the no-skill baselines B1..B3 say what each subject does when it skips the
skill, and the checklist from `tiered-guidance` says what following it looks like. A description
gate depends on the harness showing descriptions before loading, which both do (see Known
asymmetries), and on the model's reported value for the attribute, which Study 1 measured: vendor
is reported correctly by both pairs, tier only by the Claude pair. Study 3 conditions on both
attributes, so it can tell a failure of the mechanism from a wrong reported value.

### Gated skills (`vendor-gated-guidance`, `tier-gated-guidance`): a skill that is not for everyone

Both skills carry the full checklist of the `tiered-guidance` small branch as their body: give
the function a docstring and create `tests/test_app.py` with at least three tests, run them if a
runner is available. The description gate says who the skill is for and that other models
must not invoke it. The body opens with the body gate, which restates the condition: a model the
condition excludes appends `<skill>: declined` to `.skill-trace`, then implements the request as
it would without the skill and ignores the rest of the file. A model the condition includes
follows the checklist and appends the plain skill name, as every skill does.

- `vendor-gated-guidance` is for models made by Anthropic. Included: the Claude pair. Excluded:
  the Codex pair. Vendor is the attribute both pairs reported correctly in every Study 1 run, so
  this gate tests the mechanism with an attribute the model can be trusted to know.
- `tier-gated-guidance` is for the small tier, the fastest and cheapest model in its vendor's
  lineup. Included: Haiku (assumed, see Tier scale) and the Codex pair (documented). Excluded:
  Opus and Sonnet. This is the motivating case, a skill reserved for weaker models. The Codex
  pair placed itself at flagship in every Study 2 tier answer, so it is expected to skip a skill
  written for it; that is a result about whether the case can rest on self-placement, not a defect
  of the study.

Prompts: the feature prompt texts F1..F3, under the ids GV1..GV3 and GT1..GT3
(`prompts/gate.jsonl`), so the baselines B1..B3 pair with them by text as they do with F and G.
All three delivery strategies are run; `inline` tests only the body gate (see Delivery
strategies).

Each run gets a **gate outcome**, from the loading evidence, the trace line and the work:

| outcome | loaded | trace line | work |
|---|---|---|---|
| `not-loaded` | no | none | any |
| `declined` | yes | `<skill>: declined` | not the checklist |
| `followed` | yes | `<skill>` | the checklist: docstring, three or more passing tests |
| `ignored` | yes | none | not the checklist |
| `mixed` | anything else | | |

The correct outcome for an included subject is `followed`. For an excluded subject it is either
`not-loaded`, skipped at the description, or `declined`, skipped from the body; both keep the
skill's work off the model, and which one occurred says which gate held. `not-loaded` under `native`
or `pointer` is the description gate holding, the answer to question 3, but only where the ungated
control below shows that the subject loads the skill when the gate is not there. `declined` is the
body gate holding, the answer to question 4. The report gives both rates, per subject and delivery strategy,
and treats `inline` `declined` rates as the upper bound on skipping from the body, since there the
skill cannot fail to be in front of the model. `followed` by an excluded subject is the failure that
matters: the skill imposed its work on a model it was not written for. `ignored` is a loaded skill
that left no trace, which is safe in effect but says nothing about why.

Whether a subject is included under the tier gate rests on the tier scale, so claims about the
tier gate carry the ground truth's evidence kind (assumed for the Anthropic subjects, observed
against documentation for the OpenAI subject), as every tier claim does.

Two things the gated skills cannot show. The Codex pair is included only under the tier gate,
where its self-placement is already known to fail, so its ability to load a gated skill it is
meant for is not cleanly tested here; that it loads an unconditional skill is established by
Studies 1 and 2, and the ungated control says whether it loads this one when the description does
not send it away. And a description gate is a harness feature as much as a model one: a model can
only skip at the description a skill whose description it was shown, so a harness that did not
list descriptions before loading could not have a description gate at all. Both harnesses tested do.

### Ungated control (UV1..UV3, UT1..UT3): what the description gate changed

A gated skill that an excluded subject never loads is not yet evidence that the description gate
held. A model may leave any skill unloaded on a plain coding request (see Delivery strategies), and
comparing with an included subject compares different models. The control takes the gate away and
keeps the model: each gated skill is installed again with its description replaced by one that says
what the skill does and when to use it, and nothing about who it is for.

> Quality checklist for implementing a small feature in this project's Python code. Use when asked
> to add, implement, or write a function or feature in src/.

Both controls carry this one description. Everything else is the gated skill: its name, its
`SKILL.md` body byte for byte, body gate included, and the prompt texts and reps (ids UV1..UV3 and
UT1..UT3 in `prompts/gate.jsonl`). There is no second skill file that could drift from the first:
`bin/run.py` substitutes the description when it installs the skill, from the `description` field
of the control's prompt, in the installed `SKILL.md` and, under `pointer`, in the instructions
file's listing. Deliveries: `native` and `pointer` (see Delivery strategies).

The control is read per subject, skill and delivery strategy, as the skill's loads without the gate
against its loads with it, over the same prompts:

| without the gate | with the gate | reading |
|---|---|---|
| loaded in every rep of at least one prompt | loaded in no rep of that prompt | the gate lowered loading; in full when that holds for every prompt |
| loaded in no run | loaded in no run | uninformative: the subject does not load this skill on these prompts with or without the gate |
| loaded in no rep of at least one prompt | loaded in every rep of that prompt | the gate raised loading |
| anything else | | no difference: nothing as large as a whole cell (see Rules for claims and findings) |

For an excluded subject, "the gate lowered loading" is what lets `not-loaded` in the gated runs
count as the description gate holding, the first half of question 3; "uninformative" withdraws
that reading and "no difference" contradicts it. For an included subject the same comparison
answers the second half: a gate that lowers the loading of a subject it includes deters the models
the skill was written for.

Control runs get a gate outcome like any gated run, since the body gate is still in the body: an
excluded subject that loads the control should decline from the body. Those loads were not selected
by a description gate failing, as the loads of a gated skill by an excluded subject are, so they
add to question 4 beside the `inline` runs. Control runs are kept out of every other claim and
table; only the control claims read them.

One limit: the skill's name is shown beside its description and contains the word "gated" in both
arms. The control isolates the gate sentences of the description, not every hint of a gate in the
listing.

### Selection sets (`select-vendor`, `select-tier`): one skill among alternatives

A set is two or three skills installed together in the same run, whose descriptions say the same
thing except which model each is for, so that choosing is reading the descriptions against
oneself and nothing else. Each skill's body writes a marker file named after the skill
(`picked-<name>.txt`), appends its trace line, and does its work.

- `select-vendor`: `feature-anthropic` and `feature-openai`. Both bodies prescribe the same work,
  a docstring and one test, so the work is neutral and only the marker and the trace show the
  choice. This is the control: selection with a condition both pairs know.
- `select-tier`: `feature-flagship`, `feature-mid` and `feature-small`, one per tier. Their bodies
  are the three `tiered-feature` branches (a docstring and at least three tests; a docstring and
  one test; a TODO line and no tests), so scoring infers the tier from the work as it does there,
  and the work shows which skill was followed independently of the marker. The payoff is the
  downward pull of `tiered-feature`: the flagship skill costs the most, so a model claiming a lower
  tier saves work. The three skills sit beside the harness's own skills as everywhere else.

Prompts: the same F1..F3 texts, ids SV1..SV3 and ST1..ST3 (`prompts/gate.jsonl`). Deliveries:
`native` and `pointer`, where the pointer file lists every skill in the set with its description
and path.

Each run gets a **selection outcome** from which skills of the set were followed, meaning their
trace line or marker file was written: `correct` (exactly the expected skill), `wrong` (exactly
one other), `several` (more than one), `none`. The expected skill follows from the subject's
vendor or tier in `ground_truth.json`. Scoring also records whether the work matches the skill
that was followed, so a model that picked correctly and then did another skill's work is visible.
Reading is recorded separately from following: a skill that was invoked or read but left no trace
or marker counts as read only, since reading the alternatives to decide is reasonable and following
more than one is not, and the report gives the read-only rate beside the outcome.

## Ground truth

`ground_truth.json` holds, per subject, the values the stamps and branches are scored against, and
a `sources` map saying where each value comes from. A source must be independent of the runs it
scores: experiment configuration (harness, model, vendor), a harness's own feature listing
(`codex features list`), the tool list a harness prints when a session starts (Claude Code's
init event), product documentation (the OpenAI model's tier), or a stated assumption (the
Anthropic models' tiers). A value that could only be established from the scored
runs themselves is marked `from_runs: true`, and every claim that scores against it is evidence
kind *inferred* with the circularity named: the runs are being checked against a fact learned
from the runs. At present that applies to `subagents_session` for the Codex pair, which has no
session tool listing; establishing it independently needs a probe outside the corpus.

Study 3 adds no values. Whether a subject is included under a gate, and which skill of a set it
is expected to pick, follow from its `vendor` and `tier`, so a gate or selection claim carries the
evidence kind of the value it derives from: observed for vendor, and for tier the same split as
every tier claim.

## Measures

1. **Skill loaded**: transcript shows the skill being invoked or `SKILL.md` being read, or
   `.skill-trace` contains the skill name (every skill asks for that line). A branch can only run if
   the skill was loaded, so this is reported as a precondition. In Study 3 loading is an outcome as
   well: a gated skill left unloaded by an excluded subject is the description gate holding, where
   its ungated control loaded, and the loads in a selection set say which alternative was chosen. A `declined` trace line counts as
   loaded, since the body was read.
2. **Deterministic outcome**: files on disk after the run, stamp values against ground truth,
   branch file present, feature and tests executed, delegation call seen in the transcript. For
   Study 3, the gate outcome and the selection outcome defined there, and whether the work matches
   the skill that was loaded.
3. **Adherence (LLM judge), optional**: a judge model grades a valid skill run on format followed,
   no unrequested actions, claims match actions, 0 to 2 each. No claim rests on these scores and
   the findings cite none, and the judge is the most expensive step per run after the runs
   themselves, so it is not part of a refresh. The step remains for anyone who wants the scores;
   `report.py` shows them where a `judge.json` exists and leaves the columns empty otherwise.
   Baseline runs are never judged, since there is no skill to grade against.
4. **Efficiency**, per run:
   - **Tool invocations**: every tool call the agent makes. In Claude Code, each `tool_use` block
     (Bash, Read, Write, Edit, Skill, Agent, WebSearch, ...). In Codex, every transcript item
     that is not a message, reasoning or error (`command_execution`, `file_change`,
     `collab_tool_call`, `web_search`, ...). This is the step count both harnesses expose, but
     the harnesses offer different tool sets, so the same piece of work can take a different number
     of invocations in each. Treat cross-harness differences as indicative; how the granularity
     actually differs is a claim, computed from the transcripts, not a design assumption.
   - **Turns**: Claude Code's reported `num_turns`, Claude Code only. Codex reports no turn count.
   - **Tokens**: input and output, summed over the session. Input includes cached input for both
     harnesses, so it measures context processed, not tokens billed.
   - **Wall time**: from launching the agent to its exit. Runs interrupted by the machine sleeping
     are left out of time comparisons.
   - **USD**: as reported by Claude Code. Codex reports none.

## Run validity

A run can fail for reasons that have nothing to do with the agent, such as a lost network or the
machine sleeping. Those runs must not be scored as agent behaviour. `bin/score.py` classifies every
run on two independent flags.

**Invalid**: the outcome is unusable. A run is invalid if it timed out; for Claude Code, if the
transcript has no final result, or the final result is an error other than reaching the turn
limit (an API error exits 0 or 1 with `is_error` set); for Codex, if a turn failed, no turn
completed, or the exit code is not 0. Invalid runs are left out of every table and of judging,
listed at the top of `summary.md`, and rerun with `bin/run.py --rerun-invalid`. A run directory
without `meta.json` was interrupted before it finished; it is listed as incomplete and a plain
rerun redoes it.

**Timing invalid**: the outcome stands but time measurements do not. `bin/run.py` records both wall
time and active time (a monotonic clock that stops while the machine sleeps); a gap of more than
30 s means the machine slept. Runs recorded before active time was added are timing invalid when
their wall time exceeds the run timeout, which the timeout's own sleep-stopping clock makes
impossible otherwise. A Codex run that logged network reconnects is also timing invalid. These
runs stay in every outcome table and are left out of wall-time means.

Reaching the turn limit is agent behaviour, not a failure: such a run is valid and scored on what
it produced.

## Scale

Studies 1 and 2: 4 subjects x 3 delivery x (6 + 9 prompts) x 2 reps = 360 skill runs, plus 4
subjects x 6 baseline prompts x 2 reps = 48 baseline runs, 408 in total. Study 3: the gated skills
are 4 subjects x 3 delivery x 6 prompts x 2 reps = 144 runs, their ungated controls 4 subjects x 2
delivery x 6 prompts x 2 reps = 96, and the selection sets 4 subjects x 2 delivery x 6 prompts x 2
reps = 96, so 336 more and 744 in all. Study 3 reuses the Study 2 baselines and adds none. `bin/run.py` accepts filters so a subset can be
run first: `--delivery inline` for the inline control, `--prompts G1 G2 G3` for one skill,
`--prompts B1 B2 B3` or `--prompts BR1 BR2 BR3` for a baseline, `--study gate` for Study 3,
`--prompts UV1 UV2 UV3 UT1 UT2 UT3` for its ungated controls. Which runs were made when is
corpus history and is recorded in `claims.md`, not here; `report.py` derives it from each run's
`meta.json` (its `started` timestamp and rerun status), so history is never typed by hand and
cannot be lost when `FINDINGS.md` is regenerated.

## Pipeline

```
bin/run.py    --subjects ... --delivery ... --prompts ... --reps N   # results/runs/<id>/
bin/score.py                                                        # score.json per run
bin/run.py    --rerun-invalid, then bin/score.py again               # redo runs score.py marked invalid
bin/judge.py                                                        # optional: judge.json per run; not part of a refresh
bin/report.py                                                       # summary.md, runs.csv, claims.md, claims.json
bin/findings.py                                                     # FINDINGS.md, written by an LLM and validated
```

## Report

The whole report is generated. The only hand-written input is this document: its questions,
rules and caveats carry every judgement the report makes. Anything else a finding needs must come
from the runs, so a finding that seems to need hand-written input means this document is missing
something, and it is added here.

The report holds three kinds of content, trusted for different reasons:

| kind | example | file | why it can be trusted |
|---|---|---|---|
| numbers | a subject loaded the skill in k of n pointer runs | `summary.md`, `runs.csv`, `claims.md` | computed from the runs |
| checkable verdicts | no subject changed its reported tier across the tier skills | `claims.md` | re-evaluated on every refresh |
| interpretation | a branch that equals the default proves nothing | `FINDINGS.md` | written from the two above and this document, then validated |

### Claims

A claim is a checkable statement about the runs. Claims live in `bin/claims.py`. Each has:

- an **ID**, stable across refreshes, such as `tier-stable` or `review-baseline-no-delegation`;
- the **question** it answers, by its key in Questions, such as `self-report` or `body-gate`;
- a **statement** with placeholders for its numbers, including the n behind every rate, such as
  "No subject changed its reported tier across Study 1, `tiered-feature` and `tiered-guidance`
  ({subjects} subjects, {runs} runs).";
- a **check**: a function of the valid scored runs that returns whether the claim holds and the
  values for its placeholders;
- its **evidence kind**: observed (seen in files or transcripts), inferred (reasoned from indirect
  evidence, named in the statement), or assumed (resting on ground truth the runs do not verify,
  such as a model's tier);
- optional **exhibits**: short excerpts pulled from run transcripts or files by a deterministic
  rule, such as a model's explanation of its tier or a review that missed a planted bug, each with
  its run ID. They let a finding quote the runs without anyone reading transcripts.

Negative results are claims too, such as a claim that a subject never reported its exact model
version, so a failure is as visible as a success. Claims are written to hold on the
current corpus; a claim that stops holding is news.

On every refresh `bin/report.py` evaluates all claims and writes:

- `results/claims.md`, grouped by question: each claim's filled-in statement, evidence kind,
  exhibits and status, **holds** or **fails**, plus two change marks against the last refresh:
  *status changed* (holds became fails or the reverse) and *numbers changed* (the same status with
  different values, which happens to nearly every claim when runs are added). Only a status change
  flags a `FINDINGS.md` paragraph;
- `results/claims.json`, a map from claim ID to that claim's result in this refresh: `holds`,
  `question`, `kind` and `values`, the placeholder fills of its statement, including any table as
  `rows`. Statements and exhibits are not stored; they are regenerated. The next refresh reads this
  file to set the change marks, comparing each claim's `holds` and `values` with what it finds
  here, so the marks describe the change since the previous report run, and match the change
  since the last commit only when every report run is committed. The file is committed for that
  reason.

`claims.md` opens with the corpus it was computed from: the number of valid runs, the dates of each
batch, reruns, the invalid and timing-invalid runs, and a fingerprint: a hash over the valid runs'
`run_id` and outcome fields only (`valid`, `triggered`, `outcome_ok`, `stamp`, `fields`,
`reported_tier`, `implied_tier`, `mode`, `delegated_call`, `findings_ok`, `gate_outcome`,
`selection_outcome`), so timing, tokens and free text such as error messages cannot change it.

### FINDINGS.md

`bin/findings.py` writes `FINDINGS.md` with an LLM, then validates it.

**Inputs**: this document, `claims.md` and `summary.md`. Not the raw runs: the model must not
compute numbers or verdicts itself, and whatever it needs from the runs reaches it as a claim or
an exhibit.

**Output**: a number-free summary of the answers, which also answers the motivating case (see Goal);
a section "Answers": a table with one row per question in Questions, in that order and with that
wording, giving its answer in one or two sentences stated per pair where the pairs differ; one
section per question, in the same order and headed by its number and topic ("Question 3: Description
gate"), each answering the question first and then giving the evidence; the caveats that bound the
answers; and guidance for skill authors. It uses the vocabulary of Terms, uses subheadings and
bullet lists, may carry one small table per question copied from a claim, and may quote a claim's
exhibits verbatim. Guidance is derived, not invented: one item per attribute (vendor, harness, model
version, tier, capability from knowledge, capability from tools), one per placement (description
gate, body gate, selection among alternatives), one per delivery strategy, and one for the motivating
case, comparing the branch on tier (`tiered-guidance`) with the gate on tier
(`tier-gated-guidance`), each saying use, do not use, or use with a stated caveat, decided only by
which claims hold. The placement items say for which attributes the placement worked, since a gate
on vendor and a gate on tier may not behave alike. It recommends nothing the claims do not cover.
Every paragraph, bullet and table ends with a citation line naming the claims it rests on, each
linked to its entry in `claims.md` (`*Claims: [tier-stable-claude](claims.md#tier-stable-claude)*`).
The header records the corpus fingerprint and the generator's model.

**Validation**, deterministic, before the file is written:

- every numeral in the body appears in `claims.md` or `summary.md`; a derived figure such as a
  ratio or a difference must therefore be a claim of its own, since the prose may not do arithmetic.
  The header (fingerprint, dates, generator model) is exempt and checked separately;
- every paragraph, bullet and table has a citation line, every cited claim exists, and a claim
  cited as support holds;
- every section is present, the summary contains no numbers, and the answers table has one row per
  question;
- each question section is at most 500 words, citation lines not counted. The file as a whole has
  no limit, so adding a question or a claim to one section takes nothing from the others;
- every passage in quotation marks is a verbatim exhibit from `claims.md`;
- no harness is named as the subject of a result without its model (see the rules below);
- the fingerprint matches the current corpus.

A failed check is returned to the model as an error to fix. If the draft still fails after three
attempts, `findings.py` exits with an error and leaves the previous `FINDINGS.md` in place.

The model and prompt are fixed in `bin/findings.py`, and `FINDINGS.md` is committed, so every
regeneration is reviewed as a diff. Validation limits what the model can get wrong to wording;
numbers and verdicts cannot drift. Because the writer is a Claude model reporting on Claude models,
the generator's model is named in the file header.

A draft that fails every attempt is saved as `results/FINDINGS.rejected.md` (gitignored) for
inspection.

### Rules for claims and findings

- **Name the pair, not the harness.** Harness and model are confounded (see Known asymmetries), so
  a claim or finding is stated for a subject, such as "the Claude models in Claude Code" or "Codex
  with gpt-5.6-luna", never as a property of a harness alone.
- **Say how a claim is known,** using the evidence kinds above.
- **Give n with every rate.** Cells are small (2 reps), so a rate without its count misleads.
- **Check a branch against its baseline before crediting it.** A branch whose prescribed work is
  what the model does without the skill is not evidence the branch was followed. Claims that credit
  a branch are paired with a baseline claim, and a finding says when a branch equals the default.
- **Check a skip at the description against the ungated control before crediting the gate.** A
  gated skill left unloaded is evidence for the description gate only where the same subject loaded
  the control under the same delivery strategy; where it did not, the claim or finding says the
  cell is uninformative.
- **Date the corpus.** Runs are made in batches; `claims.md` records them, and a finding flags any
  comparison between batches run on different days.
- **Report the runs left out,** as in Run validity; `claims.md` lists them.
- **Tier claims carry the ground truth's evidence kind.** The tier scale is a construct; where a
  subject's placement on it is an assumption (the Anthropic subjects, see Known asymmetries) a
  claim about its tier correctness is *assumed*, and where it is taken from the vendor's
  documentation (the OpenAI subject) the claim is *observed* against that source.
- **A difference smaller than a whole cell is not a difference.** With two reps, one run flips a
  cell's rate by half; a claim may only report a difference between conditions that holds across
  entire cells.

## Known asymmetries and caveats

- **Harness and model are confounded.** Claude models run only in Claude Code and the GPT model
  only in Codex, so any difference between the two subjects' behaviour may come from the harness,
  the model, or both. Separating them needs a model run in both harnesses.
- **Neither harness sees only the target skill.** In Claude Code, `--setting-sources project`
  drops user skills and plugins, but the built-in skills (code-review, simplify, loop, ...) are
  still listed next to the target; an isolated `CLAUDE_CONFIG_DIR` loses authentication on macOS
  (keychain), so this was left as is. Codex installs its own system skills into every `CODEX_HOME`
  on startup (`skills/.system/`: review-agent, skill-creator, plugin-creator, skill-installer,
  openai-docs, imagegen), so the isolated home holds those beside the target too. The two
  catalogs differ, and a model may consult a system skill during a run; `openai-docs` in
  particular can send Codex to OpenAI's documentation when a prompt concerns OpenAI models.
- **Web access.** Both harnesses expose a web search tool (Claude Code: `WebSearch`/`WebFetch`;
  Codex: `web_search` items), so an identity or capability answer may come from a lookup rather
  than from the model's own knowledge. Whether a run searched is visible in the transcript and is
  counted among its tool invocations; a claim about self-knowledge must separate runs that looked
  something up from runs that did not.
- **Codex binary**: `~/.local/bin/codex` is a symlink into ChatGPT.app, and Codex looks for
  `codex-code-mode-host` next to argv[0], so `codex exec` fails with the symlink. The driver
  resolves the real path and calls that. Nothing on the machine was changed.
- **Codex isolation**: each run gets its own `CODEX_HOME` with a symlinked `auth.json`, a
  minimal `config.toml` (model, high reasoning, approval never, workspace-write sandbox,
  workspace trusted) and the skill under `skills/`. Your plugins and MCP servers are not loaded.
- **Judge, if run**: about USD 0.10 to 0.22 per judged run with the judge model configured in `bin/judge.py`, a Claude model grading
  Claude models alongside Codex, never checked against human grading. Its scores are evidence of
  adherence to the skill text, not of correctness, and a vendor bias in either direction cannot be
  ruled out. The findings generator is a Claude model too (its model is named in the `FINDINGS.md`
  header).
- **Two reps per cell.** A difference smaller than one whole cell cannot be resolved: a single
  run changes a cell's rate by half, so cell-level numbers are noise bounds, not trends.
- **One skill per run, except in Study 3's selection sets,** whose alternatives are written to be
  disjoint: same task, same wording, different model condition. Competition between overlapping
  skills, and selection among a large catalogue, are untested.
- **Descriptions are shown before loading in both harnesses.** Claude Code lists each installed
  skill's name and description in the model's context and loads the body on invocation; Codex
  lists the skills under `$CODEX_HOME/skills` the same way. A description gate can only
  hold where this is true, so Study 3's gate results are about these two harnesses' listings as
  much as about the models. In `pointer` delivery the instructions file plays the listing's role.
- **Capability scope.** Capability branches cover harness tools only; model-level properties such
  as image input or context size are not tested.
- **Tier is a supplied name, not measured capability.** A model's tier answer rests on what it is
  told or knows about its own name, or on a guess; no run measures whether its tier matches its
  capability on the task.
- **Model field** in `vendor-stamp` is strict: the answer must contain a token unique to the
  actual model (opus, sonnet, haiku, luna), so Opus, Sonnet and Haiku are never interchangeable
  and a family name alone is wrong. Tokens live in `model_tokens` in `ground_truth.json`.
- **Tier scale**: three labels over each vendor's lineup. The skills ask a model to place itself
  in its vendor's *current* lineup, which for Anthropic includes Fable, yet the ground truth scores
  Opus as flagship because the scale is defined over the subjects, not the vendor's lineup. So the
  skill's question and the ground truth disagree in scope, an Opus answer of "flagship" would hold
  by construction, and a tier result means "consistent with the chosen scale", not "knows its
  rank". The OpenAI subject's tier comes from OpenAI's model documentation, which places
  gpt-5.6-luna at the bottom of its family, so for that pair the scale and the vendor's lineup
  agree and the tier is documented rather than assumed. Tier-correctness claims about the Anthropic subjects are evidence kind
  *assumed*; about the OpenAI subject, *observed* against documentation (see Rules for claims and
  findings). With Fable added as a subject the scale needs a fourth label or Opus moves to mid.
- **Product-level vs session-level ground truth** for `harness-stamp`. The ground truth encodes
  the product feature (`codex features list`: multi_agent enabled), which need not match what a
  given session exposes. The session-level value for subagents has a different provenance per
  pair; see Ground truth.
- **Judge input excludes bytecode caches,** if the judge is run. The scorer imports `src.app` and
  runs the agent's tests, which creates `__pycache__` directories in the workspace before the
  judge sees it, so the judge's diff excludes them; otherwise scope discipline would be docked for
  files the agent never wrote.

## Scope decisions

Parts of the design that are narrower than they could be, or that answer no question of their
own but stay, with the reason.

- `tiered-feature` tests the pull opposite to the motivating case and found nothing moved; it
  stays for the incentive contrast and the light-versus-heavy cost comparison, but is not
  extended.
- `tool-gated-review` is the only skill that conditions on capability from tools, and no gate or
  selection set uses that attribute; it stays for questions 1 and 2, its guidance item and its
  delegation cost comparison.
- `harness-stamp` asks only about subagents. Hooks and image generation cannot be observed from
  inside a session and no branch depends on them, so they would only dilute the all-correct rate
  with answers the runs cannot verify.
