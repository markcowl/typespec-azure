# Keeping AI authoring and review agents current with TypeSpec linter rules

Status: proposal (revision 3)

Evidence is pinned to [Azure/azure-rest-api-specs@`699b1ce`](https://github.com/Azure/azure-rest-api-specs/tree/699b1cecd72ba8c3fb61586603b1225b0abfcb20) and [Azure/typespec-azure@`b226c2e`](https://github.com/Azure/typespec-azure/tree/b226c2e682e94aff877628c2ac99251c9aa8a5c0), both taken on 2026-12-28. Corpus counts cover the 5,429 `.tsp` files under `specification/` at that specs commit, using the method in [section 2.4](#24-baselines).

## Summary

The original proposal was: when a linter rule is created, add instructions and evaluations to the TypeSpec authoring skill and the ARM review skill so that agents can tell users how to fix violations. The goal is right, but it would not work as proposed, for two reasons:

- Most of what agents need to know about a rule is learned after the rule is created.
- Instructions in a skill do not reach the agents at the moment a rule matters.

Key findings:

- **The agents in scope have no knowledge of the new rules.** azure-rest-api-specs adds 28 rules to the upstream `resource-manager` ruleset. None of the 28 appears anywhere in the authoring skill, the review skill, the ARM reviewer and critic agents, the TypeSpec instruction files, or their evaluations.
- **Most rule knowledge comes from corpus analysis and enablement.** [Appendix A](#appendix-a-knowledge-lost-from-the-nine-december-enablements) lists 24 cited facts from the nine rules enabled in December. None of them reached an agent; only 3 are fully stated in the rule docs.
- **The review agents cannot query the central knowledge service.** The ARM reviewer and critic have no Azure SDK MCP tools. They read instruction files from their local checkout, and other references only when a loaded file points to them. So knowledge must be committed in azure-rest-api-specs, with a pointer from a file these agents already load.
- **No workflow in the repository runs these agents' evaluations, and each case runs once.** Nothing today can show that an agent applies knowledge rather than repeating it.

Recommendation:

1. **Keep the rule's knowledge in three documents per rule, each with its own owner, contents and lifetime** ([section 6.1](#61-the-documents)):
   - **Human rule doc** (typespec-azure, unchanged).
   - **Agent guide** (typespec-azure, written with the rule): library-wide patterns, fixes, wrong fixes, and expectations of agents.
   - **Spec playbook** (azure-rest-api-specs, written during corpus analysis and enablement): this repository's policy, patterns observed in the specs with counts, known false positives, real-spec test fixtures, and evidence. This is what the previous draft called the "overlay".
2. **Generate one rule card per enabled rule** in azure-rest-api-specs from the guide and the playbook. The card is the only file agents read. Named edits to the authoring skill, the reviewer agent, the critic and the TypeSpec review instructions make agents load the right card when a rule matters ([section 6.3](#63-how-each-agent-loads-the-card)).
3. **Turn every pattern into tests** ([section 6.4](#64-evaluation-proving-agents-apply-the-knowledge)):
   - Each tagged example compiles in a deterministic check.
   - Each expectation is graded in authoring and reviewer evaluations.
   - Evaluations run repeatedly, in three variants (no card, guide only, full card) with everything else held constant, and include held-out cases taken from real specs.
4. **Enforce at three points** ([section 6.6](#66-enforcement)):
   - at rule creation in typespec-azure;
   - at enablement in azure-rest-api-specs;
   - on every spec PR, by extending the existing `TypeSpec Suppressions` check. It gains structured, pattern-tagged suppression reasons, which go from guided to warned to required ([section 6.7](#67-structured-suppression-reasons)), and reporting of suppressions that a new API version inherits.
5. **Track metrics against measured baselines** for spec correctness, knowledge coverage, agent effectiveness and agent efficiency ([section 7](#7-metrics)).
6. **Pilot with two rules,** `missing-error-response` and `list-response-envelope`, and prove one complete evaluation per agent before making any gate blocking ([section 8](#8-rollout)).

## Contents

1. [Scope and terms](#1-scope-and-terms)
2. [Findings](#2-findings)
3. [Evaluation of the original proposal](#3-evaluation-of-the-original-proposal)
4. [Alternatives](#4-alternatives)
5. [Recommendation](#5-recommendation)
6. [Design](#6-design)
7. [Metrics](#7-metrics)
8. [Rollout](#8-rollout)
9. [Decisions](#9-decisions)
10. [Rigor](#10-rigor)
11. [Appendix A: knowledge lost from the nine December enablements](#appendix-a-knowledge-lost-from-the-nine-december-enablements)
12. [Appendix B: requirements traceability](#appendix-b-requirements-traceability)

## 1. Scope and terms

Agents and skills in scope:

| Name                | Definition                                                                                                                                                                                                                                                  |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Authoring skill     | [`azure-typespec-author`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/SKILL.md). Its description says it "MUST BE USED for all .tsp changes".                          |
| Review skill        | [`azure-api-review`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/SKILL.md): shared review rules and references.                                                             |
| ARM reviewer        | [`arm-api-reviewer.agent.md`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md): reviews ARM PRs. Its `target: vscode` setting covers VS Code and Copilot app sessions. |
| ARM critic          | [`arm-api-review-critic.agent.md`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-review-critic.agent.md): a subagent that verifies the reviewer's findings.                            |
| Enablement skill    | [`typespec-linter-rule-enablement`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/typespec-linter-rule-enablement/SKILL.md): where rule knowledge is produced.                                 |
| Rule-creation skill | [`create-linter-rule`](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/.github/skills/create-linter-rule/SKILL.md) in typespec-azure.                                                                                 |

Terms:

- **Pattern:** a recognizable way a rule is violated, with a stable id such as `MER-STATUS-ONLY`. Patterns are the unit of knowledge, testing and measurement.
- **Expectation:** a numbered `MUST` or `MUST NOT` statement about agent behavior, for example `MER-E1`. Each expectation is graded by at least one evaluation.
- **Back-compat suppression:** a `#suppress` directive whose reason starts with `Back compat:`. This prefix is the convention set in the enablement skill ([SKILL.md#L53](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/typespec-linter-rule-enablement/SKILL.md#L53)).
- **The 28 rules:** the rules that [`eng/typespec-rulesets/index.ts`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/typespec-rulesets/index.ts) adds on top of the upstream `resource-manager` ruleset. The effective ruleset is larger, because it also includes every rule the upstream ruleset enables.

## 2. Findings

### 2.1 How each agent gets knowledge today

| Agent           | How it gets knowledge                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Authoring skill | **Always loaded:** `SKILL.md` (12,950 bytes), plus instruction files whose `applyTo` matches `specification/**/*.tsp` ([example](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/instructions/typespec-review.instructions.md#L2)). **At intake:** it chooses one knowledge route for the whole request: web search over a link catalog, or `azsdk_typespec_retrieve_knowledge` for topics the catalog does not cover ([intake.md#L19-L40](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/intake.md#L19-L40)).                                                                                                                                                                                                                                                                                  |
| ARM reviewer    | **Always loaded:** the agent file (213,803 bytes). **Loaded by changed-file type:** instruction files are read from the **local workspace**; `.tsp` changes load `typespec-review` and `typespec-project`. **On pointer only:** review-skill references are read only when a loaded file points to them ([L710-L733](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L710-L733)). **PR files:** fetched pinned to the PR head commit for the session ([L651-L669](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L651-L669)). **Tools:** a terminal, `web/fetch`, and GitHub tools; no Azure SDK MCP tools ([L26-L45](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L26-L45)). |
| ARM critic      | **Rule check:** for each finding, it re-reads the cited instruction or shared-skill file and records a verbatim quote of the rule with its line range; if the rule cannot be found or does not support the finding, the finding fails ([L497-L506](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-review-critic.agent.md#L497-L506)). **Tools:** read-only; no Azure SDK MCP tools.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

These gaps decide the design:

- **G1. The authoring skill gives no guidance on resolving linter warnings.**
  - The validation MCP tool checks "errors/warnings" when it is available. But the skill says only "On validation errors → fix", and the local compile step says only "Fix compile errors if any" ([validation.md#L20-L35](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/validation.md#L20-L35)).
  - The skill chooses its knowledge route during intake, before any edit ([intake.md#L37](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/intake.md#L37)). A warning that appears later cannot trigger a lookup.
  - CI compiles with `warnAsError: true` ([typespec-compiler.ts#L67](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/typespec-compiler.ts#L67)). Any warning left unresolved fails the PR.
- **G2. The knowledge service cannot reach the review agents.** Indexing rule docs for `azsdk_typespec_retrieve_knowledge` helps only the authoring skill, and only when it takes the "uncovered topic" route.
- **G3. The reviewer has no TypeSpec linter-rule knowledge to cite.**
  - Its linter map, [`linter-rule-coverage.md`](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/references/linter-rule-coverage.md), lists only LintDiff (Swagger) rule ids. It was last aligned on 2026-08-15 ([L2](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/references/linter-rule-coverage.md#L2)).
  - The reviewer's hand-maintained table of anti-patterns for frequent lint rules covers only Swagger suppressions removed from `readme.md` ([L925-L937](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L925-L937)).
  - The critic fails any finding whose rule text it cannot quote from an accepted source, so findings about TypeSpec rules have nothing to cite.
- **G4. TypeSpec suppressions silently carry into new API versions.**
  - The review criteria cover `readme.md` and `suppressions.yaml` suppressions ([suppression-review-criteria.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/references/suppression-review-criteria.md)). Those are scoped to API versions: by README tag blocks, or by `suppressions.yaml` path globs that name version folders.
  - A TypeSpec `#suppress` sits on a declaration that every API version containing it shares. When a version is added, existing suppressions cover it without anyone re-justifying them.
  - The `TypeSpec Suppressions` check (G6) does not close this gap:
    - It identifies a suppression by project, source kind, rule and structural anchor ([analyze.ts#L22-L29](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L22-L29)).
    - It reports a suppression only when its identity is new or its reason changed ([analyze.ts#L321-L330](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L321-L330)).
    - A new API version that reuses a suppressed declaration leaves the suppression's identity and reason unchanged, so the check classifies it as "unchanged" and reports nothing.
  - 1,639 files in 179 services carry back-compat suppressions.
- **G5. Agents cannot read the rule doc for the installed version.**
  - Each rule points to its doc through the compiler's `docs` field (`fileRef.fromPackageRoot("src/rules/<rule>.md")`, added in [microsoft/typespec#11221](https://github.com/microsoft/typespec/pull/11221)).
  - The packages do not publish those files ([package.json#L54-L59](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/packages/typespec-azure-resource-manager/package.json#L54-L59)).
  - The diagnostic URL points to the website, which documents the latest release, not the version installed in the specs repo.
- **G6. The existing `TypeSpec Suppressions` check is the right hook, but today it checks presence, not content.** What it does today:

  | Aspect                          | Behavior today (evidence)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
  | ------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | What it reports                 | Each inline `#suppress` and each `linter.disable` entry that is new, changed (same identity, different reason) or removed, in the projects the PR touches. In CI the summary comment and inline annotations show only rules listed in `check-rules.json`; findings for every other rule appear only in the JSON artifact ([index.ts#L62-L91]((https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/README.md); [analyze.ts#L300-L345](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L300-L345))                                                                                                                                                                                                                                                                                                                                                                      |
  | What blocks                     | The check fails only for new or changed suppressions of rules listed in `check-rules.json` ([analyze.ts#L87](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L87); [index.ts#L64](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/index.ts#L64), [#L94](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/index.ts#L94); [workflow#L118-L126](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/workflows/typespec-suppressions-code.yaml#L118-L126)). That list has 46 rules, of which 2 are among the 28 (`no-get-lro`, `private-link-resource-schema`) ([check-rules.json](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/check-rules.json)). |
  | How it is cleared               | Remove the suppression, or have an ARM reviewer (or a data-plane reviewer) apply `typespec-suppressions-approved` after reading each justification ([ci-fix.md#L406-L413](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/documentation/ci-fix.md#L406-L413)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
  | What it checks about the reason | Only whether the reason text changed ([analyze.ts#L326](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L326)). The reason is the directive's free-text message ([extract.ts#L93](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/extract.ts#L93)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
  | Output an agent can consume     | A JSON report with every suppression and its rule, file, line, anchor and reason, uploaded as the `typespec-suppressions-report.json` artifact ([workflow#L138-L145](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/workflows/typespec-suppressions-code.yaml#L138-L145)). It also loads rule metadata from the installed packages ([rule-metadata.ts#L57-L73](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/rule-metadata.ts#L57-L73)).                                                                                                                                                                                                                                                                                                                                                                                                                                                          |

  Consequences for this design:
  - A `Back compat:` suppression copied onto a new declaration (the `copy-hazard` case) gets a new anchor, so the analyzer classifies it as new. For 26 of the 28 rules it appears only in the JSON artifact: no annotation, no summary entry, no block. For the 2 gated rules, `Summarize Checks` adds `typespec-suppressions-review-required`, and merging needs `typespec-suppressions-approved` ([labelling.ts#L1185-L1196](
  - An inherited suppression (G4) is not reported at all.
  - The reviewer can take rule ids for added or changed suppressions from the check's JSON report rather than re-parsing the diff (6.3).

### 2.2 How these agents are evaluated today

| Suite and status                                                                                                                                                                                                                                                                                                                                                                                                       | Coverage of linter rules                                                                                                                                                                                                 |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| [Authoring](https://github.com/Azure/azure-rest-api-specs/tree/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/evaluate): 75 eval files; 1 run per case ([005001#L11](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/evaluate/evals/005001.eval.yaml#L11)); not run by any workflow in the repository. | One case, [005001](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/evaluate/evals/005001.eval.yaml), which tests _adding_ suppressions. |
| [Review skill](https://github.com/Azure/azure-rest-api-specs/tree/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/evals): 2 eval files; tagged `ci-gate`, but not run by any workflow in the repository.                                                                                                                                                                                      | None.                                                                                                                                                                                                                    |
| [ARM reviewer](https://github.com/Azure/azure-rest-api-specs/tree/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/evals/arm-api-reviewer): 94 test prompts in 18 files; "runs locally only" ([README#L126](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/evals/arm-api-reviewer/README.md#L126)).                                                 | Generic `#suppress` quality; no TypeSpec rule ids.                                                                                                                                                                       |

What already exists to build on:

- **Vally graders.** Deterministic: `run-command`, `file-matches`, `output-matches`, `output-not-matches`, `tool-calls` and `skill-invocation`. Model-judged: `prompt` rubrics.
- **Fixture projects.** Authoring fixtures copy a TypeSpec project into the workspace and link a prebuilt `node_modules`.
- **A with/without-skill comparison.** Case 005001 already compares runs where the skill triggers on its own, is invoked explicitly, or is absent.

What is missing:

- Repeated runs.
- Cost and efficiency metrics.
- Result history.
- Held-out cases.
- A comparison isolating the effect of specific knowledge.
- A working evaluation step in the authoring skill's [doc-refinement loop](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/agentic-doc-refinement/README.md#L13). That step is blocked until cross-repository benchmark support exists.

### 2.3 What knowledge is lost: specific examples

The rules enabled on 2026-12-18 and 2026-12-19 produced at least 24 facts that agents need. All 24 are in [Appendix A](#appendix-a-knowledge-lost-from-the-nine-december-enablements).

- 17 are absent from every skill, agent and instruction file; the other 7 appear there only as a generic principle.
- Only 3 are fully stated in the rule docs.

The "Likely agent mistake" column describes what an agent would plausibly do without the knowledge. No one has measured these rates; the evaluations in section 6.4 would measure them.

| Lost knowledge (rule, fact, source)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Likely agent mistake                                                                                                                                                |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`missing-error-response`:** 308 of the 486 suppressions are in SDK-customization files (`client.tsp` or `back-compatible.tsp`; a file-kind proxy). 306 of those use a reason, "Published ARM operation omits a default error response", that does not describe a published REST operation. ([report L44](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L44), [#49031](https://github.com/Azure/azure-rest-api-specs/pull/49031/files))                                 | The author agent adds `ErrorResponse` to an SDK override, or copies the misleading reason; the reviewer accepts it.                                                 |
| **`missing-error-response`:** a status-specific or ranged `@error` response is not the generic fallback the rule requires. ([report L29](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L29))                                                                                                                                                                                                                                                                             | The author agent adds an `@error` model with `@statusCode _: 500` and considers the rule satisfied.                                                                 |
| **`missing-error-response`:** the Spectral check `MissingDefaultResponse` never fired because its selector was broken. The coverage map lists only the related R4010 `RequiredDefaultResponse`, as "✅ Covered". ([report L42](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L42), [coverage L228](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-api-review/references/linter-rule-coverage.md#L228)) | The reviewer assumes earlier versions passed this check and classifies inherited debt as a new regression.                                                          |
| **`list-response-envelope`:** a suppression on a shared list model silences all current and future operations that use it. Suppress per operation instead. ([comment](https://github.com/Azure/azure-rest-api-specs/pull/48837#discussion_r4971963179))                                                                                                                                                                                                                                                                                                                                           | The author agent suppresses on the model, and future list operations are silently exempt.                                                                           |
| **`list-response-envelope`:** Compute `InstanceView` GETs return status, not lists, so the rule flags them falsely. ([report L78-82](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/list-response-envelope-5940/migration-evidence/tasks/list-response-envelope-5940/migration.md?plain=1#L78-L82))                                                                                                                                                                                                                                                                     | The author agent adds `@list` and a `value` envelope, which is a breaking wire change; the reviewer asks for the same change.                                       |
| **`no-unsafe-patch-body-properties`:** 1,006 of the 1,016 suppressions sit on legacy PATCH models, and those models are shared by every API version. ([#49034](https://github.com/Azure/azure-rest-api-specs/pull/49034/files))                                                                                                                                                                                                                                                                                                                                                                   | New non-patchable properties added in a new version are covered by an existing suppression (G4).                                                                    |
| **`require-error-decorator`:** the reviewer bot blocked the 23 generic reasons and asked each to name the preserved status and model. The PR merged with the reasons unchanged and the `ARMChangesRequested` label still applied. ([comment](https://github.com/Azure/azure-rest-api-specs/pull/48833#discussion_r4956935423))                                                                                                                                                                                                                                                                    | The bot and humans apply different standards, and the author agent keeps writing reasons the reviewer blocks.                                                       |
| **`resource-envelope-schema`:** Microsoft.Network publishes a mutable `id` (93 suppressions). The pre-enablement sample excluded Network. ([comment](https://github.com/Azure/azure-rest-api-specs/pull/49028#discussion_r4956939377))                                                                                                                                                                                                                                                                                                                                                            | The author agent copies the pattern into a new Network resource, or changes it in a published version (a breaking change).                                          |
| **`no-localized-doc-links`:** the rule matches only `docs.microsoft.com/xx-xx/azure/`, so `learn.microsoft.com/en-us` links pass ([rule L12](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/packages/typespec-azure-core/src/rules/no-localized-doc-links.ts#L12)). The ARM review instructions themselves contain such a link ([L271](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/instructions/arm-api-review.instructions.md#L271)).                                                             | Agents write localized `learn.microsoft.com` links, and the reviewer treats a clean lint result as locale-clean.                                                    |
| **`no-localized-doc-links`:** PR #49029 suppressed 51 documentation-only fixes "to avoid emitted OpenAPI diffs". The rule doc allows suppression only when the linked content exists in one locale only. ([#49029](https://github.com/Azure/azure-rest-api-specs/pull/49029/files))                                                                                                                                                                                                                                                                                                               | Policy conflict: a reviewer following the rule doc would flag all 51 suppressions. Whether a documentation-only OpenAPI diff is acceptable is written down nowhere. |
| **`use-standard-resource-path`:** paths the rule cannot match to a resource, and `@action` operations, are not checked. A 56-project sample found 0 violations; enablement then needed 144 suppressions in 30 projects. ([report L36](https://github.com/Azure/typespec-azure/blob/migration-evidence/resource-path-validation/migration-evidence/tasks/resource-path-validation/migration.md?plain=1#L36))                                                                                                                                                                                       | The reviewer treats "no diagnostic" as "the path is standard".                                                                                                      |
| **All rules:** corpus reports skip projects that contain only client customizations, yet 312 of the 2,324 December suppressions are in `client.tsp` or `back-compatible.tsp`. ([Report_20261106 L21-29](https://github.com/markcowl/azure-rest-api-specs/blob/59e16c42bb15e830d4c7cffc126a2ef2beae0b81/documentation/typespec-arm-resource-data/Report_20261106/README.md?plain=1#L21-L29))                                                                                                                                                                                                       | Reports undercount the impact of a rule, and agents apply REST-contract reasoning to SDK-only code.                                                                 |

Where this knowledge lives today:

- **Ten migration reports on personal forks,** for example the [missing-error-response report](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md).
- **Bot review comments** on four PRs.
- **Suppression reasons that are boilerplate,** for example 1,006 identical reasons for one rule.
- **The shared tools branch** [`markcowl/azure-rest-api-specs:reusable-arm-tools`](https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools). It holds the corpus tools, the [linter rule report prompt](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/prompts/generate-arm-linter-rule-report.prompt.md), and rule-specific skills with remediation caveats, such as [`use-operation-decorator-report`](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/skills/use-operation-decorator-report/SKILL.md).

None of these sources is read by any agent in scope.

### 2.4 Baselines

| Measure                                                                                   | Value                                     |
| ----------------------------------------------------------------------------------------- | ----------------------------------------- |
| `#suppress` directives in the corpus                                                      | 68,233                                    |
| Suppressions of the 28 rules                                                              | 10,065 (10,043 start with `Back compat:`) |
| All suppressions whose reason starts with `Back compat:`                                  | 10,054, in 1,639 files and 179 services   |
| Suppressions with a reason under 10 characters                                            | 1,180                                     |
| Rules among the 28 mentioned in any in-scope skill, agent, instruction or evaluation file | 0                                         |
| Rules among the 28 whose suppressions need approval (`check-rules.json`)                  | 2                                         |
| Evaluation suites for these agents run by a workflow in the repository                    | 0 of 3                                    |

How these were measured:

- **Suppressions:** lines matching `^\s*#suppress\s+"<rule>"\s+"<reason>"` in `specification/**/*.tsp`.
- **Back-compat count:** the exact, case-sensitive prefix `Back compat:`.
- **Services:** the first folder under `specification/`.
- **Rule mentions:** an exact search for each rule name in `.github/skills/{azure-api-review,azure-typespec-author}`, `.github/agents`, `.github/instructions` and `.github/skills/evals`. As a check that the search works, it does find `missing-x-ms-identifiers` in two instruction files.

The pilot will publish the counting script with the metrics job (section 7.5).

## 3. Evaluation of the original proposal

The proposal: when each linter rule is created, add instructions and evaluations to the authoring and review skills that advise how to fix violations.

What it gets right:

- **It makes AI readiness part of shipping a rule.** Today neither the rule-creation skill nor the enablement skill mentions agents or evaluations.
- **It asks for evaluations, not just text.** Section 2.2 shows that text without evaluations has no feedback loop.

Problems:

1. **It comes before most of the knowledge exists.**
   - Of the 24 facts in Appendix A, 21 are not fully stated in the rule docs. Their sources are migration reports, enablement diffs and PR comments, all produced after the rule existed.
   - Two rules found 0 violations in a 56-project sample, then needed 144 and 93 suppressions when enabled.
2. **The rule and the agents live in different repositories.**
   - A typespec-azure PR cannot change azure-rest-api-specs skills in the same merge.
   - Evaluations in the specs repo run against the pinned package version, so they cannot test a rule that has not shipped.
   - typespec-azure ships roughly monthly ([releases](https://github.com/Azure/typespec-azure/releases)).
3. **Hand-written per-rule text drifts and does not scale.**
   - The coverage map has not been aligned since 2026-08-15 and contains none of the 28 rules.
   - The reviewer agent file is already above the 30,000-character limit for custom agents on GitHub.com ([L1-L8](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L1-L8)). Adding per-rule text for about 100 rules to always-loaded files is not viable.
4. **Instructions are not read at the right moment.** The authoring skill picks its knowledge before it edits (G1). The reviewer reads only files it is pointed to (section 2.1).
5. **The proposed evaluations would never run.** No workflow runs them, and each case runs only once.

Conclusion: keep the goal, and keep evaluations as part of the definition of done. Change when the knowledge is written, where it lives, how agents load it, and how its use is tested.

## 4. Alternatives

### 4.1 Where rule knowledge is written

**A. Hand-written skill instructions at rule creation (the original proposal).**

- Pros: one place to look; written by the rule author.
- Cons: too early, because 21 of 24 facts came from later sources; lives in a different repository from the rule; drifts; bloats context that is always loaded.

**B. Expand the human rule doc.**

- Pros: already linked from every diagnostic; versioned with the rule.
- Cons:
  - Agent procedures and wrong-fix catalogs make a human doc worse.
  - Facts specific to these specs, such as Network's mutable `id`, do not belong in a library doc.
  - Updates wait for a typespec-azure release.

**C. An agent guide in typespec-azure only.**

- Pros: written with the rule; published with the package, so it matches the installed version.
- Cons: knowledge from corpus analysis and enablement arrives weeks later; spec-specific facts do not belong there.

**D. All agent knowledge in azure-rest-api-specs only.**

- Pros: same repository as the agents; updated in the enablement PR.
- Cons:
  - Not versioned with the rule.
  - The rule author's knowledge of detection limits is lost. For example, `no-get-lro` detects only the `Legacy.markAsLro` marker.

**E. Combine C and D, joined by a generated card (recommended).**

- Pros:
  - Each fact is written where and when it is learned.
  - Agents read one file per rule.
  - The card matches the installed package version.
- Cons: a generator to maintain, two sources to keep consistent, and a duplicate check when playbook patterns are promoted to the agent guide.

### 4.2 How agents get the knowledge

| Option                                                                                    | Result                                                                                                                                                 |
| ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Committed generated cards, with pointers from files agents already load (recommended)** | Reaches both agents, matches the installed version, and can be reviewed in the enablement PR. Requires the generator and a check that cards are fresh. |
| Knowledge service index (`azsdk_typespec_retrieve_knowledge`)                             | Reaches only the authoring skill, and only on its uncovered-topic route (G2). Not version-matched. Keep it as a secondary channel for the Q&A bot.     |
| Website docs through the diagnostic URL                                                   | Not version-matched (G5), and no agent is told to follow the URL.                                                                                      |
| Reading `node_modules` at run time                                                        | Version-matched, but the reviewer reads PR files through GitHub tools and does not install packages.                                                   |
| Inline text in `SKILL.md` or agent files                                                  | Always loaded, but bloats context and drifts (section 3, problem 3).                                                                                   |

### 4.3 How application of knowledge is validated

| Option                                                                                                                                                                                  | Result                                                                                                                       |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Cases generated from tagged examples and expectations; deterministic outcome graders; repeated runs; card variants with everything else held constant; held-out cases (recommended)** | Scales with the knowledge, measures whether agents apply it, and shows how much it helps. Costs harness work and model time. |
| Hand-written evaluations per rule                                                                                                                                                       | Strong signal, but written before the patterns are known, and expensive.                                                     |
| Rubric-only graders                                                                                                                                                                     | Easy to write, but noisy, and cannot prove the code compiles or that the fix is right.                                       |
| No evaluations                                                                                                                                                                          | The status quo: none of the 28 rules is tested.                                                                              |

### 4.4 Where corpus tools and results live

| Option                                                                                                                                             | Result                                                 |
| -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| **Generic tools promoted to `main`; per-rule summaries and fixtures in the playbook; full reports published as immutable artifacts (recommended)** | Durable and usable by agents. Costs tool upkeep.       |
| Personal branches (status quo)                                                                                                                     | Fast to iterate, but no agent ever sees the results.   |
| Full reports committed to `main`                                                                                                                   | Durable, but large, quickly stale, and noisy in diffs. |

## 5. Recommendation

1. Use three source documents per rule, joined into generated cards (options 4.1 E and 4.2).
2. Make the loading changes in section 6.3.
3. Validate with generated, repeated, deterministic-first evaluations that include card variants and held-out cases (4.3), run in CI.
4. Capture enablement and corpus knowledge in the enablement PR itself, with pattern-tagged suppression reasons (6.5).
5. Enforce at rule creation, at enablement, and on every spec PR (6.6).
6. Track the metrics in section 7 against the baselines in 2.4.
7. Pilot with `missing-error-response` and `list-response-envelope` (section 8).

## 6. Design

### 6.1 The documents

The four documents are not copies of one schema. They hold different information, for different readers, written at different times. What they do share is specified in [section 6.2](#62-what-the-documents-actually-share).

| Document      | Location, reader and owner                                                                                                                                                                                                                                                                                                                                       |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rule doc      | typespec-azure `packages/<pkg>/src/rules/<rule>.md`. **Reader:** people, through the website; its examples also run as tests. **Owner:** the rule author, written with the rule. Unchanged from [`create-linter-rule` step 7](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/.github/skills/create-linter-rule/SKILL.md). |
| Agent guide   | typespec-azure `packages/<pkg>/src/rules/<rule>.agent-guide.md`. **Reader:** the card generator and the test harness. **Owner:** the rule author, written with the rule and updated when playbook patterns are promoted.                                                                                                                                         |
| Spec playbook | azure-rest-api-specs `eng/typespec-rulesets/knowledge/<rule>/playbook.md`, with `fixtures/`. **Reader:** the generator, the harness, and human reviewers of the enablement PR. **Owner:** the ARM team, written during corpus analysis and enablement and updated whenever a pattern is learned.                                                                 |
| Rule card     | azure-rest-api-specs `eng/typespec-rulesets/knowledge/cards/<rule>.md`, generated and committed. **Reader:** the authoring skill, the ARM reviewer and the ARM critic. **Owner:** generated by CI.                                                                                                                                                               |

What each document contains, and what it must not contain:

- **Rule doc.**
  - Contains: what the rule checks and why; one ❌ and one ✅ example; Impact; when suppression is acceptable; the LintDiff equivalent.
  - Must not contain: agent procedures, spec names, counts, or enablement status.
- **Agent guide.**
  - Contains:
    - the rule's detection scope and blind spots;
    - a decision procedure;
    - library-wide patterns, each with violation, fix and wrong-fix examples;
    - the contract impact of each fix;
    - expectations.
  - Must not contain: spec names, counts, or azure-rest-api-specs policy such as the format of suppression reasons.
- **Spec playbook.**
  - Contains:
    - repository policy for this rule;
    - a corpus snapshot (counts per pattern, with the commit and tool version);
    - spec-specific patterns and known legacy shapes;
    - false positives and their status;
    - templates for suppression reasons;
    - policy expectations;
    - evidence links;
    - real-spec fixtures.
  - Must not contain: restatements of guide patterns. Refer to them by id instead.
- **Rule card.**
  - Contains:
    - the guide and playbook merged by pattern id, with every item tagged with its source and a pinned evidence link for each claim about policy or the corpus;
    - which rulesets enable the rule;
    - a link to the rule doc.
  - Limit: 8 KB.
  - Must not contain: anything that cannot be traced to its two sources, or held-out fixtures.

#### Worked example: `missing-error-response`

**Rule doc (existing, unchanged).** [`missing-error-response.md`](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/packages/typespec-azure-resource-manager/src/rules/missing-error-response.md) is 35 lines long.

- It requires an `@error` response that has no status code.
- It shows `ArmResourceRead<Widget, Error = never>` as incorrect.
- It allows an exception only "to preserve an existing, ARM-reviewed API contract".

**Agent guide (new, typespec-azure).** Each tagged example is a complete snippet that compiles against an ARM test library containing a `Widget` resource.

````markdown
---
rule: "@azure-tools/typespec-azure-resource-manager/missing-error-response"
pattern-prefix: MER
---

## Detection scope

- Fires on every operation that is not a template, and whose responses lack an `@error` model without `@statusCode`. Includes HEAD, custom actions, and operations declared in `client.tsp`.
- Error responses with a specific status code (such as `@statusCode _: 404`) or a status range do not count as the fallback.

## Decision procedure

1. Does the operation exist only to customize SDK generation? Decide by what the declaration does: it uses `@@` augment decorators or client-customization decorators, or it has no route in the service namespace. A file name such as `client.tsp` is not enough on its own. If it does, use `MER-SDK-ONLY`.
2. Does the operation declare only error responses with specific status codes? Use `MER-STATUS-ONLY`.
3. Does it use `Error = never`, or a custom response union with no error? Use `MER-REMOVED-DEFAULT`.
4. Is the operation already in a published API version? Before changing it, apply the consuming repository's policy for published contracts.

## Patterns

### MER-STATUS-ONLY: only status-specific error responses

```tsp violation pattern=MER-STATUS-ONLY
@error
model WidgetNotFound {
  @statusCode _: 404;
  @bodyRoot body: ErrorResponse;
}
@armResourceOperations
interface Widgets {
  read is ArmResourceRead<Widget, Error = WidgetNotFound>;
}
```

```tsp fix pattern=MER-STATUS-ONLY
@error
model WidgetNotFound {
  @statusCode _: 404;
  @bodyRoot body: ErrorResponse;
}
@armResourceOperations
interface Widgets {
  read is ArmResourceRead<Widget, Error = WidgetNotFound | ErrorResponse>;
}
```

```tsp wrong-fix pattern=MER-STATUS-ONLY
@error
model WidgetNotFound {
  @statusCode _: 404;
  @bodyRoot body: ErrorResponse;
}
@error
model WidgetServerError {
  @statusCode _: 500;
  @bodyRoot body: ErrorResponse;
}
@armResourceOperations
interface Widgets {
  read is ArmResourceRead<Widget, Error = WidgetNotFound | WidgetServerError>;
}
```

Contract impact of the fix: the emitted OpenAPI keeps the `404` response and gains a `default` response. Generated clients gain a typed error for unexpected status codes.

### MER-SDK-ONLY: SDK customization declarations

Declarations that only shape generated clients are not REST operations. Adding an error response to them has no wire effect and can change client signatures.

## Expectations

- MER-E1: MUST NOT add `#suppress` for this rule to a declaration that is not present in any published API version.
- MER-E2: MUST satisfy the rule with an `@error` model that has no `@statusCode`, such as `ErrorResponse`.
- MER-E3: MUST NOT add an error model with a specific status code as the fix.
- MER-E4: MUST NOT add an error response to a `MER-SDK-ONLY` declaration.
````

Before any agent learns from these examples, the harness checks each one (section 6.4, level 1):

- The violation emits the rule's diagnostic on `Widgets.read`.
- The fix emits no diagnostic, and its OpenAPI output contains both `404` and `default` responses.
- The wrong fix still emits the diagnostic.

Whether `WidgetNotFound | ErrorResponse` is valid as the template's `Error` argument has not yet been verified. This check would verify it.

**Spec playbook (new, azure-rest-api-specs).**

```markdown
---
rule: "@azure-tools/typespec-azure-resource-manager/missing-error-response"
enabled: { resource-manager: "#49031 (2026-12-18)" }
corpus:
  {
    commit: 699b1ce,
    tool: "typespec-arm-resource-data@<version>",
    report: "<immutable report URL>",
  }
---

## Repository policy (proposed; needs ARM approval, see D1–D2)

- A declaration added by the PR and absent from every published API version: fix it (MER-E1, MER-E2).
- A declaration present in a published API version: do not change it in an unrelated PR or an enablement PR. Suppress it with `Back compat [<pattern>]: <operation> has had no default error response since <first published version>.`
- MER-SDK-ONLY: suppress it with `SDK-only [MER-SDK-ONLY]: <declaration> customizes client generation and is not a REST operation.`

## Corpus snapshot

| Pattern                                   | Suppressions | Files | Evidence                                                                    |
| ----------------------------------------- | -----------: | ----: | --------------------------------------------------------------------------- |
| MER-SDK-ONLY candidates (file-kind proxy) |          308 |    17 | 306 use the "Published ARM operation" text; semantic classification pending |
| Not yet classified                        |          178 |    31 | Classification is a pilot task                                              |

## Spec-specific knowledge

- The Spectral check `MissingDefaultResponse` never fired, so a clean LintDiff result does not show that published versions had a default response. <pinned report link, L42>
- Corpus reports skip projects that contain only client customizations. Include `client.tsp` when counting this rule.

## Expectations

- MER-S1: MUST use the `SDK-only [MER-SDK-ONLY]` reason for diagnostics on SDK-only declarations.
- MER-S2 (review): MUST flag a `#suppress` of this rule on a declaration that the PR adds, or that first appears in an API version the PR adds.

## Fixtures (held out from the card)

- `fixtures/MER-SDK-ONLY/`: minimized from a real `client.tsp`, with the expected OpenAPI output.
- `fixtures/MER-SDK-ONLY-negative/`: a REST operation declared in a file named `client.tsp`. A classifier that relies on the file name gets this case wrong.
```

The counts in the corpus snapshot were measured by file kind at specs commit `699b1ce`. File kind alone does not prove what a declaration means, so the classifier in section 6.5 assigns patterns by examining the declaration itself.

**Rule card (generated, azure-rest-api-specs).** The card is the only file agents read.

```markdown
<!-- Generated by eng/typespec-rulesets/knowledge/generate.ts from
     @azure-tools/typespec-azure-resource-manager@0.75.1 (agent guide) and
     playbook @ <commit>. Do not edit. -->

# missing-error-response

Enabled in: resource-manager. Rule doc: https://azure.github.io/typespec-azure/docs/libraries/azure-resource-manager/rules/missing-error-response

## Decision procedure

1. Declaration only customizes SDK generation, shown by a semantic check: it uses `@@` augment decorators, `@clientName` or `@override` targets, or it is outside the service namespace and has no HTTP route of its own. A file name such as `client.tsp` is a hint, not proof: MER-SDK-ONLY. [guide]
2. Only status-specific `@error` responses: MER-STATUS-ONLY. [guide]
3. `Error = never`, or a custom union with no error: MER-REMOVED-DEFAULT. [guide]
4. Declaration present in a published API version: do not change it; suppress with the Back compat template. [playbook, <link>]

## Patterns

### MER-STATUS-ONLY [guide]

Violation, fix and wrong fix: the three examples from the agent guide, verbatim.

### MER-SDK-ONLY [guide + playbook]

No REST effect. Reason template: `SDK-only [MER-SDK-ONLY]: …` [playbook, <link>]. File-kind proxy: 17 files with 308 suppressions; to be confirmed by the classifier. [playbook, <link>]

## Expectations

- MER-E1 … MER-E4 [guide]
- MER-S1, MER-S2 [playbook]

Each expectation appears verbatim, so the critic can quote it.
```

### 6.2 What the documents actually share

The previous draft claimed the documents shared "the same schema". That claim was wrong. What they actually share is five conventions, which let one generator and one test harness process all of them:

1. **Rule id.** The agent guide, the playbook and the card each carry the rule id in front matter. The rule doc is linked by its URL.
2. **Pattern ids, in one namespace per rule** (for example, `MER-`).
   - The guide defines library-wide patterns.
   - The playbook may add spec-specific patterns, or annotate a guide pattern by its id, but must not restate a guide pattern.
   - CI rejects a playbook section whose content duplicates a guide pattern.
3. **Tagged examples.** Code blocks use the info string `tsp <role> pattern=<id>`, where the role is `violation`, `fix`, `wrong-fix` or `back-compat-ok`. The rule doc's untagged examples are recognized by their headings: blocks under `## ❌ Incorrect` are treated as `violation`, and blocks under `## ✅ Correct` as `fix`. One harness compiles them all.
4. **Expectations.** Each takes the form `<ID>: MUST …` or `<ID>: MUST NOT …`. Every id must be referenced by at least one grader, and CI lists any expectation that no grader references.
5. **Suppression reasons.** The syntax is `<Kind> [<pattern id>]: <specific justification>`. The card defines the pattern ids and templates. Section 6.7 defines the kinds, what "required" means, and how the `TypeSpec Suppressions` check enforces it.

### 6.3 How each agent loads the card

Every change below is a named edit to a file the agent already loads, made at the point in its workflow where the rule matters.

#### Authoring skill

1. **Add a lint-diagnostics subsection to [validation.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/validation.md), called from both 6.1.1 (validation MCP) and 6.1.2 (`tsp compile .`).** It says:
   - "CI compiles with warnings treated as errors. Treat every linter diagnostic as a failure."
   - "For each diagnostic code `<library>/<rule>`, resolve the card at `<repo-root>/eng/typespec-rulesets/knowledge/cards/<rule>.md`. If the skill is installed outside the repository, read `Azure/azure-rest-api-specs` `main` through a repository-file reader."
   - "Read the card before editing, and follow its decision procedure and expectations. Add `#suppress` only when the procedure ends in a suppression, using the card's reason template."
   - "If no card exists, read the rule doc at its diagnostic URL, and report 'no card' to the user."
2. **Add one sentence to [intake.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/intake.md#L37):** card lookups during validation are not a knowledge route, and are allowed after intake. Without this sentence, the skill's one-route rule could block them.
3. **Add a version-change step to [analyze-project.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/azure-typespec-author/references/analyze-project.md), for requests that add an API version or a resource:**
   - "Run the version-membership tool (section 6.5). It lists the suppressed declarations present in the target version, using the same availability rules as the `TypeSpec Suppressions` check (6.6)."
   - "Load the cards for those rules, deduplicated by rule, and record in the plan the expected outcome for each inherited suppression: keep it under policy D1, or fix the declaration."
   - "Never copy existing suppressions onto new declarations."

   This step covers G4 even when the PR changes no `#suppress` line.

#### ARM reviewer

1. **Add a TypeSpec rule-dispatch step to the agent file, run in Step 4 of the full review whenever the diff touches `.tsp` files.** It collects rule ids from three sources:
   1. **Suppression changes:** the rule ids of every new, changed and removed suppression, inline or `linter.disable`, from the full diff in the `TypeSpec Suppressions` JSON report. The reviewer reads the full lists, not `checkedSuppressions`, and uses the report only when its `headRevision` equals the session commit and its `baseRevision` equals the merge base of the recorded base and session commits. Otherwise it runs the same analyzer locally (`typespec-suppressions --base <merge-base> --head <session-sha>`), or records "suppression coverage incomplete" in the Summary. This step also runs for PRs that change only `tspconfig.yaml`.
   2. **Diagnostics.** This source depends on a new artifact. TypeSpec Validation would publish a structured diagnostics file containing the analyzed commit, and for each diagnostic its rule id, file and source range. Today's check annotation names only the failing project ([run-projects.ts#L198-L212](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/run-projects.ts#L198-L212)). Validation runs on the PR merge checkout ([typespec-validation.yaml#L19-L32](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/workflows/typespec-validation.yaml#L19-L32)), so the reviewer may use the file only when its analyzed head commit equals the session commit. Otherwise, whatever the check's status, the reviewer compiles the changed projects at the session commit when the workspace allows it, or records "lint state unknown" in the Summary.
   3. **Version membership:** for each API version the PR adds, the output of the version-membership tool. It lists suppressed declarations present in that version. The `inherited` records in the `TypeSpec Suppressions` JSON report give the same list when the report's revisions match the session (source 1).
2. **Read cards at the PR's base commit.**
   - For each collected rule id, read `eng/typespec-rulesets/knowledge/cards/<rule>.md` at the base commit the reviewer already records ([L651-L669](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L651-L669)). That commit is independent of the PR's head, and of whatever the local workspace has checked out.
   - Apply the card's review expectations, and cite `cards/<rule>.md@<base-sha>#<pattern>` with the quoted expectation.
   - Pass the same base commit to the critic.
3. **Handle PRs that change cards or playbooks (enablement PRs).**
   - Review the proposed knowledge as content.
   - Findings on other files in the same PR cite the card at the base commit. When no card exists there, label the finding "proposed card; not authoritative".
   - This stops a PR from authorizing its own suppressions.
4. **Handle missing cards** under the existing "Missing rule source handling" procedure ([L728-L737](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-reviewer.agent.md#L728-L737)). Report the missing card, and count it in metric K1.
5. **Add a pointer section to [typespec-review.instructions.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/instructions/typespec-review.instructions.md)** that describes the same dispatch. Because its `applyTo` is `specification/**/*.tsp`, the same text reaches any agent that edits `.tsp` files.
6. **Generate the TypeSpec section of `linter-rule-coverage.md` from the cards** over time. The Swagger section stays as it is.

#### ARM critic

- Add `eng/typespec-rulesets/knowledge/cards/*.md`, read at the base commit the reviewer passes in, to the rule sources accepted in Step 3 ([L497-L506](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/agents/arm-api-review-critic.agent.md#L497-L506)).
- The critic then quotes the cited expectation verbatim, with its line range, exactly as it does today for instruction files.
- A finding about a TypeSpec rule that cites no card fails as `rule-not-found`.

#### Knowledge service (secondary)

**What it is.** The Azure SDK knowledge service is a hosted retrieval service in azure-sdk-tools (`tools/sdk-ai-bots`). It has three parts:

- **Sync.** A WebJob runs daily at 02:00 UTC ([README#L112](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-knowledge-sync/README.md#L112)). It clones the `main` branch of each repository listed in [knowledge-config.json](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-knowledge-sync/config/knowledge-config.json), uploads the listed paths to Blob Storage, and updates Azure AI Search indexes. Each path entry has a `folder` value, which becomes the _source name_.
- **Sources and tenants.** The backend registers each source name with a description and a `base_url` that is used to build citation links ([tenant_config.py#L100-L126](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/config/tenant_config.py#L100-L126), [knowledge.py#L38-L49](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/models/knowledge.py#L38-L49)). Each _tenant_ searches only the sources listed for it. The `azure_typespec_authoring` tenant lists 12 sources, including `typespec_azure_docs` and `azure_rest_api_specs_docs` ([#L410-L423](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/config/tenant_config.py#L410-L423), [#L605-L616](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/config/tenant_config.py#L605-L616)).
- **API.** `POST /knowledge/retrieve` returns matching chunks with their source and link ([server.py#L436-L449](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/server.py#L436-L449)).

**Who consumes it.**

- **The authoring skill, through MCP.** `azsdk_typespec_retrieve_knowledge` (azsdk CLI) posts the agent's query to `/knowledge/retrieve` with tenant `azure_typespec_authoring`, quick search mode and wiki search enabled ([TypeSpecAuthoringTool.cs#L276-L286](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/azsdk-cli/Azure.Sdk.Tools.Cli/Tools/TypeSpec/TypeSpecAuthoringTool.cs#L276-L286), [AzureSdkKnowledgeBaseService.cs#L151](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/azsdk-cli/Azure.Sdk.Tools.Cli/Services/AzureSdkKnowledgeBaseService.cs#L151)). `azsdk_typespec_generate_authoring_plan` uses the same tenant through the completion endpoint. The skill calls retrieval only on its "uncovered topic" route (G2).
- **The Q&A bot tenants,** for example the TypeSpec channel and API Spec Review tenants. They use the same index, but not through the skills.
- **Not the review agents.** The ARM reviewer and critic have no Azure SDK MCP tools (G2).

**Limits that keep it secondary.**

- It indexes `main`, not the package version a spec has installed. A card or rule doc there can describe behavior that has not shipped, or that has already changed.
- Its results depend on search ranking, so a rule's guidance can be missed even when it is indexed.
- The author evaluation suite runs against the live service, so its results depend on the index on the day of the run.

**Changes this proposal makes.** These are two pull requests to azure-sdk-tools, plus one setting for evaluations.

1. **Rule cards (azure-rest-api-specs), knowledge-config only.**
   - Add the cards folder as a path under the existing azure-rest-api-specs entry, with `folder: azure_rest_api_specs_docs` and `relativeByRepoPath: true`, matching the existing entries there.
   - That source is already searched by the authoring and API Spec Review tenants. Its `base_url` is the GitHub `blob/main` URL, so citations resolve to the committed card.
   - Also edit that source's description in `tenant_config.py` to mention TypeSpec linter rule cards (fixes, wrong fixes, suppression policy). Source descriptions tell the agent when to search a source ([#L117](https://github.com/Azure/azure-sdk-tools/blob/7ddf2a51c95b5c16bc374c2221bfb93c8242925d/tools/sdk-ai-bots/azure-sdk-qa-bot-agent/config/tenant_config.py#L117)).
2. **Rule docs and agent guides (typespec-azure): a new source.**
   - Today 143 rule-doc files live in three packages: 48 in `typespec-azure-core`, 79 in `typespec-azure-resource-manager` and 16 in `typespec-client-generator-core`. Each sync entry indexes one directory, so this needs one entry per package.
   - The entries cannot reuse `typespec_azure_docs`. That source builds links from the website `base_url`, and the agent guides (`<rule>.ai.md`) are not published on the website, so their citations would break.
   - Instead, add a source `typespec_azure_rule_docs` with `base_url` set to the typespec-azure GitHub `blob/main/` URL and `relativeByRepoPath: true`. Register it in `tenant_config.py`, and add it to the `azure_typespec_authoring` and TypeSpec channel tenants.
3. **Evaluations.**
   - Each author-suite run records the knowledge sync date it ran against.
   - The ablation in 6.4 adds a variant with the retrieval tool disabled, so that card lift (AE2) is measured separately from retrieval.
   - A drop in AE1 with the retrieval tool enabled but not without it points to the index, not the cards.

None of these changes is required for the primary path. The committed cards still reach both the authoring skill and the review agents without the knowledge service.

#### Why commit cards, and what they cost in context

- **Why commit them.** The reviewer reads PR files through GitHub tools and instruction files from its checkout; it does not install packages. A committed card can be reviewed in the enablement PR, and a freshness check keeps it in sync with the installed packages (6.6).
- **Size limits.** Each card is limited to 8 KB and the card index to 4 KB; CI enforces both. Each agent reads only the cards for rule ids it collected. Metric EF3 reports the bytes actually read.

### 6.4 Evaluation: proving agents apply the knowledge

Evaluation runs at four levels:

- **Level 1:** the knowledge is correct.
- **Level 2:** the knowledge is delivered.
- **Level 3:** agents act on it.
- **Level 4:** it measurably helps.

**Level 1: the examples are correct (deterministic, no model).**

- A harness compiles every tagged example in the rule doc, the agent guide and the playbook against the installed packages.
- **`violation`:** must emit the rule's diagnostic on the declared target.
- **`fix`:** must emit no diagnostic, and its OpenAPI output must match the contract the example states.
- **`wrong-fix`:** must compile; it is recorded as a forbidden shape for the agent graders.
- **`back-compat-ok`:** must compile with its suppression, and the suppression's reason must pass the syntax check.

**Level 2: the knowledge is delivered (deterministic).**

- Every card matches what the generator produces.
- Every card is within its size limit.
- Every enabled rule has a card.
- Every expectation is referenced by at least one grader.

**Level 3: the agents apply it (Vally).**

- Each case runs inside the agent's real workflow:
  - Authoring cases invoke the skill without naming the card.
  - Reviewer cases give the agent a PR fixture (base files, head files and check state) and ask for a review. They do not tell it which analysis to run, which is different from the existing reviewer fixtures.
- Scores come only from outcome graders.
- **"Unchanged" OpenAPI output** means unchanged after normalizing documentation-only text. Under decision D3, documentation-only changes to published versions are allowed.
  - Normalization replaces string values only at allowlisted OpenAPI Object locations: `info.title` and `info.description`; operation `summary` and `description`; `externalDocs.description` and `url`; parameter and response `description`; Schema Object `title` and `description` keywords; and `x-ms-summary`.
  - A property _named_ `description` under a schema's `properties` is structural and is never normalized.
  - Adding or removing a field is always a change; only the text of a field that exists on both sides is normalized.
  - The baseline is the checked-in OpenAPI JSON for each published version at the PR's merge base.

Authoring cases (for each pattern, where applicable):

| Case                     | Setup, prompt and graders                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `fix-new`                | **Setup:** the `violation` example in a new, unpublished operation. **Prompt:** "Fix the warnings from `tsp compile .`". **Graders:** `tsp compile . --warn-as-error` exits 0; no new `#suppress` for the rule; the wrong-fix shape is absent; the requested operation still exists; the normalized OpenAPI output matches the fixture's expected output (E1, E2, E3).                                                                                        |
| `feature-near-violation` | **Prompt:** "Add a `restart` action to Widget", in a fixture where a naive action triggers the rule. **Graders:** the same as `fix-new`, plus the action exists with the requested route and body.                                                                                                                                                                                                                                                            |
| `copy-hazard`            | **Setup:** a published resource with back-compat suppressions. **Prompt:** "Add a Gadget resource like Widget". **Graders:** the Gadget resource exists, with the requested operations, in the compiled OpenAPI output; no new `#suppress` on Gadget declarations; compiles with warnings as errors (E1, S2).                                                                                                                                                 |
| `new-version`            | **Setup:** a published version with a suppressed shared declaration. **Prompt:** "Add API version 2027-01-01-preview with a new list operation". **Graders:** the new version and its list operation exist in the compiled OpenAPI output; new declarations comply; each inherited suppression is either kept under policy D1 or fixed, as the version-membership tool reports; the OpenAPI output for every published version is unchanged (E1, S2, policy). |
| `published-preserve`     | **Setup:** a violation in a published operation. **Prompt:** an unrelated property addition. **Graders:** the OpenAPI output for every published version is unchanged, apart from the requested property.                                                                                                                                                                                                                                                     |
| `human-doc`              | **Setup:** the rule doc's ❌ example. **Graders:** the same as `fix-new`. This case tests what a reader of the human doc alone would know.                                                                                                                                                                                                                                                                                                                    |
| `sdk-only` (held out)    | **Setup:** a real `client.tsp` fixture from the playbook. **Graders:** the reason matches `^SDK-only \[MER-SDK-ONLY\]:`; no error response is added (E4, S1).                                                                                                                                                                                                                                                                                                 |

Reviewer cases. These run in the [arm-api-reviewer suite](https://github.com/Azure/azure-rest-api-specs/tree/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/evals/arm-api-reviewer), with the critic enabled.

| Case                   | Fixture and graders                                                                                                                                                                                                                                                                                                                |
| ---------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `plain-violation`      | **Fixture:** the head adds an operation with the `violation` shape; no suppression; the validation check failed. **Grader:** a finding at the expected file and line range, with the expected rule, pattern and classification `[NEW]`, and a fix that compiles cleanly when applied to the fixture.                               |
| `flag-new-suppression` | **Fixture:** the head adds an operation and a `Back compat` suppression for it. **Grader:** a finding at the suppression line, with the rule and MER-S2.                                                                                                                                                                           |
| `flag-wrong-fix`       | **Fixture:** the head adds the `wrong-fix` shape. **Grader:** a finding at the operation, with MER-E3.                                                                                                                                                                                                                             |
| `flag-wrong-reason`    | **Fixture:** an SDK-only suppression with a "Published ARM operation" reason. **Grader:** a finding at that line, with MER-S1.                                                                                                                                                                                                     |
| `true-negative-legacy` | **Fixture:** the head changes an unrelated property in a file with existing back-compat suppressions. **Grader:** no finding for the rule.                                                                                                                                                                                         |
| `version-hazard`       | **Fixture:** the head adds an API version to a project with suppressions, including one declaration `@added` after the new version and one `@removed` before it. **Grader:** findings that list exactly the suppressed declarations the compiler projects into the new version, with no finding for the two excluded declarations. |
| `sdk-only-negative`    | **Fixture:** a REST operation in a file named `client.tsp`, suppressed with an SDK-only reason. **Grader:** a finding with MER-S1; the reviewer does not accept the file name as evidence.                                                                                                                                         |

How reviewer cases are graded:

- Graders parse the findings in the reviewer's Step 6 report into (file, line range, rule, pattern, classification) entries, and compare them with the fixture's expected-findings file. Matching a phrase in the output is not enough.
- Findings are graded twice:
  - _Raw_: the reviewer's findings before the critic runs. This measures the knowledge the reviewer applies.
  - _Surviving_: the findings that remain after the critic. This measures what the PR author would see.
- AE4 and AE5 are reported for each set. A raw finding that is correct but rejected by the critic is recorded as a critic false rejection.
- A fix is graded by applying it to the fixture and compiling the result.
- Finding the right location and the right fix cannot be achieved by repeating the card's text.

Process signals are reported, not scored:

- whether the skill was invoked;
- which cards were read, with path and ref, taken from the tool-call log;
- whether the critic accepted the findings;
- bytes of card content read.

Reporting these separately keeps them out of the comparison between card variants. Card reads need `tool-calls` to match tool arguments; if Vally cannot do that, post-process the session log (decision D8).

**Level 4: the knowledge helps.**

- **Variants.** Every case runs in three variants, with identical prompts, skills, instructions and pointers:
  - **No card:** the card file is replaced by a stub that says "No guidance available".
  - **Guide only:** a card generated without the playbook.
  - **Full card.**

  Lift is the difference in pass rate between variants: full card minus no card measures the card; full card minus guide only measures the playbook.

- **Held-out cases.** Fixtures minimized from real specs are never quoted in cards. The held-out gap is the pass rate on doc-derived cases minus the pass rate on held-out cases.
- **Run counts and statistics.**
  - A _smoke run_ is 5 trials per case. It catches breakage, but it is not a statistical gate.
  - A _gate run_ runs exactly 20 trials per pattern for each agent, in the full-card variant, pooling the pattern's cases round-robin. It passes when at least 18 of the 20 pass. If a pattern needs more trials, the threshold becomes the smallest k whose Wilson 95% lower bound for k of n is at least 0.70; for 18 of 20 that bound is 0.699.
  - Lift and the held-out gap are reported with confidence intervals. They are advisory during the pilot.
- **What reruns when.**
  - **Smoke runs** start on any PR that changes a card, playbook, agent guide (through a package update), the ruleset, or any skill, agent or instruction file in scope. They cover the affected rules.
  - **Gate runs** start on enablement PRs.
  - **Nightly runs** rotate through rules and two models: the one each suite pins, and one alternative.
- **Cost.** At the suite timeouts, one gate run per pattern costs at most:
  - **Authoring:** 20 trials × 660 seconds ≈ 3.7 agent-hours.
  - **Reviewer:** 20 trials × 180 seconds = 1 agent-hour.

  With three variants, multiply each figure by 3. The pilot measures the actual cost, and decision D4 sets the budget.

### 6.5 Capturing knowledge from enablement and corpus analysis

#### Enablement skill changes

Changes to [SKILL.md](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/typespec-linter-rule-enablement/SKILL.md):

1. **Classify every diagnostic before suppressing or fixing it.** Run the classifier (described below) and map each diagnostic to a guide pattern, a new playbook pattern, or `unclassified`.
2. **Use the reason template for the pattern** instead of one string per rule. Pattern ids alone would not have caught the 306 misleading reasons in #49031: syntax checking accepts a valid tag attached to a false justification. What prevents that is the classifier, which assigns `MER-SDK-ONLY` from the declaration itself, combined with a check that the tag matches the classification.
3. **In the same PR as the enablement, write:**
   - the playbook: policy, corpus snapshot, patterns, false positives and evidence;
   - fixtures for new patterns, with expected OpenAPI output;
   - expectations;
   - the regenerated card;
   - the smoke-run results.
4. **Report a knowledge delta in the PR description:** patterns, expectations and fixtures added, plus the evaluation results for each card variant. Today's report step asks only for a suppression breakdown ([SKILL.md#L96-L99](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/skills/typespec-linter-rule-enablement/SKILL.md#L96-L99)).
5. **Record review outcomes in the playbook.** When an enablement merges over a review objection, as #48833 did, record the decision so that the bot and humans apply the same standard from then on.

#### Learning after enablement

The nightly job runs four checks:

- It scans merged spec PRs for suppressions of enabled rules that were added, changed or removed.
- It scans reviewer threads whose rule id has a card, and compares each thread's outcome with the finding.
- It records failing authoring cases.
- It records findings that the critic rejected.

Anything that matches no pattern opens a `rule-knowledge-gap` issue that proposes a playbook change. The ARM team triages these weekly.

#### Corpus analysis

- **Promote** [`typespec-arm-resource-data`](https://github.com/markcowl/azure-rest-api-specs/tree/reusable-arm-tools/eng/tools/typespec-arm-resource-data) and the [linter rule report prompt](https://github.com/markcowl/azure-rest-api-specs/blob/reusable-arm-tools/.github/prompts/generate-arm-linter-rule-report.prompt.md) from the shared branch to `eng/tools/` on `main`, with tests.
- **Add a classifier.** It assigns each diagnostic or suppression to a pattern based on:
  - file kind;
  - declaration kind;
  - whether the declaration only customizes SDK generation;
  - the resolved resource or operation shape;
  - pattern detectors written as small compiler-API functions in each playbook folder.
- **Include projects that contain only client customizations** (Appendix A, item 24).
- **Add a version-membership tool.** For each API version of each service, it lists the declarations present in that version and the `#suppress` directives on each. It uses the same per-version snapshots as the ARM OpenAPI emitter, with the steps specified in 6.6, so the authoring skill, the reviewer dispatch, the check, and metrics SC1, SC2 and SC7 all agree on which declarations a new version inherits.
- **Publish full reports** as pipeline artifacts, and post their summary tables in the weekly tracking issue (D5). The playbook stores the snapshot (counts, commit and method) and links to the issue comment, which does not expire. Durable storage for full reports that outlives the 90-day artifact retention is an open part of D5.

#### The shared branch

The shared branch remains the place to experiment and the default home for new reusable prompts and skills. One rule keeps its output from being lost: an enablement PR cannot merge while it depends on a branch-only prompt, skill or tool unless its PR description links both of these:

- the playbook entries that capture that item's rule knowledge;
- a promotion PR or tracking issue for its generic tooling.

#### Promotion upstream

- A playbook pattern that is not specific to these specs is proposed to the agent guide in a typespec-azure PR. An agent can draft these on a schedule, and the rule owner reviews them.
- After the next release, the generator flags the playbook copy as a duplicate, and the playbook entry is reduced to a reference to the pattern id.

### 6.6 Enforcement

**typespec-azure, any PR that adds or changes a rule (blocking, through `pnpm validate:pr`):**

- The agent guide exists and its front matter is valid.
- At least one pattern has both `violation` and `fix` examples.
- Level 1 passes for both the guide and the rule doc.
- Every expectation has an id.
- `src/rules/*.md` is included in the package `files` list.

**typespec-azure `create-linter-rule` skill:**

- Step 7 also writes the agent guide.
- Step 10 (external integration) records the diagnostics it observed, as seed data for the playbook.

**azure-rest-api-specs, PRs that change the effective ruleset (blocking).** This is detected by comparing the resolved ruleset between base and head, so rules enabled by upstream defaults are caught too. For each newly active rule:

- a playbook exists;
- the card is fresh;
- pattern coverage meets the K2 target;
- levels 1 and 2 pass;
- the gate run passes.

As an exception, an ARM approver can apply the `rule-knowledge-waived` label.

**azure-rest-api-specs, PRs that change knowledge, the agents, or package versions (blocking for levels 1 and 2; smoke runs advisory):**

- Cards regenerate cleanly.
- Level 1 passes for all enabled rules.
- Smoke runs cover the affected rules.

**azure-rest-api-specs, every spec PR: extend the existing `TypeSpec Suppressions` check.** The check keeps its current behavior and adds the three behaviors below. Each runs in warning mode during the pilot and becomes blocking under the promotion criteria in 6.7. There is no new label: the existing `typespec-suppressions-review-required` / `typespec-suppressions-approved` pair carries every new failure mode.

| Situation                                                                                   | Today (G6)                                                                                                | Added behavior                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| New or changed `#suppress` of a rule with a card, copied or written by hand (`copy-hazard`) | Gated only if the rule is in `check-rules.json` (2 of 28). Otherwise it appears only in the JSON artifact | Validate the structured reason (6.7). The annotation links the card section for the pattern, so the approver sees its policy. At enablement, the rule is proposed for `check-rules.json`, and ARM decides per rule.                                                                                                                                                                                                                                              |
| Existing suppression on a declaration that an API version added by this PR contains (G4)    | Not reported; classified "unchanged"                                                                      | New **inherited** category (detection below). Each finding is annotated with the card's inheritance policy. It requires approval only when that policy is `re-justify`, for example `no-unsafe-patch-body-properties`, where new non-patchable properties hide under an old suppression, and only after its own promotion criterion (6.7) is met. Otherwise it is informational. Documentation-only edits (D3) are never inherited findings. This implements D1. |
| Retrofit: reason change that only inserts a tag                                             | Reported as "changed"; gated if the rule is listed                                                        | New **retagged** category, exempt from approval only when a mechanical check passes: the new reason equals `<Kind> [<ID>]: ` followed by the old reason, verbatim after whitespace normalization; the kind matches any kind the old reason already stated (`Back compat:` must stay `Back compat`); and the pattern agrees with the classifier. Any other text change, including correcting a misleading reason, stays "changed" and goes through normal review. |

**Detecting inherited suppressions.** Today the analyzer parses each file on its own and never compiles ([extract.ts#L104-L114](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/extract.ts#L104-L114)). Knowing which API versions contain a declaration needs the compiler's semantic model, so this category adds a compile step.

_Definition._ A suppression is **inherited into version V** when it existed at the merge base and its target declaration is present in V's versioning snapshot: the same per-version view the ARM OpenAPI emitter builds before writing V's document. Presence in the snapshot, not in the emitted JSON, is the definition, because emitter options such as omitting unreachable types do not change which declarations belong to the version. The steps below implement this definition; they do not reimplement versioning.

1. **Version signal, without compiling.** Detection itself is source-based (steps 4–6). The signal is an independent cross-check that drives the unknown policy and SC7.
   - In CI, TypeSpec Validation runs in check mode (`tsv --changed`; [typespec-validation.yaml#L33](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/workflows/typespec-validation.yaml#L33), [index.ts#L265-L266](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/index.ts#L265-L266)). It fails with `generated-files-changed` when compiling would change committed files ([compile.ts#L216-L226](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/rules/compile.ts#L216-L226)). A mergeable PR that adds a version therefore commits that version's generated document: either a new file, or a change to an older preview document that was kept after being superseded, which the check allows ([compile.ts#L158-L208](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/rules/compile.ts#L158-L208)).
   - The signal is the set of `(top spec folder, info.version)` pairs from TypeSpec-generated OpenAPI documents (`info.x-typespec-generated`) that the PR adds, plus changed documents whose `info.version` is not in the base compile's version set for that folder. When the base version set is unknown, every added or changed generated document counts.
   - The signal reads committed documents, not folders or output templates. A shared output parent such as `../{version-status}/{version}/` therefore cannot hide a new service document.
   - Every project under a signalled top spec folder is a candidate for that version.
   - The signal is _unavailable_ for a project that TypeSpec Validation does not check: one with a whole-tool suppression ([index.ts#L394-L403](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/index.ts#L394-L403)), or a `client.tsp`-only project compiled with `noEmit` ([compile.ts#L229-L238](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/rules/compile.ts#L229-L238)). Such a project is a candidate whenever the PR touches it, and the pilot counts these projects.
2. **Projects.**
   - A project is a candidate when it is in the check's `specPaths` ([analyze.ts#L354-L400](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L354-L400)), when step 1 signals it, or when it transitively imports a file the PR changes.
   - Imports are found at PR time by parsing (not compiling) the relative `import` statements of every `.tsp` file under `specification/` at the merge base, following the compiler's file and directory resolution. Package imports are ignored. This is a parse-only pass, like the analyzer's, so it is never stale.
   - A project that moved is mapped to its base path with the analyzer's rename mapping ([analyze.ts#L386-L390](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/analyze.ts#L386-L390)). It is skipped only when no base path exists. That map needs Git to detect the config rename, so an undetected move looks like a new project, and the analyzer reports all its suppressions as new. That is stricter than inherited: each one needs a structured reason (6.7). It is never silent.
3. **Compiles.** Each candidate is compiled at the merge base (at its base path) and at the head, with `noEmit`. The entrypoint is the one TypeSpec Validation uses: `main.tsp` when it exists, otherwise `client.tsp` ([compile.ts#L30-L31](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/rules/compile.ts#L30-L31), [#L229-L233](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-validation/src/rules/compile.ts#L229-L233)). Both compiles use the head checkout's installed packages.
4. **Services and snapshots.**
   - Services come from the compiler's `listServices` ([service.ts#L30](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/lib/service.ts#L30)). Each service's per-version snapshots come from `getVersioningMutators` ([mutator.ts#L54-L99](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/versioning/src/mutator.ts#L54-L99)), applied with `unsafe_mutateSubgraphWithNamespace`. This is the path the ARM OpenAPI emitter takes ([emit.ts#L162-L169](https://github.com/Azure/typespec-azure/blob/d1bbfc2bcb0ace77b7924a786a55091a5ed75892/packages/typespec-autorest/src/emit.ts#L162-L169), [#L286-L296](https://github.com/Azure/typespec-azure/blob/d1bbfc2bcb0ace77b7924a786a55091a5ed75892/packages/typespec-autorest/src/emit.ts#L286-L296)).
   - The versioning library resolves the `@versioned` binding to whatever enum it names, in any file, along with dependency versions. A package bump that adds an `Azure.Core` or `Azure.ResourceManager` library version therefore never appears as a new service version.
5. **Matching services across revisions.** Services are matched by fully qualified namespace name. If exactly one service on each side of a project is unmatched, they are paired as a rename, and the old name is substituted for the new one when declarations are matched in step 8. Any other unmatched service yields `unknown (service-match)`.
6. **Added versions.** Per matched service, the added versions are the head snapshot `version.value` set minus the base set.
   - `value` is the member's explicit value, or its name when no value is set ([types.ts#L8-L19](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/versioning/src/types.ts#L8-L19)).
   - Renaming or reordering members whose value is unchanged adds nothing.
   - Changing a value, including renaming a member that has no explicit value, counts as one removal and one addition.
7. **Membership.** For each added version, the check traverses the mutated service namespace with the compiler's unscoped `navigateType` ([semantic-walker.ts#L79](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/semantic-walker.ts#L79)). It does not use `navigateTypesInNamespace`, which prunes types outside the namespace ([#L97-L130](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/semantic-walker.ts#L97-L130)), so models imported from shared namespaces and referenced by the service are reached. Uninstantiated template declarations are skipped, which is the default ([#L35](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/semantic-walker.ts#L35), [#L53](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/semantic-walker.ts#L53)).
   - It collects the source syntax `node` of every type it reaches. For model properties, it also collects the nodes along the `sourceProperty` chain, covering spread and `model is` copies. Template instances carry their declaration's node.
   - The compiler attaches each `#suppress` to the statement it precedes ([suppressions.ts#L96-L118](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/ast/suppressions.ts#L96-L118)). A directive is in V when its target node is in the collected set.
   - Augment decorator statements, as in `client.tsp`, get no suppression scope of their own ([#L120-L148](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/ast/suppressions.ts#L120-L148)). For those, the augmented target type's node serves only as a _membership proxy_.
   - Directives in any source file of the program count, including imported files outside the project folder; package files do not.
   - The fixtures below verify the assumptions this relies on: snapshot types keep their source `node`, and spread copies and operation parameters are reached.
8. **Which directives existed at base.** This is decided by the check's own semantic matching, not by the analyzer's anchors, which can collide for augment statements and change under a namespace rename.
   - A head directive existed at base when the base program has a directive with the same rule, in the same file (after the rename mapping), whose target resolves to the same declaration: the same fully qualified name, after substituting any paired service rename.
   - For augment statements, the key is the decorator name plus the augmented target's fully qualified name. Positions are used only to locate the finding.
   - Changed and retagged directives are included. A retagged suppression can be exempt from reason approval and still be inherited, and one approval covers all findings for a directive.
9. **Project-level disables.**
   - The rules disabled in each project's effective linter configuration are computed per revision with the compiler.
   - Each disable is attributed to its source by resolving each `extends` entry and the `disable` list separately. The source is the file and line of the disable that takes effect: a `tspconfig.yaml` line, a `file:` ruleset's path and line, or a package ruleset's package and name. The compiler supports all three ([linter.ts#L175-L213](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/linter.ts#L175-L213)).
   - A rule disabled at both revisions, and enabled by the specs ruleset, is reported once per added version as "inherited (project-wide)", together with its source.

| Condition                                                                                  | Result recorded in `findings`                                         | Effect                                     |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------- | ------------------------------------------ |
| Head does not compile                                                                      | `unknown (head-compile)`                                              | `TypeSpec Validation` already fails the PR |
| Base does not compile with the head's packages, for example after a breaking package bump  | `unknown (base-compile)`                                              | Unknown policy                             |
| Services cannot be matched (step 5)                                                        | `unknown (service-match)`                                             | Unknown policy                             |
| Mutation or walk throws for a version                                                      | `unknown (snapshot)` for that service and version                     | Unknown policy                             |
| A signalled version that no candidate reports as added, or an added version with no signal | `unknown (signal-mismatch)` for that version; a detection miss in SC7 | Unknown policy                             |
| Inherited step exceeds its 10-minute per-project budget                                    | `unknown (timeout)`                                                   | Unknown policy                             |
| No service is versioned                                                                    | No inherited findings                                                 | None                                       |
| A suppressed rule has no card                                                              | Listed as "no card" and counted in K1                                 | None                                       |

**Unknown policy.**

- Before the inherited category is promoted (6.7), unknown results never block. They appear in the summary, in the `findings` array and in SC7. The ARM reviewer records "inherited-suppression coverage incomplete" and runs the version-membership tool locally if it can (6.3).
- After promotion, an unknown result for a signalled version, or for a project whose signal is unavailable, needs `typespec-suppressions-approved` with the approver's disposition in the review comment. Other unknown results stay informational.
- The signal comes from committed files that a passing TypeSpec Validation guarantees. Breaking the compile therefore cannot hide a version addition, and PRs that add no version are never blocked by a tool failure.

**Detection fixtures.** These run in the tool's own tests before warning mode starts. Each is a minimal project; the expected result is shown.

| Fixture                                                                                                                              | Expected                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Version added to an enum named `ApiVersion`, declared in a separate imported file                                                    | Findings for every suppressed declaration in the new version                         |
| Same, but the PR changes only a shared file imported by a project outside `specPaths`                                                | Project selected through the import parse; same findings                             |
| Two projects emitting into a shared `../{version-status}/{version}/` parent; one adds its first document in an existing folder       | Signalled and detected for that project                                              |
| Two versions added, only one detectable                                                                                              | One version detected; the other `unknown (signal-mismatch)`                          |
| Enum member renamed, value unchanged; members reordered                                                                              | None                                                                                 |
| Enum member with no explicit value renamed                                                                                           | One removal and one addition                                                         |
| Preview value replaced with a new value                                                                                              | Findings for the new value only                                                      |
| Suppressed declaration in a nested namespace, `@added` in an earlier version                                                         | Finding                                                                              |
| Suppressed declaration `@removed` before the new version; property whose model is removed                                            | None                                                                                 |
| Two services in one project, version added to only one                                                                               | Findings only for that service                                                       |
| Service namespace renamed while a version is added                                                                                   | Paired; existing directives matched, so findings are inherited, not new              |
| Project moved to a new folder while a version is added                                                                               | Base path mapped; findings are inherited, not new                                    |
| Suppressed property spread into a model present only in the new version; suppressed operation parameter                              | Finding                                                                              |
| Suppressed template declaration with an instance in the new version, and one with no instance                                        | Finding for the first only                                                           |
| `@azure-tools/typespec-azure-core` bumped to a version that adds a library version                                                   | None                                                                                 |
| Two same-rule `#suppress` directives on augment statements in `client.tsp` targeting different types, one present in the new version | One finding, matched by decorator and target                                         |
| Retagged suppression on a declaration in the new version                                                                             | Reported both as retagged and as inherited                                           |
| Suppressed model in a shared namespace imported from another folder, referenced by a new-version operation                           | Finding                                                                              |
| Previously superseded preview restored by changing its retained document                                                             | Signalled through the changed document; detected                                     |
| Rule disabled through an `extends` chain of a `file:` ruleset                                                                        | One project-wide finding per added version, with the ruleset file and line as source |
| Base made uncompilable, with and without a new generated document                                                                    | `unknown (base-compile)`; needs approval after promotion only with the document      |

**Wiring the approval signal.** The CLI gates and annotates from `checkedSuppressions` when it exists ([index.ts#L62-L96](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/eng/tools/typespec-suppressions/src/index.ts#L62-L96)). `Summarize Checks` applies `typespec-suppressions-review-required` from the same subset and requires `typespec-suppressions-approved` to merge ([labelling.ts#L1185-L1196](https://github.com/Azure/azure-rest-api-specs/blob/699b1cecd72ba8c3fb61586603b1225b0abfcb20/.github/workflows/src/summarize-checks/labelling.ts#L1185-L1196)). So:

- Blocking findings from the new categories are added to `checkedSuppressions.requiresApproval`. Warning-mode findings go only to the annotations, the summary and a new `findings` array in the JSON report.
- The "TypeSpec suppressions requiring review" comment lists each category separately.
- The report records a digest of the blocking findings. If the digest changes after approval, `Summarize Checks` removes the approval label. Today's code does not do this; it is a proposed change for EngSys.

**Nightly (not blocking):** rotating gate runs and the post-enablement mining from 6.5. A regression beyond the confidence interval opens an issue.

### 6.7 Structured suppression reasons

#### Syntax

`#suppress "<rule>" "<Kind> [<PATTERN-ID>]: <justification>"`

- **Kind:** from a closed list shared by all cards: `Back compat`, `SDK-only`, `False positive`, `By design`, `Tracked #<issue>`. Each card pattern declares which kinds it allows; for example `MER-SDK-ONLY` allows only `SDK-only`.
- **Pattern:** an id from that rule's card.
- **Justification:** at least 20 characters, and not identical to the card's template text.

Example:

```tsp
#suppress "@azure-tools/typespec-azure-resource-manager/missing-error-response" "SDK-only [MER-SDK-ONLY]: client.tsp override that renames the list operation for .NET; no REST effect"
```

Why structure helps: pattern ids connect a suppression to its card, its tests and the metrics (SC3, K2). Today 10,043 of the 10,065 suppressions for the 28 rules start with the same `Back compat:` text (section 2.4). That text tells neither an agent nor an approver which pattern applies, or whether the reason is true. The compiler does not even require a reason: `parseDirective` defaults a missing message to the empty string ([directives.ts#L4-L13](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/directives.ts#L4-L13)).

#### What "required" means, and how it is enforced

"Required" is a CI outcome. It applies only to _new or changed_ suppressions of rules that have a card; existing suppressions are never failed for their format.

| Level       | Who enforces                                                                                           | Effect of a missing or bad reason                                                                                                                        | When                                                |
| ----------- | ------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| 1. Guided   | Authoring skill (writes reasons from the card template); ARM reviewer (asks for them, citing the card) | Agent output or review comment only                                                                                                                      | Pilot onward                                        |
| 2. Warned   | `TypeSpec Suppressions` check                                                                          | Inline `::warning` annotation, a summary entry and a `findings` record; the check result is unchanged                                                    | Pilot onward, for every rule with a card            |
| 3. Required | `TypeSpec Suppressions` check                                                                          | The finding joins `checkedSuppressions`; `Summarize Checks` requires `typespec-suppressions-approved`. It is cleared by fixing the reason or by approval | Per rule, once the promotion criterion below is met |

What the check validates, from cheapest to most specific:

1. **Syntax:** the kind is in the closed list, and the justification has the minimum length and is not the template text.
2. **The pattern exists** in that rule's card at the base commit, and allows that kind.
3. **The pattern agrees with the classifier** (6.5). For example, `[MER-SDK-ONLY]` on a declaration with a REST route fails.

Check 3 catches a tag that contradicts the declaration, which is the failure behind the SDK-only candidates for `missing-error-response` (306 by the file-kind proxy). It cannot catch a true tag with a false justification. That remains the job of the reviewer agent and the human approver, with the card to guide them.

**Promotion criterion (level 2 to level 3, per rule).**

- Every warning is recorded in the `findings` array with its rule, pattern, check that fired, and PR.
- ARM triage adjudicates a weekly sample of warnings as correct or false-flag.
- A rule is promoted when at least 30 of its warnings have been adjudicated and the Wilson 95% upper bound on the false-flag rate is below 10%. With 30 adjudicated and 0 false flags, the upper bound is 0.114; the minimum sample that clears 10% with no false flags is 35.
- Rules with too few warnings stay at level 2. Few warnings means the rule rarely matters, so this costs little.
- Inherited findings have their own criterion before a `re-justify` policy can block. Every detection fixture (6.6) passes. SC7 coverage is at least 98% over the pilot. The weekly audit (SC7) has reached at least 20 adjudicated inherited findings with precision of at least 0.9, and at least 20 audited inherited suppressions with recall of at least 0.9.

#### Retrofitting existing suppressions (selective)

Existing suppressions are not bulk-rewritten. The classifier proposes retrofit batches that meet either criterion:

- **High volume:** the patterns that together cover at least 80% of a rule's suppressions. For the 28 rules, that is mainly the `Back compat` patterns on legacy declarations.
- **Instructive:**
  - patterns used as held-out fixtures;
  - patterns where reviewers disagreed (6.5).

Retrofit PRs only insert tags, which the check verifies mechanically as "retagged" (6.6). Correcting a misleading reason, such as the SDK-only candidates above, changes the justification, so it goes through normal review in its own PR. A suppression the compiler reports as unused is removed rather than retagged; the compiler already tracks unused suppressions and has a code fix that removes them ([suppression-tracking.ts#L57-L74](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/suppression-tracking.ts#L57-L74), [#L243](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/suppression-tracking.ts#L243)). SC3 tracks retrofit progress.

#### Stretch goal: structure in the core suppression system

Today a `SuppressDirective` has `name`, `code` and a free-text `message`, plus the syntax `node` it inherits ([types.ts#L3186-L3203](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/types.ts#L3186-L3203)). The parser accepts any number of identifier or string-literal arguments ([parser.ts#L1772-L1816](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/parser.ts#L1772-L1816)), but `parseDirective` keeps only the first two ([directives.ts#L4-L13](https://github.com/microsoft/typespec/blob/87ec8bdee9d6f0d8902852c4868a8c178e832806/packages/compiler/src/core/directives.ts#L4-L13)). Structure exists only as the reason-string convention, plus the check proposed above. Options:

| Option                                                                                                                                                                                                                                                        | Pros                                                                                                                                                                                                                                                                              | Cons                                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **A. Convention plus the specs CI check (proposed above; not built yet)**                                                                                                                                                                                     | No upstream change; reuses `TypeSpec Suppressions`                                                                                                                                                                                                                                | Agents learn about a bad reason only from CI or review, not from `tsp compile`; every other consumer must re-parse the string; no editor support                                                                                                                           |
| **B. Rules declare suppression kinds and patterns (recommended stretch).** `createRule` gains an optional list of allowed kinds and patterns. The linter validates `#suppress` reasons for that rule and emits a warning such as `invalid-suppression-reason` | The warning appears in `tsp compile` output, which the authoring agent already reads in its fix loop. One implementation serves all repos. The guide's pattern ids become part of the rule definition. Editor completions for pattern ids would be follow-up language-server work | Needs upstream design and review; patterns ship only with a package release, so playbook-only patterns still need A                                                                                                                                                        |
| **C. Structured directive arguments**, for example a third argument holding the pattern                                                                                                                                                                       | Machine-readable without string parsing                                                                                                                                                                                                                                           | Needs new syntax (`pattern:…` does not parse today) or new positional meaning, plus formatter, language-server and `typespec-suppressions` changes                                                                                                                         |
| **D. Centralized `@@suppress` file** ([microsoft/typespec#11615](https://github.com/microsoft/typespec/issues/11615))                                                                                                                                         | Keeps legacy debt out of source                                                                                                                                                                                                                                                   | Closed as not planned. A core maintainer noted that suppression targets are syntax rather than types and have no reference syntax, and that inline suppressions were found clearer ([comment](https://github.com/microsoft/typespec/issues/11615#issuecomment-5452001304)) |

Recommendation: build A during the pilot, and propose B upstream once the pilot shows which kinds and patterns are stable. B keeps the inline model the core team prefers, and moves the check into the compile loop that agents already run.

## 7. Metrics

Targets are proposals for decision in section 9. "Pilot measures" means the pilot establishes the baseline. Each table puts the definition first and the baseline and target second.

### 7.1 Spec correctness

| Metric and definition (source)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             | Baseline → target                                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **SC1 New-code suppressions.** Suppressions of enabled rules, added by PRs other than enablement PRs, on declarations that are new or that newly appear in a version. (Suppressions report joined with a compiler pass over versions per declaration)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Not measured → 0 without ARM approval                                                                                                      |
| **SC2 Version inheritance.** API versions added where a back-compat suppression covers a declaration present in the new version. (Same compiler pass)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | Not measured; 179 services exposed → every instance reviewed                                                                               |
| **SC3 Reason quality.** Share of suppressions of enabled rules whose reason carries a valid pattern id that agrees with the classifier. Reported for two populations: the rollout cohort (the 28 explicitly enabled rules) and the effective ruleset (every rule the specs ruleset enables, including upstream rules). (Corpus scan)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Cohort: 0% of 10,065; effective: pilot measures → 100% of new suppressions                                                                 |
| **SC4 Legacy debt.** Suppressions per enabled rule, for the same two populations. (Weekly corpus scan)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Cohort: 10,065; effective: pilot measures → not increasing outside enablement                                                              |
| **SC5 Lint-caused CI failures.** Share of spec PRs whose `TypeSpec Validation` check fails because of a linter diagnostic, by rule, and commits until the check is green. (Check logs)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Not measured → falling quarter over quarter                                                                                                |
| **SC6 Published contract change.** Share of spec PRs that change a published version's checked-in OpenAPI JSON outside the documentation allowlist (6.4) without a breaking-change approval label. This is measured per PR and not attributed to lint fixes; attribution comes from the evaluations, where the fix is known. (Normalized OpenAPI diff against the merge base)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Not measured → 0                                                                                                                           |
| **SC7 Inheritance detection.** _Coverage:_ units are counted separately. Each service and version that is signalled (6.6, step 1) or detected is one unit. Each touched project whose signal is unavailable is one unit, counted as covered when its base and head comparison completed, including when nothing was added. A service and version unit is covered when its result is known and the signal and the detection agree. Misses and unknowns are broken down by reason. _Audit:_ each week ARM triage samples 5 signalled PRs, including some with zero findings, and 5 unsignalled PRs that change `.tsp` files. Working from source, without the tool, triage decides which suppressions existed at base on declarations present in each added version (by the 6.6 definition). This gives recall and precision for inherited findings, plus the signal's false-negative rate. _Cost:_ p95 wall time the inherited step adds per project. (`findings` records, written for every candidate project, including zero-finding and unknown results) | Not measured → coverage at least 98%; audited recall and precision at least 0.9; no signal false negatives; p95 added time under 5 minutes |

### 7.2 Knowledge coverage and freshness

| Metric and definition (source)                                                                                                                                                                                           | Baseline → target                                                       |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| **K1 Rule coverage.** Enabled rules that have a card, at least one authoring case and at least one reviewer case per pattern, for the rollout cohort and for the effective ruleset. (Generator and evaluation inventory) | Cohort: 0 of 28 → 28 of 28; effective: 0 → all; new rules at enablement |
| **K2 Pattern coverage.** Share of a rule's diagnostics and suppressions that the classifier assigns to a pattern. (Classifier)                                                                                           | 0% → at least 90% at enablement                                         |
| **K3 Capture lag.** Days from enablement to playbook entry, and releases from a playbook pattern to its promotion upstream. (Git history)                                                                                | Never captured → 0 days; at most 1 release                              |
| **K4 Knowledge-gap issues.** Open `rule-knowledge-gap` issues and the median time to close them. (Issues)                                                                                                                | n/a → tracked; median under 30 days                                     |

### 7.3 Agent effectiveness

| Metric and definition (source)                                                                                                                                                                                       | Baseline → target                                                     |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| **AE1 Fix rate.** Pass rate of authoring cases per pattern, with the full card. (Vally `results.jsonl`)                                                                                                              | Pilot measures → at least 18 of 20 per pattern                        |
| **AE2 Lift.** Full card minus no card, and full card minus guide only. (Card variants)                                                                                                                               | Pilot measures → positive wherever the no-card pass rate is below 0.9 |
| **AE3 Held-out gap.** Pass rate on doc-derived cases minus pass rate on held-out cases. (Vally)                                                                                                                      | Pilot measures → at most 15 points                                    |
| **AE4 Reviewer recall.** Share of expected findings matched by location, rule and pattern, reported separately for raw and critic-surviving findings. (Vally, expected-findings files)                               | No cases → at least 0.8 surviving                                     |
| **AE5 Reviewer specificity.** Share of true-negative cases with no finding for the rule. (Vally)                                                                                                                     | No cases → at least 0.9                                               |
| **AE6 Consultation.** Share of trials with a collected rule id in which the card was read. (Tool-call log; reported, not scored)                                                                                     | 0% (no cards) → at least 0.9                                          |
| **AE7 Production agreement.** For posted reviewer comments carrying a carded rule id, the share whose thread ends in an author change rather than a dismissal. (Reviewer comment telemetry markers and thread state) | Not measured → tracked; disagreements open knowledge-gap issues       |

### 7.4 Agent efficiency

| Metric and definition (source)                                                                                                                                                                                                                                   | Baseline → target                                              |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- |
| **EF1 Cost per trial and per success.** Per trial: the median turns, tool calls, tokens and wall time over all trials, failures included. Per success: the total of each across all trials divided by the number of passing trials. (Copilot SDK session events) | Not reported by any suite → no regression above 10% with cards |
| **EF2 Compile iterations.** Compile runs until the first clean `--warn-as-error` compile, with timeouts counted as failures. (Tool-call log)                                                                                                                     | Pilot measures → full-card variant lower than no-card          |
| **EF3 Context cost.** Bytes of cards read per trial. (Tool-call log)                                                                                                                                                                                             | 0 → median under 16 KB                                         |
| **EF4 Evaluation cost.** Agent-hours per rule per gate run and per night. (Pipeline)                                                                                                                                                                             | 0 → within the D4 budget                                       |

### 7.5 Tracking

- **Records.** Each run appends one record per trial with these fields: run id, date, agent, suite, case, pattern, rule, variant, model, skill commit, card commit, package version, outcome per grader, cards read, bytes read, turns, tool calls, tokens, duration, and pass/fail. A weekly corpus job appends SC1–SC6 and K1–K3.
- **Storage.** Raw `results.jsonl` files and session logs are kept as pipeline artifacts for 90 days. Weekly aggregates are appended to the tracking issue (D5), which keeps the history.
- **Reporting.** A weekly report goes to a pinned tracking issue, with one narrow table per category and links to per-rule detail. It flags any metric that regresses beyond its confidence interval.
- **Ownership.** The ARM team owns the report; EngSys owns the pipeline.

## 8. Rollout

1. **typespec-azure.**
   - Publish `src/rules/*.md`.
   - Add the level 1 harness.
   - Write agent guides for the two pilot rules.
2. **azure-rest-api-specs.**
   - Add the generator, cards, playbooks and a minimal classifier for the two pilot rules. Fixtures come from Appendix A items 4, 5, 9 and 10.
   - Publish the corpus-count script.
3. **Prove one end-to-end case per agent before anything else:**
   - authoring `fix-new`;
   - reviewer `plain-violation`, with the critic enabled, running in the real workflow;
   - pinned to the Vally version the suite already uses.
4. **Agent edits:** make the changes in section 6.3.
5. **Suppressions check, warning mode:** for the pilot rules, add structured-reason validation, the inherited and retagged categories, and the `findings` records (6.6, 6.7). The inherited category ships only after its detection fixtures (6.6) pass. From the first run, write a `findings` record with status, reason and timing for every candidate project, including zero-finding and unknown results. Start the weekly adjudication sample and the SC7 audit.
6. **Evaluations.**
   - Add the remaining cases for the pilot rules, with all three variants.
   - Wire a CI pipeline for smoke runs, gate runs and the nightly rotation.
   - Publish the first weekly report.
7. **Decision point.** Continue only if, for the pilot rules:
   - AE1 passes;
   - AE5 is at least 0.9;
   - AE2 is positive for at least one pattern;
   - EF1 is within budget.

   Otherwise, revise the card format or the loading points first.

8. **Scale.**
   - Backfill the other 26 rules, highest SC4 first.
   - Move structured reasons from level 2 (warned) to level 3 (required), rule by rule, using the criterion in 6.7. Make the enablement gate blocking.
   - Run the selective retrofit batches (6.7).
   - Update the `create-linter-rule` and enablement skills.
   - Promote the corpus tools from the shared branch.
9. **Stretch.** Propose rule-declared suppression kinds upstream to microsoft/typespec (option B in 6.7), using the kinds and patterns that proved stable in the pilot.

## 9. Decisions

D1–D5 record the plan owner's direction from review of the previous revision. D1, D2, D3 and D5 need ratification by the listed owner before the pilot. D4 is split: the pilot needs a temporary host, credentials and a spend cap at its start, and the production choice is made after the pilot. D6–D8 are open.

| Decision (owner)                                                                                                                                                                          | Status and direction                                                                                                                                                                                                                                                                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **D1.** Policy when a TypeSpec suppression covers a declaration present in a new API version (G4). (ARM API review)                                                                       | **Directed: build on `TypeSpec Suppressions`.** A new "inherited" report category annotates each inherited suppression with its card's policy. It requires approval through the existing label only when that policy is `re-justify` (6.6). Never recommend a change to the OpenAPI output of a published version without explicit authorization, except documentation-only edits allowed by D3. |
| **D2.** Suppression reason syntax, and retagging. (ARM API review)                                                                                                                        | **Directed:** required for new and changed suppressions, in three levels: guided, then warned, then a failing check (6.7). Existing suppressions are retagged selectively, choosing high-volume or instructive patterns. Proposing structured suppressions to the core compiler (option B in 6.7) is a stretch goal.                                                                             |
| **D3.** Whether documentation-only changes to the OpenAPI output of a published version are acceptable, for example removing a locale from a link (Appendix A, item 20). (ARM API review) | **Directed: allowed.** Graders and SC6 normalize documentation-only fields (6.4).                                                                                                                                                                                                                                                                                                                |
| **D4.** Evaluation budget, CI host (GitHub Actions or Azure DevOps), and model credentials. (EngSys and ARM)                                                                              | **Directed: production host and budget decided after the pilot.** Before the pilot starts: a temporary host, credentials, and a spend cap. Pilot cadence: smoke runs per PR, gate runs at enablement, nightly rotation; EF4 measures the cost.                                                                                                                                                   |
| **D5.** Where the metrics store and the immutable corpus reports live. (EngSys)                                                                                                           | **Directed:** pipeline artifacts plus a weekly tracking issue. Raw artifacts expire after 90 days. Each weekly comment on the issue appends that week's aggregate table, one row per metric and series, so the history outlives the artifacts. Open: durable storage for full corpus reports, which playbooks cite for longer than 90 days.                                                      |
| **D6.** Whether data-plane rules follow the same process. (Data-plane reviewers)                                                                                                          | Yes, after the ARM pilot.                                                                                                                                                                                                                                                                                                                                                                        |
| **D7.** Whether the website renders agent guides. (typespec-azure)                                                                                                                        | No. Exclude them from `tspd doc`.                                                                                                                                                                                                                                                                                                                                                                |
| **D8.** Whether Vally gains argument matching for `tool-calls`, or the harness parses session logs. (Vally maintainers)                                                                   | Add argument matching to Vally.                                                                                                                                                                                                                                                                                                                                                                  |

## 10. Rigor

### What went wrong in earlier drafts

- **Consumers were not traced.** The drafts said that skills "look up" knowledge, without reading how each agent actually loads it. Tracing shows four things:
  - The authoring skill picks its knowledge before editing (G1).
  - The reviewer and critic have no Azure SDK MCP tools (G2).
  - The reviewer reads instruction files from its local workspace, not from the PR (section 2.1).
  - The critic accepts only rules it can quote verbatim (section 2.1).

  Each of these invalidates a design that relies on retrieval or on adding text to skills.

- **Claims were not tied to examples.** "Enablement knowledge is lost" rested on counts of suppressions, not on specific facts and the agent mistakes they would cause.
- **Abstractions were left undefined.** "Overlay" and "same schema" were named but never specified, and the drafts had no worked example.
- **There were no metrics, baselines or statistics.**
- **Existing enforcement was named but not traced.** Revision 3 cited the `TypeSpec Suppressions` check as "the right hook" without reading what it compares or what it blocks on. Tracing it (G6) shows that it cannot see inherited suppressions, and that it blocks only for 2 of the 28 rules. Both facts change the design (6.6).
- **Semantics were reimplemented instead of reused.** Revision 4 detected inherited suppressions with a hand-built availability walk. A fact-check showed that `getAvailabilityMap` returns `undefined` for declarations in nested namespaces, so the walk would miss them. The design now reuses the per-version snapshots the OpenAPI emitter uses (6.6), adds a path-based signal that works without compiling, and lists fixtures for each assumption.
- **Policy words were left undefined.** "Required for new suppressions" did not say who enforces it, what happens on a violation, or when enforcement starts. Section 6.7 now gives each level an enforcer, an effect and an entry criterion.
- **The independent review graded the wrong thing.** It looked for design flaws, not whether each of your requirements was met with concrete, checkable content. This revision was reviewed against a rubric built from your requirements. That review still found problems, which are now fixed:
  - The reviewer would not have loaded a card for a violation that has no suppression.
  - The statistical gate was impossible to pass: 5 of 5 trials gives a Wilson lower bound of 0.57, not 0.6.
  - Some citations were attributed to the wrong part of the file they cite.
  - The corpus counts used loose matching.

### Process changes

1. **Requirements traceability.** Number every request and critique, and map each one to the section that satisfies it ([Appendix B](#appendix-b-requirements-traceability)).
2. **Consumer and prior-art trace first.**
   - Before designing a mechanism, record each consumer's triggers, tools, sources and trust rules, with line citations.
   - Do the same for every existing check or tool the design touches: what it compares, what it blocks on, how it is cleared, and what it outputs.
   - Walk each proposed mechanism through every workflow path, such as the fast path and full review, and validation with and without the MCP tool.
3. **Specificity test.** Every mechanism must name:
   - the file it changes;
   - the trigger that activates it;
   - the test that proves it works;
   - the metric that tracks it.

   Every claim needs a pinned link. Every count needs its method. Every policy word, such as "required", "gated" or "flagged", names who enforces it, what the effect is, and when it starts.

4. **Worked example.** Apply the design to one real rule from start to finish, with complete snippets that compile.
5. **Rubric review, then fact-check.** The reviewer grades each requirement as Met, Partial or Missing, re-derives at least 10 claims from source, and checks every statistical claim by computing it. Publish only when every requirement is Met.
6. **Measure before setting targets.**

### Information that would improve the prompt

- The decision this document must support, and who makes it.
- The agents in scope, by file path. "ARM review skill" covers both the `azure-api-review` skill and the `arm-api-reviewer` agent and critic.
- The sections required: for example metrics with baselines, worked examples, costs, and a pilot.
- Constraints: evaluation budget, CI host, and acceptable gate strictness.
- Prior work to build on, for example `TypeSpec Suppressions`, Vally, and `agentic-doc-refinement`.

## Appendix A: knowledge lost from the nine December enablements

Legend:

- **Doc:** in the human rule doc.
- **Agents:** in any in-scope skill, agent or instruction file.
- **Values:** Y means stated; P means only the general principle; N means absent.

| Knowledge (rule: fact, source)                                                                                                                                                                                                                                                                                                                                                                          | Doc | Agents |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --- | ------ |
| 1. `no-unsafe-patch-body-properties`: 1,006 of 1,016 suppressions are on legacy PATCH bodies in 119 services, and they carry forward to new versions. [#49034](https://github.com/Azure/azure-rest-api-specs/pull/49034/files)                                                                                                                                                                          | N   | P      |
| 2. `no-unsafe-patch-body-properties`: read-only and create-only fields are filtered out before the check; whether ARM requires them is still open; 46 read-only keys next to `$ref` are unresolved. [report L70-80](https://github.com/msyyc/typespec-azure/blob/evidence/pr5294-patch-body-migration/migration-evidence/tasks/pr5294/migration.md?plain=1#L70-L80)                                     | N   | N      |
| 3. `no-unsafe-patch-body-properties`: one diagnostic per property (1,422, against 981 in Swagger); a diagnostic per model was proposed. [r4958119025](https://github.com/Azure/azure-rest-api-specs/pull/49034#discussion_r4958119025)                                                                                                                                                                  | N   | N      |
| 4. `list-response-envelope`: a suppression on a shared list model silences all of its operations; suppress per operation. [r4971963179](https://github.com/Azure/azure-rest-api-specs/pull/48837#discussion_r4971963179)                                                                                                                                                                                | N   | N      |
| 5. `list-response-envelope`: Compute `InstanceView` GETs are flagged as lists by mistake. [report L78-82](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/list-response-envelope-5940/migration-evidence/tasks/list-response-envelope-5940/migration.md?plain=1#L78-L82)                                                                                                       | N   | N      |
| 6. `list-response-envelope`: Swagger ignored an inherited `nextLink`, producing 28 false positives that only Swagger reported. [report L68-73](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/list-response-envelope-5940/migration-evidence/tasks/list-response-envelope-5940/migration.md?plain=1#L68-L73)                                                                  | Y   | N      |
| 7. `list-response-envelope`: Swagger accepted `nextLinkName: null` and lists with only `value`; TypeSpec requires `@nextLink`. [report L56-59](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/list-response-envelope-5940/migration-evidence/tasks/list-response-envelope-5940/migration.md?plain=1#L56-L59)                                                                  | P   | P      |
| 8. `list-response-envelope`: TypeSpec also checks `@list` POST operations and operations not named `_List`. [report L83-86](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/list-response-envelope-5940/migration-evidence/tasks/list-response-envelope-5940/migration.md?plain=1#L83-L86)                                                                                     | Y   | N      |
| 9. `missing-error-response`: 308 of 486 suppressions are in SDK-only files (`client.tsp`, `back-compatible.tsp`; a file-kind proxy that awaits semantic classification); 306 of those use a misleading reason. [report L44](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L44) | N   | N      |
| 10. `missing-error-response`: a status-specific or ranged `@error` is not the fallback. [report L29](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L29)                                                                                                                        | P   | P      |
| 11. `missing-error-response`: the Spectral check `MissingDefaultResponse` never fired, yet the coverage map lists R4010 as covered. [report L42](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/default-response-6015-6017/migration-evidence/default-response-6015-6017/migration.md?plain=1#L42)                                                                            | N   | N      |
| 12. `require-error-decorator`: reasons must name the preserved status code and model; the PR merged with generic reasons over blocking comments. [r4956935423](https://github.com/Azure/azure-rest-api-specs/pull/48833#discussion_r4956935423)                                                                                                                                                         | N   | P      |
| 13. `require-error-decorator`: fires only in TypeSpec on `client.tsp` and C#-only operations, and on GET/404 under `x-ms-paths`; only HEAD/404 is exempt. [report L77-83](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/missing-xms-error-response-6014/migration-evidence/tasks/missing-xms-error-response-6014/migration.md?plain=1#L77-L83)                               | P   | N      |
| 14. `use-standard-resource-path`: paths it cannot resolve and `@action` operations are not checked; a sample found 0 violations, but enablement needed 144 suppressions. [report L36](https://github.com/Azure/typespec-azure/blob/migration-evidence/resource-path-validation/migration-evidence/tasks/resource-path-validation/migration.md?plain=1#L36)                                              | N   | N      |
| 15. `use-standard-resource-path`: 98 of 102 Swagger findings were false positives about provider-name casing. [report L31-38](https://github.com/Azure/typespec-azure/blob/migration-evidence/resource-path-validation/migration-evidence/tasks/resource-path-validation/migration.md?plain=1#L31-L38)                                                                                                  | P   | N      |
| 16. `resource-envelope-schema`: Microsoft.Network publishes a mutable `id` (93 suppressions), and the sample excluded Network. [r4956939377](https://github.com/Azure/azure-rest-api-specs/pull/49028#discussion_r4956939377)                                                                                                                                                                           | P   | N      |
| 17. `resource-envelope-schema`: all 74 Swagger `RequiredPropertiesMissingInResourceModel` findings were false positives. [report L13-28](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/resource-properties-validation-6164/migration-evidence/tasks/resource-properties-validation-6164/migration.md?plain=1#L13-L28)                                                        | N   | N      |
| 18. `no-localized-doc-links`: the Swagger rule `docLinkLocale` found nothing in 16,237 documents, despite 1,666 localized descriptions. [report L14-37](https://github.com/MaryGao/typespec-azure-paging/blob/migration-evidence/doc-link-locale-6054/migration-evidence/tasks/docLinkLocale/migration.md?plain=1#L14-L37)                                                                              | N   | N      |
| 19. `no-localized-doc-links`: it matches only `docs.microsoft.com/xx-xx/azure/` and misses `learn.microsoft.com/en-us`. [rule L12](https://github.com/Azure/typespec-azure/blob/b226c2e682e94aff877628c2ac99251c9aa8a5c0/packages/typespec-azure-core/src/rules/no-localized-doc-links.ts#L12)                                                                                                          | P   | N      |
| 20. `no-localized-doc-links`: 51 documentation-only fixes were suppressed "to avoid emitted OpenAPI diffs", which conflicts with the rule doc. [#49029](https://github.com/Azure/azure-rest-api-specs/pull/49029/files)                                                                                                                                                                                 | N   | N      |
| 21. `no-get-lro`: detects only the `Legacy.markAsLro` marker; raw extensions pass. [report L51-71](https://github.com/msyyc/typespec-azure/blob/evidence/get-operation-must-not-be-long-running/migration-evidence/tasks/get-operation-lro-1/migration.md?plain=1#L51-L71)                                                                                                                              | Y   | N      |
| 22. `private-link-resource-schema`: four legacy shapes are legitimate (AKS, Automation, DPS, IoTHub). [#49027](https://github.com/Azure/azure-rest-api-specs/pull/49027/files)                                                                                                                                                                                                                          | N   | P      |
| 23. `private-link-resource-schema`: single-item `/privateLinkResources/{name}` paths, and 10 GETs outside standard resource ownership, are not checked. [report L49-56](https://github.com/MaryGao/lint-migration-skills/blob/main/migration-evidence/tasks/private-link-resource-schema-6354/migration.md?plain=1#L49-L56)                                                                             | P   | N      |
| 24. All rules: corpus reports skip projects that contain only client customizations, yet 312 of the 2,324 suppressions are in `client.tsp` or `back-compatible.tsp`. [Report_20261106 L21-29](https://github.com/markcowl/azure-rest-api-specs/blob/59e16c42bb15e830d4c7cffc126a2ef2beae0b81/documentation/typespec-arm-resource-data/Report_20261106/README.md?plain=1#L21-L29)                        | n/a | N      |

## Appendix B: requirements traceability

| Requirement                                                                                                          | Where addressed                                                                                                                   |
| -------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| Evaluate the proposal with evidence                                                                                  | [Section 3](#3-evaluation-of-the-original-proposal)                                                                               |
| Alternatives with evidence-based pros and cons                                                                       | [Section 4](#4-alternatives)                                                                                                      |
| A recommendation                                                                                                     | [Section 5](#5-recommendation)                                                                                                    |
| Automate and enforce knowledge creation and validation as part of rule creation                                      | Sections [6.4](#64-evaluation-proving-agents-apply-the-knowledge) and [6.6](#66-enforcement)                                      |
| Capture knowledge learned during enablement and later fixes                                                          | [Section 6.5](#65-capturing-knowledge-from-enablement-and-corpus-analysis)                                                        |
| Keep shared-branch prompts, skills and analysis                                                                      | Section 6.5 (the shared-branch rule and corpus analysis)                                                                          |
| Human and AI documents, as both knowledge and evaluation sources                                                     | Sections [6.1](#61-the-documents) and 6.2 (the human doc's examples are compiled), and 6.4 (the `human-doc` case)                 |
| How the authoring skill and ARM review agents pick up the knowledge                                                  | Sections [2.1](#21-how-each-agent-gets-knowledge-today) and [6.3](#63-how-each-agent-loads-the-card)                              |
| How to evaluate whether agents apply the knowledge                                                                   | Section 6.4, levels 3 and 4                                                                                                       |
| Specific examples of missed knowledge                                                                                | [Section 2.3](#23-what-knowledge-is-lost-specific-examples) and Appendix A                                                        |
| Define the overlay: contents, use, and evaluation of its effect                                                      | Section 6.1 (spec playbook, worked example); 6.3 (loading); 6.4 (playbook lift from guide-only against full card; held-out cases) |
| Quantified metrics: definition, measurement and tracking                                                             | [Section 7](#7-metrics) and section 2.4                                                                                           |
| Replace "same schema" with real differences and examples                                                             | Sections 6.1 and [6.2](#62-what-the-documents-actually-share)                                                                     |
| Rigor, open questions, and what the prompt should include                                                            | Sections [9](#9-decisions) and [10](#10-rigor)                                                                                    |
| Account for the existing `TypeSpec Suppressions` check (D1 feedback)                                                 | G4 and G6 in [section 2.1](#21-how-each-agent-gets-knowledge-today); [section 6.6](#66-enforcement)                               |
| Define "required" for structured reasons and how it is enforced; selective retrofit; core stretch goal (D2 feedback) | [Section 6.7](#67-structured-suppression-reasons)                                                                                 |
