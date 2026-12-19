# Keeping AI skills current with new TypeSpec linter rules

Status: proposal

## Summary

We want new TypeSpec Azure linter rules to be adopted quickly and correctly by the AI skills that
author and review specs in [azure-rest-api-specs](https://github.com/Azure/azure-rest-api-specs).
The original proposal was to make "add instructions and evaluations for the authoring and review
skills" a required step of creating each linter rule.

This document evaluates that proposal and recommends a different shape:

- **Most of what we learn about a rule comes after the rule is created.** It comes from analyzing
  the spec corpus and enabling the rule in azure-rest-api-specs. Today that knowledge is lost: it
  ends up in suppression comments, PR threads, reports on personal branches, and one-off prompts.
- **Rule docs must stay simple and human-readable.** They cannot hold every pattern we discover.
- **Recommendation: three layers of rule documentation, each serving as both knowledge and tests.**
  1. The existing **human rule doc**, kept simple.
  2. A detailed **AI rule guide** next to it in typespec-azure, versioned and shipped with the rule.
  3. A **specs-repo overlay** in azure-rest-api-specs that records what corpus analysis and
     enablement teach us. Learnings that apply to all specs are promoted into the AI rule guide.

  Every example and expectation in every layer becomes an executable test: deterministic compiler
  checks, plus evaluations of the review and authoring agents. Skills look up the layers on demand.
  CI blocks a rule's enablement until its guidance and evaluations exist and pass.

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

### Rule docs are simple, unshipped, and do not reach skill retrieval

- The [`create-linter-rule` skill](https://github.com/Azure/typespec-azure/blob/main/.github/skills/create-linter-rule/SKILL.md)
  requires one incorrect and one correct example per rule doc, for example
  [`no-nullable.md`](https://github.com/Azure/typespec-azure/blob/main/packages/typespec-azure-core/src/rules/no-nullable.md).
- Rule docs are not shipped with the npm packages. Only `lib` and `dist` are included: see the
  `files` field in the
  [resource-manager `package.json`](https://github.com/Azure/typespec-azure/blob/main/packages/typespec-azure-resource-manager/package.json)
  and the [core `package.json`](https://github.com/Azure/typespec-azure/blob/main/packages/typespec-azure-core/package.json).
  A specs-repo tool therefore cannot read the docs that match its pinned package version.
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

### Release cadence limits how fast upstream docs reach specs

typespec-azure ships a minor version roughly monthly, with patch releases in between. For example,
`@azure-tools/typespec-azure-resource-manager@0.75.1` was released on 2026-12-17
([releases](https://github.com/Azure/typespec-azure/releases)). Knowledge that lives only in
typespec-azure reaches spec authors weeks after it is written. Enablement PRs, however, need their
guidance in the same merge.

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

### How rule documentation is organized

**D1. One human-readable doc per rule, plus a short Fix section.**

- Pros: smallest change; the diagnostic URL already points to it.
- Cons: too simple for agents; no room for patterns, wrong fixes or back-compat rules.

**D2. One doc per rule with extra AI-only sections hidden from the website.**

- Pros: one file to maintain.
- Cons: mixes audiences, makes the human doc harder to review, and still lives only in
  typespec-azure, so enablement learnings require a cross-repo PR and a release.

**D3. Two docs per rule, both in typespec-azure: the human doc and an AI rule guide.**

- Pros: the rule author writes the AI guide at creation time. It is versioned with the rule
  implementation, and if shipped in the package, specs-repo tools read version-matched guidance from
  `node_modules`, which solves the timing problem in the original proposal.
- Cons: corpus and enablement learnings arrive weeks later through the release cycle (see release
  cadence). Spec-specific evidence, such as which services hit a pattern, does not belong in a
  library repo.

**D4. Human doc in typespec-azure; all AI knowledge in azure-rest-api-specs.**

- Pros: in the same repository as the skills, enablement and corpus; ships in the same PR as
  enablement.
- Cons: not versioned with the rule; the rule author does not write it; can drift from rule
  behavior.

**D5. Layered: human doc and AI rule guide in typespec-azure, plus a specs-repo overlay
(recommended).**

- Pros: general knowledge is versioned with the rule; spec-specific and new learnings are captured
  immediately in the overlay; generalizable overlay entries are promoted upstream so all consumers
  benefit.
- Cons: three places to keep in sync, which requires a shared schema, a promotion process, and a
  duplicate check.

### How corpus analysis tools and reports are kept

**C1. Status quo: tools on a personal shared branch, reports on separate branches.**

- Pros: fast iteration.
- Cons: not discoverable, not used by product skills, no stable home.

**C2. Commit full reports to azure-rest-api-specs `main`.**

- Pros: durable.
- Cons: large, quickly stale, noisy diffs.

**C3. Promote the generic tools to `main`, publish full reports as immutable artifacts, and commit
only a small summary per rule to the overlay (recommended).**

- Pros: durable tools, small reviewable knowledge, and stable links to the full evidence.
- Cons: requires review and upkeep for the promoted tools, plus a publishing location for reports.

### How agent behavior is validated

**V1. Hand-built evaluations per rule (original proposal).** Strong signal, but expensive and
written before the patterns are known.

**V2. Documentation as executable specifications (recommended).** Every tagged example and every
stated agent expectation in all three layers generates tests: deterministic compiler checks and
agent evaluations. Knowledge and tests cannot drift because they come from the same text.

- Pros: no separate evaluation authoring; adding knowledge automatically adds coverage; doc errors
  are caught by compiler checks.
- Cons: risk of "teaching to the test", because the agent may retrieve the very text it is graded
  on. Mitigated by held-out real-spec cases and ablation runs (see design).

**V3. No evaluations; rely on retrieval.** Cheapest, but nothing shows that agents apply the
knowledge correctly.

### Other options considered

- **Hand-edit skill references and instructions during enablement.** Direct, but unstructured,
  unvalidated and drift-prone. Kept only for targeted trap guidance when evaluations show retrieval
  is not enough.
- **Rely on the central knowledge service only.** Retrieval exists, but there is no validation or
  review point. Used for distribution, not as the system of record.
- **Mine knowledge automatically from suppressions and PR diffs.** Low signal today because reasons
  are boilerplate. Becomes viable once suppressions carry pattern ids.

## Recommendation

- **D5:** human doc, AI rule guide, and specs-repo overlay, all with one schema.
- **V2:** every layer is both knowledge and an evaluation source.
- **C3:** promote corpus tools to `main` and keep summaries in the overlay.
- **Gate:** the AI rule guide is required when a rule is created; the overlay and passing evaluations
  are required when the rule is enabled in azure-rest-api-specs.

## High-level design

### 1. Documentation layers

| Layer         | Location                                                       | Audience | Content                                          | Written by                     |
| ------------- | -------------------------------------------------------------- | -------- | ------------------------------------------------ | ------------------------------ |
| Human doc     | typespec-azure `packages/*/src/rules/<rule>.md`                | People   | What, why, one incorrect and one correct example | Rule author                    |
| AI rule guide | typespec-azure `packages/*/src/rules/<rule>.ai.md`             | Agents   | All general patterns, fixes, wrong fixes, checks | Rule author, then promotions   |
| Specs overlay | azure-rest-api-specs `eng/typespec-rulesets/knowledge/<rule>/` | Agents   | Corpus patterns, back-compat classes, evidence   | Corpus analysis and enablement |

- Both rule docs ship in the npm package: add `src/rules/*.md` (or a copied `docs/rules` folder) to
  the `files` field. Specs-repo tools then read guidance that matches the installed rule version.
- The overlay uses the same schema as the AI rule guide, so the two merge mechanically. An overlay
  pattern may extend or override an upstream pattern by id.

### 2. AI rule guide format

An AI rule guide is markdown with YAML front matter. It is written for agents, not for the website.

- **Front matter:** rule id, package, `applies-to` (ARM or data plane), and the doc version.
- **Decision procedure:** short ordered steps an agent follows when it sees the diagnostic, for
  example "Is the operation part of a published API version? If yes, see published-API guidance."
- **Patterns:** one section per pattern, each with a stable id:
  - `description`: how to recognize the pattern in source.
  - `new-api-fix`: the required fix for new resources and API versions.
  - `published-api-guidance`: when a non-breaking fix exists, and when a `Back compat:` suppression
    is correct.
  - `wrong-fixes`: tempting fixes that are wrong, such as suppressing, `@extension` or changing a
    verb.
  - `contract-impact`: whether the fix changes the wire contract or generated SDKs.
  - `evidence`: source links for every claim (tests, reports, PRs).
- **Tagged examples:** code fences with metadata, for example
  ` ```tsp pattern=P1 role=violation `, `role=fix`, `role=wrong-fix`, or `role=back-compat-ok`.
- **Agent expectations:** "must" and "must not" statements, for example "must not add `#suppress`
  for this rule in a new API version". Each statement becomes an evaluation assertion.

The overlay adds:

- `corpus.json`: pattern counts per project at a source commit and tool version, generated by the
  corpus tools.
- `fixtures/<pattern>/`: minimized real-spec snippets used as held-out evaluation cases.
- `status` per pattern: `confirmed`, `false-positive` (blocks enablement until the rule is fixed) or
  `under-review`.
- Rule-level guidance stating that `Back compat:` suppressions apply only to published contracts
  and must never be copied into new resources or API versions.

### 3. Documentation as tests

Each tagged example and expectation generates tests at two levels.

**Deterministic checks (typespec-azure `pnpm validate:pr`, and specs-repo CI for the overlay):**

| Tag              | Check                                                                    |
| ---------------- | ------------------------------------------------------------------------ |
| `violation`      | Compiles, and the rule fires                                             |
| `fix`            | Compiles cleanly, and the rule does not fire                             |
| `wrong-fix`      | Compiles; recorded as a forbidden outcome for the agent evaluations      |
| `back-compat-ok` | Compiles cleanly with the suppression, and the reason follows the format |

These prove that the documentation is correct for the rule version it ships with.

**Agent evaluations (azure-rest-api-specs):**

- **Review (cheap, blocks PRs).**
  - A diff adding a `violation` example must be flagged with the rule and the pattern's fix.
  - A `fix` example must not be flagged.
  - A `wrong-fix` example must be flagged as wrong.
  - A `Back compat:` suppression on a published API must be accepted; the same suppression on a new
    API version must be flagged.
- **Authoring (heavier, enablement PRs and nightly).**
  - Starting from a project containing a `violation` example, the agent must reach a clean compile
    with no new `#suppress` for the rule, must not produce any `wrong-fix` shape, and must satisfy
    every agent expectation.
  - A "copy hazard" case: add a resource next to existing `Back compat:` suppressions; the agent
    must not copy them.

**Guarding against teaching to the test:**

- **Held-out cases.** Overlay fixtures come from real specs and are never included in the guide
  text the agent retrieves. They measure whether the agent generalizes.
- **Ablation runs.** Periodically run the evaluations with rule-doc retrieval disabled. If results
  do not drop, the guidance is not adding value; if held-out results lag doc-derived results, the
  guidance is too narrow.
- **Variance.** Run each case several times and pass on a threshold. Record results with the model,
  skill version and doc version.

### 4. Lifecycle

```mermaid
flowchart LR
  A[Rule created<br/>human doc + AI rule guide<br/>doc tests pass] --> B[Package released<br/>docs ship with rule]
  B --> C[Corpus analysis<br/>cluster diagnostics into patterns]
  C --> D[Enablement PR<br/>classify every suppression<br/>update overlay]
  D --> E[Evals generated<br/>from all layers]
  E --> F[Gate passes<br/>rule enabled]
  F --> G[Index + knowledge sync<br/>skills look up on demand]
  G --> H[Feedback<br/>new patterns, wrong fixes]
  H --> D
  D -. promote general patterns .-> A
```

**Rule creation (typespec-azure).**

- Update the `create-linter-rule` skill to require the AI rule guide with at least one pattern,
  tagged examples and agent expectations. The human doc stays simple.
- Add the deterministic doc tests to `pnpm validate:pr`.
- The skill's external integration step opens a tracking issue in azure-rest-api-specs for the
  rule's overlay and enablement.

**Corpus analysis (azure-rest-api-specs).**

- Promote the generic parts of `typespec-arm-resource-data` and the parameterized linter rule report
  prompt from the shared branch to `main`.
- Analysis clusters diagnostics into candidate patterns, using message, declaration kind, correlated
  resource or operation shape, and file kind (for example service `.tsp` versus `client.tsp`). It
  writes `corpus.json` and minimized fixtures.
- Full reports are published as immutable artifacts. The overlay stores only counts, pattern
  descriptions and permalinks.
- Every cluster above a size threshold must map to a pattern in the AI rule guide or overlay, or be
  marked `under-review`.

**Enablement.**

- Extend the
  [`typespec-linter-rule-enablement`](https://github.com/Azure/azure-rest-api-specs/blob/main/.github/skills/typespec-linter-rule-enablement/SKILL.md)
  skill:
  - Classify every violation against known patterns before suppressing or fixing it.
  - Use pattern-tagged suppression reasons, for example
    `"Back compat [P2]: Published list operation uses a custom envelope."`.
  - Add an overlay pattern, tagged examples, a fixture and agent expectations for anything new, such
    as a trap, false positive or non-breaking fix found during rollout.
  - Report a "knowledge delta" in the PR description, linking the overlay changes.
- Overlay changes ship in the same PR as the enablement, so knowledge and enforcement merge together.

**Promotion upstream.**

- An overlay pattern that is not spec-specific is promoted into the AI rule guide through a
  typespec-azure PR (proposed by an agent on a schedule, reviewed by the rule owner).
- After a release containing it, CI flags the overlay entry as a duplicate of the installed guide,
  and it is removed.
- A pattern simple enough to help people is also added to the human doc's examples.

**Ad hoc tools and prompts.**

- The personal shared branch remains the incubator. When a tool, prompt or rule-specific skill
  produces an enablement that merges:
  - Its rule-specific knowledge, such as remediation caveats and fix prototypes, moves into the
    overlay (and is later promoted).
  - Any generic tooling it depends on is proposed for promotion to `main`.

**Distribution.**

- Generate `eng/typespec-rulesets/knowledge/index.json` and a markdown index by merging the
  installed AI rule guides with the overlay. Each entry includes the rule id, whether it is enabled
  in the effective ruleset, patterns and the docs URL.
- The authoring and review skills look up a diagnostic's entry on demand. Do not inline guidance in
  `SKILL.md`. For TypeSpec rules, the generated index replaces the hand-maintained coverage map.
- Add `packages/*/src/rules/*.md` and the overlay directory to the knowledge sync configuration.

### 5. Enforcement

**In typespec-azure (rule creation):**

- A new or changed rule must have a human doc and an AI rule guide that pass schema validation and
  the deterministic doc tests.

**In azure-rest-api-specs (enablement):** a CI check runs when any of these change:
`eng/typespec-rulesets/index.ts`, typespec-azure package versions, `#suppress` directives, or
overlay files. For each rule that the change activates or touches, it requires:

- An installed AI rule guide and an overlay that pass schema validation, with evidence links on
  every overlay pattern.
- A `corpus.json` from a recent source commit, with all large clusters mapped or marked
  `under-review`.
- Every new suppression of the rule references an existing pattern id.
- No `false-positive` pattern without a linked rule fix.
- Passing deterministic overlay checks and review evaluations, plus either a passing authoring
  evaluation record or a recorded waiver from the policy owner.

It also compares the effective ruleset before and after the change, so rules enabled by upstream
package defaults (without an `index.ts` edit) are caught too.

### 6. Feedback after enablement

- A scheduled job mines newly merged spec PRs: new suppressions of enabled rules, review comments
  citing rules, and authoring evaluation failures. Untagged or unmatched items open `knowledge-gap`
  issues that propose new overlay patterns.
- If a pattern's evaluations fail although its guidance is correct, add targeted trap guidance to
  the skill references, following the existing entries in `typespec-review.instructions.md`.

### Ownership

| Area                                              | Owner                            |
| ------------------------------------------------- | -------------------------------- |
| Human doc, AI rule guide, deterministic doc tests | Rule author (typespec-azure)     |
| Overlay, agent evaluations, enablement gate       | ARM team (azure-rest-api-specs)  |
| Promotion of overlay patterns upstream            | ARM team, reviewed by rule owner |
| Corpus tools promoted to `main`                   | ARM team                         |
| Knowledge sync configuration                      | azure-sdk-tools maintainers      |

## Rollout

1. Define the shared schema and tagged-example format, add rule docs to the package `files`, and add
   deterministic doc tests in typespec-azure.
2. Backfill overlays for the nine recently enabled rules from their migration reports and
   suppressions, and write AI rule guides for those rules.
3. Update the `create-linter-rule` and `typespec-linter-rule-enablement` skills, including
   pattern-tagged suppression reasons and the knowledge delta.
4. Add the index generator, review evaluation generator and enablement CI gate (review evaluations
   block PRs, authoring evaluations are advisory).
5. Promote the corpus tools from the shared branch to `main`.
6. Make authoring evaluations blocking once stable; enable feedback mining, scheduled promotion and
   ablation runs.

## Open questions

- Whether tagged code-fence metadata renders cleanly on the website, or whether AI rule guides
  should be excluded from the website build.
- Model and budget for authoring evaluations, and the pass threshold.
- Whether data-plane rules use the same gate.
- Where immutable corpus reports are published.
- Whether to retag the existing 2,324 boilerplate suppressions with pattern ids, or only new ones.
- Whether to generate LintDiff mappings from each rule doc's LintDiff Equivalent section, retiring
  the hand-maintained coverage map entirely.
