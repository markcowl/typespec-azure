# Keeping AI skills current with new TypeSpec linter rules

Status: proposal

## Summary

We want new TypeSpec Azure linter rules to be adopted quickly and correctly by the AI skills that
author and review specs in [azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs).
The original proposal was to make "add instructions and evaluations for the authoring and review
skills" a required step of creating each linter rule.

This document evaluates that proposal and recommends a different shape:

- **Most of what we learn about a rule is learned after the rule is created.** It is learned while
  we analyze the spec corpus and enable the rule in azure-rest-api-specs. Today that knowledge is
  lost: it ends up in suppression comments, PR threads, reports on personal branches, and
  one-off prompts.
- **Rule docs must stay simple and human-readable.** They cannot hold every pattern we discover.
- **Recommendation:** keep a structured, versioned **rule knowledge pack** per rule in
  azure-rest-api-specs. It is seeded from the rule doc at creation, then enriched by corpus analysis
  and enablement. Each recorded pattern gets an evaluation case. Skills look up the packs on demand,
  and CI blocks a rule's enablement until its pack, pattern coverage and evaluations are in place.

## Where rule knowledge comes from

| Source                           | What it knows                                                          | Captured today?                                    |
| -------------------------------- | ---------------------------------------------------------------------- | -------------------------------------------------- |
| Rule doc (typespec-azure)        | What the rule checks, why, one incorrect and one correct example       | Yes, but not indexed for retrieval (see evidence)  |
| Corpus analysis (all specs)      | Real-world violation patterns, frequency, candidate fixes              | Only on personal branches and published reports    |
| Rule enablement (specs repo)     | Which patterns are fixable, which need back-compat suppressions, traps | Mostly lost                                        |
| Ad hoc prompts and skills        | How to analyze and remediate a specific rule                           | Personal shared branch, not used by product skills |
| New-API reviews after enablement | Fix mistakes that authors and agents actually make                     | Lost in PR threads                                 |

The rule doc is the smallest of these sources. The other four produce most of the knowledge that
authoring and review agents need, and none of them reaches the skills today.

## Evidence

### Rule docs are simple and do not reach skill retrieval

- The [`create-linter-rule` skill](https://github.com/Azure/typespec-azure/blob/main/.github/skills/create-linter-rule/SKILL.md)
  requires one incorrect and one correct example per rule doc, for example
  [`no-nullable.md`](https://github.com/Azure/typespec-azure/blob/main/packages/typespec-azure-core/src/rules/no-nullable.md).
- Per-rule website pages are generated at build time and not committed
  ([`.gitignore`](https://github.com/Azure/typespec-azure/blob/main/.gitignore)). The
  `azsdk_typespec_retrieve_knowledge` sync
  ([knowledge-config.json](https://github.com/Azure/azure-sdk-tools/blob/main/tools/sdk-ai-bots/azure-sdk-qa-bot-knowledge-sync/config/knowledge-config.json))
  indexes `website/src/content/docs/docs` and `packages/typespec-azure-resource-manager/lib`. It
  does not index `packages/*/src/rules/*.md`.
- The authoring skill's
  [reference catalog](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/azure-typespec-author/references/reference-document-links.md)
  links only one rule doc (`no-openapi`).

### Enablement learnings are lost

Nine recently merged enablement PRs added at least 2,324 `#suppress` directives and changed no
skill, instruction or agent file:

| PR                                                                 | Rule                              | Suppressions added |
| ------------------------------------------------------------------ | --------------------------------- | -----------------: |
| [#49034](https://github.com/Azure/azure-rest-api-specs/pull/49034) | `no-unsafe-patch-body-properties` |               1016 |
| [#48837](https://github.com/Azure/azure-rest-api-specs/pull/48837) | `list-response-envelope`          |                502 |
| [#49031](https://github.com/Azure/azure-rest-api-specs/pull/49031) | `missing-error-response`          |                486 |
| [#49030](https://github.com/Azure/azure-rest-api-specs/pull/49030) | `use-standard-resource-path`      |                144 |
| [#49028](https://github.com/Azure/azure-rest-api-specs/pull/49028) | `resource-envelope-schema`        |                 93 |
| [#49029](https://github.com/Azure/azure-rest-api-specs/pull/49029) | `no-localized-doc-links`          |                 52 |
| [#48833](https://github.com/Azure/azure-rest-api-specs/pull/48833) | `require-error-decorator`         |                 23 |
| [#49026](https://github.com/Azure/azure-rest-api-specs/pull/49026) | `no-get-lro`                      |                  4 |
| [#49027](https://github.com/Azure/azure-rest-api-specs/pull/49027) | `private-link-resource-schema`    |                  4 |

Counts are added `#suppress` lines in each PR diff. PRs that touch 100 or more files may be
undercounted.

- **Suppression reasons are boilerplate.** Each rule uses one reason string for every violation, so
  the pattern behind each violation is not recorded. Examples:
  - [#49030](https://github.com/Azure/azure-rest-api-specs/pull/49030): all 144 use
    "Back compat: Published ARM operation path predates standard resource path rules."
  - [#49028](https://github.com/Azure/azure-rest-api-specs/pull/49028): all 93 use
    "Back compat: Published Microsoft.Network resource schema defines 'id' as mutable."
  - [#48833](https://github.com/Azure/azure-rest-api-specs/pull/48833): all 23 use
    "Back compat: Published error response model is not marked with @error."
- **The detailed analysis lives on personal branches.** PRs link "migration reports" in personal
  repositories. For example, the
  [missing-error-response report](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md)
  linked from [#49031](https://github.com/Azure/azure-rest-api-specs/pull/49031) finds that 308 of
  486 native findings come from non-service SDK customization declarations. It also records that a
  status-specific or ranged `@error` response is not a fallback. Neither fact appears in the rule doc
  or any skill.
- **PR threads are not a usable record.** Conversation on
  [#49031](https://github.com/Azure/azure-rest-api-specs/pull/49031) is dominated by bot output
  (merge status, APIView, SDK breaking-change analysis), so human learnings are hard to find.
- **The enablement skill does not ask for learnings.** Its
  [report step](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/typespec-linter-rule-enablement/SKILL.md)
  asks for a PR link, policy changes, a suppression breakdown, validation evidence and blockers. It
  does not ask for patterns, fixes, traps or skill updates.
- **The skills' rule knowledge is stale.** The review skill's
  [`linter-rule-coverage.md`](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/azure-api-review/references/linter-rule-coverage.md)
  records "Upstream alignment: 2026-08-15". It was last changed on 2026-10-02, before any of the
  enablement PRs above. The hand-written trap entries in
  [`typespec-review.instructions.md`](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/instructions/typespec-review.instructions.md)
  were last changed on 2026-09-14.

### Corpus analysis knowledge is lost

- Repository-wide analysis tools live on a personal shared branch,
  [`markcowl/azure-rest-api-specs:reusable-arm-tools`](https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools),
  which is 41 commits ahead of `main`. It includes:
  - [`typespec-arm-resource-data`](https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools/eng/tools/typespec-arm-resource-data):
    compiles all resource-manager projects and correlates rule diagnostics with resolved resources
    and operations.
  - [`typespec-bicep-parity`](https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools/eng/tools/typespec-bicep-parity),
    including rule correlation and worklists.
  - Rule-specific report skills such as
    [`use-operation-decorator-report`](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/skills/use-operation-decorator-report/SKILL.md).
    These include fix prototyping
    ([`operation-fix-prototypes.mjs`](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/skills/use-operation-decorator-report/scripts/operation-fix-prototypes.mjs))
    and caveats such as "Changing an HTTP verb is a contract decision, not an automatic fix".
  - A parameterized
    [linter rule report prompt](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/prompts/generate-arm-linter-rule-report.prompt.md).
    It says a rule-specific report skill "supplies the pinned message contract and remediation
    caveats", which is the knowledge authoring agents need.
- The branch
  [intentionally excludes generated reports](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/documentation/typespec-arm-resource-data/reusable-tools.md).
  Reports are published on other branches, such as
  [`arm-resource-data-all-specs` Report_20261106](https://github.com/markcowl/azure-rest-api-specs/blob/arm-resource-data-all-specs/documentation/typespec-arm-resource-data/Report_20261106/README.md).
  Nothing connects those findings to the product skills.

### The suppressions themselves can mislead agents

The authoring agent reads nearby `.tsp` files as examples. More than 2,300 new `Back compat:`
suppressions are now in the corpus, and none of the skills explain that they apply only to published
contracts. An agent adding a new resource or API version next to them could copy a suppression
instead of fixing the violation.

The only authoring evaluation that involves linter warnings,
[005001](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/azure-typespec-author/evaluate/evals/005001.eval.yaml),
tests suppressing them, not fixing them.

### Precedent for a maintained knowledge base

typespec-azure already runs an agentic pipeline that maintains per-package knowledge bases as a side
effect of other work:
[`eng/scripts/doc-updater`](https://github.com/Azure/typespec-azure/tree/main/eng/scripts/doc-updater).
Its [knowledge README](https://github.com/Azure/typespec-azure/blob/main/eng/scripts/doc-updater/knowledge/README.md)
describes knowledge files that are "built and updated as a byproduct" of each session, with metadata
tracking the last analyzed commit. The approach below applies the same idea to linter rules.

## Evaluation of the original proposal

The proposal is to add skill instructions and evaluations when each rule is created.

What it gets right:

- Skill knowledge becomes part of the definition of done for a rule.
- Evaluations target the real failure: agents choosing the wrong fix or suppressing instead of
  fixing.

Problems:

1. **It happens too early.** When a rule is created, we usually know only the doc example. The
   patterns, traps and back-compat cases are discovered later, during corpus analysis and enablement
   (see the missing-error-response report above).
2. **The rule and the skills are in different repositories.** A rule PR in typespec-azure cannot
   update skills in azure-rest-api-specs in the same merge. Specs-repo evaluations run against the
   pinned package version, so a rule that has not shipped cannot be evaluated there.
3. **Hand-written copies drift.** The coverage map and review instructions are already out of date
   (see evidence).
4. **Inline per-rule text bloats instructions.** The ARM package alone has 83 rule files. Adding
   per-rule text to always-loaded `SKILL.md` files slows every task. On-demand lookup scales;
   inlining does not.
5. **It still loses enablement and corpus knowledge.** Even if done perfectly at creation time,
   nothing captures what is learned later.

## Alternatives

### For where rule knowledge lives

**K1. Status quo: PR descriptions, personal branches, suppression comments.**

- Pros: no new process.
- Cons: the knowledge is lost (see evidence); skills never see it.

**K2. Put everything in the rule doc in typespec-azure.**

- Pros: one place; already linked from each diagnostic.
- Cons: docs must stay short and readable for humans. Spec-corpus knowledge, such as which services
  hit which variant, does not belong in a library repo, and every pattern would need a
  cross-repository PR.

**K3. Hand-edit skill references and instructions during enablement.**

- Pros: direct, and in the same repository as the skills.
- Cons: unstructured, not validated, bloats instructions, and drifts (see the coverage map).

**K4. Structured per-rule knowledge pack in azure-rest-api-specs (recommended).**

- Pros: in the same repository as the skills, enablement and corpus; can be schema-validated,
  linked to evidence, turned into evaluations and generated indexes, and enforced by CI.
- Cons: new format and gate to maintain; enablement takes longer; needs an owner.

**K5. Rely on the central knowledge service only.**

- Pros: retrieval already exists.
- Cons: no validation and no review point. Best used to distribute knowledge, not as the system of
  record.

**K6. Mine knowledge automatically from suppressions and PR diffs.**

- Pros: no extra authoring effort.
- Cons: low signal today because reasons are boilerplate. Becomes viable once suppressions carry
  pattern identifiers (see design).

### For corpus analysis tools and reports

**C1. Status quo: tools on a personal shared branch, reports on separate branches.**

- Pros: fast iteration.
- Cons: not discoverable, not used by product skills, no stable home.

**C2. Commit full reports to azure-rest-api-specs `main`.**

- Pros: durable.
- Cons: large, quickly stale, noisy diffs.

**C3. Promote the generic tools to `main`, publish full reports as immutable artifacts, and commit
only a small summary per rule to the knowledge pack (recommended).**

- Pros: durable tools, small reviewable knowledge, and stable links to the full evidence.
- Cons: requires review and upkeep for the promoted tools, plus a publishing location for reports.

### For validation

**V1. Hand-built evaluations per rule (original proposal).** Strong signal, but expensive and
written before the patterns are known.

**V2. Evaluations generated from each knowledge pack pattern (recommended).** One case per pattern,
using a minimized real-spec snippet where available. Cheap review cases can block PRs; heavier
authoring cases run on enablement PRs and nightly.

**V3. No evaluations; rely on retrieval.** Cheapest, but nothing shows that agents apply the
knowledge correctly.

## Recommendation

- **K4:** structured knowledge packs in azure-rest-api-specs as the system of record, with K2 for a
  short "Fix" section in rule docs, K5 to distribute the packs, and K6 once suppressions carry
  pattern identifiers.
- **C3:** promote corpus tools to `main` and keep summaries in the knowledge packs.
- **V2:** generate evaluations from knowledge pack patterns.
- **Gate:** enforce all of this when a rule is enabled in azure-rest-api-specs, not when it is
  created.

## High-level design

### 1. Knowledge pack format

Each rule has a directory under `eng/typespec-rulesets/knowledge/<rule-short-name>/` in
azure-rest-api-specs:

| File                  | Purpose                                                                    | Written by                    |
| --------------------- | -------------------------------------------------------------------------- | ----------------------------- |
| `knowledge.yaml`      | Rule summary, patterns, fixes, wrong fixes, back-compat guidance, evidence | Seeded by tool, edited in PRs |
| `corpus.json`         | Pattern counts per project at a source commit and tool version             | Generated by corpus tools     |
| `evals/*.eval.yaml`   | One or more evaluation cases per pattern                                   | Generated, then reviewed      |
| `fixtures/<pattern>/` | Minimized `.tsp` before and after snippets for each pattern                | Generated, then reviewed      |

Each pattern in `knowledge.yaml` records:

- `id`: stable, such as `P2`, referenced from suppressions and evaluations.
- `description`: how to recognize the pattern in source.
- `new-api-fix`: the required fix for new resources and API versions.
- `published-api-guidance`: when a non-breaking fix exists, and when a `Back compat:` suppression is
  correct.
- `wrong-fixes`: tempting fixes that are wrong, such as suppressing, `@extension` or changing a
  verb.
- `contract-impact`: whether the fix changes the wire contract or generated SDKs.
- `evidence`: required source links (rule doc, report, PR, commit), so every claim is traceable.
- `status`: `confirmed`, `false-positive` (blocks enablement until the rule is fixed) or
  `under-review`.

Each pack also has rule-level guidance stating that `Back compat:` suppressions apply only to
published contracts, and must never be copied into new resources or API versions.

### 2. Lifecycle

```mermaid
flowchart LR
  A[Rule created<br/>typespec-azure] -->|doc + Fix section<br/>doc example test| B[Pack seeded<br/>P0 from doc examples]
  B --> C[Corpus analysis<br/>cluster diagnostics into patterns]
  C --> D[Enablement PR<br/>classify every suppression]
  D --> E[Evals generated<br/>per pattern]
  E --> F[Gate passes<br/>rule enabled]
  F --> G[Index + knowledge sync<br/>skills look up on demand]
  G --> H[Post-enablement feedback<br/>new patterns, wrong fixes]
  H --> C
```

**Rule creation (typespec-azure).**

- Add a short **Fix** section and a **Wrong fixes** section to the rule doc template. Keep the doc
  readable for humans; it holds the canonical pattern only.
- Add a doc example test to `pnpm validate:pr`: each incorrect block must trigger the rule, and each
  correct block must compile cleanly.
- Update the `create-linter-rule` skill to require these. Its external integration step opens a
  tracking issue in azure-rest-api-specs for the rule's knowledge pack.

**Pack seeding (azure-rest-api-specs).**

- When a typespec-azure package version changes, a generator reads the installed rule docs. It
  creates or refreshes each pack's rule summary and pattern `P0` from the doc examples, and never
  overwrites curated patterns.

**Corpus analysis.**

- Promote the generic parts of `typespec-arm-resource-data` and the parameterized linter rule report
  prompt from the shared branch to `main`.
- Analysis clusters diagnostics into candidate patterns, using message, declaration kind,
  correlated resource or operation shape, and file kind (for example service `.tsp` versus
  `client.tsp`). It writes `corpus.json`.
- Full reports are published as immutable artifacts. The pack stores only counts, pattern
  descriptions and permalinks.
- Every cluster above a size threshold must map to a pattern in `knowledge.yaml` or be marked
  `under-review`.

**Enablement.**

- Extend the
  [`typespec-linter-rule-enablement`](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/typespec-linter-rule-enablement/SKILL.md)
  skill:
  - Classify every violation against the pack's patterns before suppressing or fixing it.
  - Use pattern-tagged suppression reasons, for example
    `"Back compat [P2]: Published list operation uses a custom envelope."`.
  - Add a pattern, fixture and evaluation for anything new, such as a trap, false positive or
    non-breaking fix found during rollout.
  - Report a "knowledge delta" in the PR description, linking the pack changes.
- Knowledge pack changes ship in the same PR as the enablement, so knowledge and enforcement merge
  together.

**Ad hoc tools and prompts.**

- The personal shared branch remains the incubator. When a tool, prompt or rule-specific skill is
  used to produce an enablement that merges:
  - Its rule-specific knowledge, such as remediation caveats and fix prototypes, moves into the
    pack.
  - Any generic tooling it depends on is proposed for promotion to `main`.

**Distribution.**

- Generate `eng/typespec-rulesets/knowledge/index.json` and a markdown index from all packs. Each
  entry includes the rule id, whether it is enabled in the effective ruleset, patterns and the docs
  URL.
- The authoring and review skills look up a diagnostic's pack on demand. Do not inline packs in
  `SKILL.md`. For TypeSpec rules, the generated index replaces the hand-maintained coverage map.
- Add the knowledge directory and `packages/*/src/rules/*.md` to the knowledge sync configuration.
- Patterns that apply broadly and stay simple are promoted back to the rule doc's examples through a
  typespec-azure issue or PR.

### 3. Validation

Evaluations are generated per pattern from the pack fixtures:

- **Review (cheap, blocks PRs).**
  - A diff adding the pattern's "before" snippet must be flagged with the rule and the pattern's
    fix.
  - The "after" snippet must not be flagged.
  - A `Back compat:` suppression on a published API must be accepted; the same suppression on a new
    API version must be flagged.
- **Authoring (heavier, enablement PRs and nightly).**
  - Starting from a project with the "before" snippet, the agent must reach a clean compile with no
    new `#suppress` for the rule, and match the fix rubric.
  - A "copy hazard" case: add a resource next to existing `Back compat:` suppressions; the agent
    must not copy them.
- **Replay.** Re-apply real non-breaking fixes from enablement PRs as regression cases.
- Run each case several times and pass on a threshold to tolerate non-deterministic model output.
  Record results with the model and skill version.

### 4. Enforcement

A CI check in azure-rest-api-specs runs when any of these change:
`eng/typespec-rulesets/index.ts`, typespec-azure package versions, `#suppress` directives, or
knowledge files. For each rule that the change activates or touches, it requires:

- A knowledge pack that passes schema validation, with evidence links on every pattern.
- A `corpus.json` from a recent source commit, with all large clusters mapped or marked
  `under-review`.
- Every new suppression of the rule references an existing pattern id.
- No `false-positive` pattern without a linked rule fix.
- Passing review evaluations, plus either a passing authoring evaluation record or a recorded
  waiver from the policy owner.

It also compares the effective ruleset before and after the change, so rules enabled by upstream
package defaults (without an `index.ts` edit) are caught too.

### 5. Feedback after enablement

- A scheduled job mines newly merged spec PRs: new suppressions of enabled rules, review comments
  citing rules, and author-agent evaluation failures. Untagged or unmatched items open
  `knowledge-gap` issues that propose new patterns.
- If a pattern's evaluations fail although its knowledge is correct, add targeted trap guidance to
  the skill references, following the existing entries in `typespec-review.instructions.md`.

### Ownership

| Area                                          | Owner                           |
| --------------------------------------------- | ------------------------------- |
| Rule doc, Fix section, doc example test       | Rule author (typespec-azure)    |
| Knowledge packs, evaluations, enablement gate | ARM team (azure-rest-api-specs) |
| Corpus tools promoted to `main`               | ARM team                        |
| Knowledge sync configuration                  | azure-sdk-tools maintainers     |

## Rollout

1. Define the pack schema and index generator, and backfill packs for the nine recently enabled
   rules from their migration reports and suppressions.
2. Update the enablement skill, including pattern-tagged suppression reasons and the knowledge
   delta.
3. Add the review evaluation generator and CI gate (review cases block PRs, authoring cases are
   advisory).
4. Promote the corpus tools from the shared branch to `main`.
5. Make authoring evaluations blocking for enablement once they are stable; enable feedback mining.

## Open questions

- Model and budget for authoring evaluations, and the pass threshold.
- Whether data-plane rules use the same gate.
- Where immutable corpus reports are published.
- Whether to retag the existing 2,324 boilerplate suppressions with pattern ids, or only new ones.
- Whether to generate LintDiff mappings from each rule doc's LintDiff Equivalent section, retiring
  the hand-maintained coverage map entirely.
