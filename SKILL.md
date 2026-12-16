---
name: tailor-coderabbit-config
description: Tailor, validate, and calibrate a repository's CodeRabbit YAML or TypeScript configuration from codebase evidence and real review feedback. Use when creating, auditing, optimizing, or iterating CodeRabbit configuration, path instructions, path filters, code guidelines, review tools, auto-review behavior, inheritance, or pre-merge checks for a specific repository.
---

# Tailor CodeRabbit Config

Build a calibration, not a preset. Start with the smallest configuration justified by this repository, then tune it from actual CodeRabbit behavior.

## Select the branch

- **Bootstrap**: Create a configuration only after checking all supported formats and effective inherited policy. Preserve an existing format rather than masking or migrating it.
- **Audit**: Check an existing file against the repository and current schema without changing it unless asked.
- **Tune**: Change an existing file to address observed misses, noise, or workflow friction.
- **Operate**: Inspect resolved configuration or run a review after the config is ready and the user authorized live PR interaction.

For every branch, read [mechanism-selection.md](references/mechanism-selection.md) before drafting.

**Keep CodeRabbit Verify policy separate from review settings and environment setup.** The current [V2](https://docs.coderabbit.ai/reference/configuration#verify) and [V3](https://docs.coderabbit.ai/reference/configuration-v3#verify) references document top-level `verify` policy for run eligibility, PR triggers, and test instructions. Preserve it during routine review tuning; do not add or change it to enable testing or automation without separate authorization. A schema-valid policy does not enroll a repository, publish an environment, or grant billing allowance.

For an already authorized Verify environment, its setup and startup **environment fields** can invoke reviewed repository-relative scripts (for example, `bash -e .coderabbit/verify/setup.sh` and `bash -e .coderabbit/verify/startup.sh`). Do not put these command fields under root `verify`. Setup runs when a snapshot is built and must leave the checkout unchanged; startup runs for the code under test and can change in a PR. Treat that path and its dependencies as untrusted code and keep secrets out of untrusted runs. Do not enroll, publish, or start a Verify run as part of routine review-config maintenance. See the [official setup guide](https://docs.coderabbit.ai/verify/setup#keep-setup-and-startup-scripts-in-your-repository).

## 1. Establish authority and ground truth

1. Read the repository's applicable agent instructions and development contract.
2. Inspect version-control status before editing. Preserve unrelated work.
3. Verify the active default branch, then locate `.coderabbit.yaml`, `.coderabbit.yml`, `.coderabbit.config.ts`, central configuration clues, CodeRabbit comments/checks, and ownership. For local CLI reviews, inspect any explicitly supplied `--config` files first. Only when none are supplied, inspect the dotted and undotted YAML aliases using the documented first-found order. For hosted reviews with multiple YAML candidates, verify the effective source before choosing a file; do not assume CLI ordering applies. YAML takes precedence over TypeScript; never bootstrap YAML over an existing dynamic configuration. See the format rules in the reference.
4. Fetch the live schema for the effective configuration version rather than trusting remembered fields or copied examples. V2 is the default for YAML. Use the [V3 authoring schema](https://docs.coderabbit.ai/schema/schema.v3.json) for an existing root configuration that opts into V3 for hosted GitHub Cloud reviews on CodeRabbit Cloud. Use the numeric `version: 3` in root YAML or the exported TypeScript configuration; a schema directive alone does not select V3. The organization’s web settings editor has separate enrollment. Do not migrate as part of routine tuning. For V2:

```bash
curl -L -sS -o /tmp/coderabbit-schema.v2.json \
  https://coderabbit.ai/integrations/schema.v2.json
```

5. When a PR exists, inspect existing CodeRabbit reviews and configuration comments read-only. Post `@coderabbitai configuration` only when live PR interaction is in scope. On a third-party repository, require explicit permission before any CodeRabbit trigger.
6. Treat resolved configuration as runtime truth. For a read-only repository baseline, prefer the existing authorized [settings export](references/mechanism-selection.md#repository-settings-export) when supported; it is not evidence that a specific PR used those settings. Account for UI/central policy, inheritance, global overrides and TypeScript context. For GitHub Cloud YAML, inspect the separately configured repository source: Auto may read the PR branch; Default branch reads the latest default-branch YAML unless an enabled trusted-PR override applies; Custom reads the named branch and ignores PR edits. A missing or invalid selected source can fall back to Auto. Verify source mode, branch, file and commit in Review info and resolved values with `@coderabbitai configuration`; do not change the UI source without authorization. A default-branch merge alone does not prove propagation to existing PRs.

Completion criterion: the active repository, applicable instructions, current config sources, ownership, and live schema are known, or each unavailable item is explicitly reported.

## 2. Build the review map

Inspect enough code and configuration to account for every material subsystem. Use repository-native structural search for definitions and dependencies, and exact search for config and literal paths.

Record:

- languages, frameworks, package managers, and workspace boundaries;
- runtime entry points, public APIs, protocols, persistence, migrations, and generated code;
- trust boundaries such as authentication, authorization, secrets, payments, and external input;
- test layout, CI gates, linters, formatters, security scanners, and their config files;
- repository instructions such as `AGENTS.md`, `CLAUDE.md`, Copilot instructions, and coding standards;
- release-note, documentation, and PR-title conventions;
- bot PRs, draft workflow, target branches, and expected review cadence;
- historical CodeRabbit comments, especially repeated misses and false positives.

Do not infer a convention from one file when repository-level enforcement or representative examples are available.

Completion criterion: every material subsystem and changed-file family has an owner, an existing enforcement path, or an identified review gap.

## 3. Create the evidence ledger

Before changing configuration, produce a compact evidence ledger in the requested report or PR description (or chat when appropriate):

| Concern | Repository evidence | Existing enforcement | CodeRabbit mechanism | Decision |
|---|---|---|---|---|
| Example: SQL migrations | migration directory and runbook | CI syntax check only | custom check in warning mode | add |

Use CodeRabbit only for a real gap. Prefer the existing linter, CI test, or guideline document when it already enforces the concern reliably. Do not duplicate prose across global tone, `**/*` instructions, path instructions, and custom checks.

Completion criterion: every proposed non-default setting has repository evidence and one reason it belongs in CodeRabbit rather than existing enforcement.

## 4. Draft the minimum config

For V2 YAML, start with the schema directive below. For an existing, supported V3 file, use the V3 schema URL instead. The directive does not change the runtime version.

```yaml
# yaml-language-server: $schema=https://coderabbit.ai/integrations/schema.v2.json
```

Then apply these rules using the effective version's documented mechanisms. The YAML setting names below are V2; for V3, use the V3 reference for moved settings and the supported configuration directories for review instructions and custom checks.

1. Omit schema defaults unless the explicit value documents an intentional policy or protects against inherited settings.
2. Set `inheritance` only after resolving the actual organization or central-config behavior.
3. Use `path_filters` only for repository-specific generated, vendored, or irrelevant paths not already covered by CodeRabbit defaults. Confirm each glob against real paths.
4. Use `path_instructions` for concrete, path-scoped review gaps. State observable failure conditions and repository-specific context. Avoid generic `**/*` advice that restates normal code review.
5. Let CodeRabbit discover standard guideline files, including scoped Claude rules. Use `knowledge_base.code_guidelines.filePatterns` for additional authoritative documents; when they live outside the governed source tree, map `{ files, applyTo }` explicitly. Do not duplicate the same guidance in path instructions.
6. Configure a review tool only when the repository contains relevant files and any required tool config. Do not enable every available tool for completeness.
7. Docstring generation and the Docstring Coverage pre-merge check were retired; existing `docstrings` settings are ignored. Do not add or rely on them. Remove obsolete settings only when the cleanup is authorized and validated.
8. Use custom pre-merge checks for deterministic pass/fail repository invariants that CodeRabbit can inspect in its read-only sandbox. Start new checks in `warning`; promote to `error` only after calibration and only when request-changes behavior is understood.
9. Match `auto_review` to the repository's real PR workflow. Exact bot usernames, labels, draft policy, branch regexes, and commit cadence must come from evidence.
10. Keep `tone_instructions` about communication style. Put review criteria in the narrowest applicable mechanism.
11. Preserve useful existing settings unless evidence shows they are stale, duplicated, or harmful.

For TypeScript, preserve context-dependent author/branch policy and existing imports. Keep configuration evaluation pure; do not add remote includes, dependencies or cross-repository access without a concrete need and appropriate authorization.

Completion criterion: the config contains only evidence-backed settings, every glob is deliberate, and no instruction has a narrower or more deterministic home.

## 5. Validate mechanically and semantically

For YAML, set `config_path` to the effective file discovered above (respect the CLI discovery order when applicable), then validate that exact file without adding dependencies to the repository. This example uses V2; substitute the V3 authoring schema URL for an existing, supported V3 file:

```bash
uvx --from check-jsonschema==0.37.4 check-jsonschema \
  --schemafile https://coderabbit.ai/integrations/schema.v2.json \
  "${config_path:?Set config_path to the discovered effective YAML file}"
```

If `uvx` is unavailable, use the repository's existing JSON-Schema-capable YAML validator or the official CodeRabbit YAML validator. Report any weaker validation path.

For TypeScript, use the repository-supported compiler and existing SDK types when available, then validate the evaluated configuration against the current schema and relevant context cases. Do not feed TypeScript source to a YAML validator or treat type checking alone as runtime verification. Do not install the optional SDK into the repository solely for this skill.

Then audit semantics:

- the effective source matches the invocation: hosted repository configuration is at its root; local CLI configuration is explicitly supplied or selected from the review directory/repository root by the documented discovery order, with format precedence and imported fragments understood;
- every configured path, config file, username, label, and branch is verified;
- instructions agree with repository contracts and do not duplicate stronger enforcement;
- custom checks use information available in CodeRabbit's sandbox;
- blocking modes cannot surprise the repository's merge workflow;
- the diff contains no unrelated changes.

When live PR operation is authorized, request `@coderabbitai configuration` and compare the resolved result with intent. Do not treat local schema success as proof that inherited runtime behavior matches.

Completion criterion: syntax and live schema pass, semantic checks pass, and resolved runtime configuration is either verified or clearly marked unverified.

## 6. Run the calibration loop

For Tune or Operate work, inspect 3-5 reviewed PRs whose changed files, workflow, or review outcomes cover the configuration behavior being tuned, or every such review when only 1-2 exist. If no such reviews exist, remain at Baseline. Classify each relevant CodeRabbit result:

- **signal**: correct, novel, and actionable;
- **duplicate**: already enforced or already reported elsewhere;
- **false positive**: wrong because repository context was missing;
- **miss**: a repository invariant should have been caught;
- **workflow noise**: timing, scope, summaries, or repeated incremental reviews are the problem.

Change the smallest mechanism that addresses the repeated pattern:

- narrow or remove an instruction for false positives;
- remove duplication when CI or a linter is authoritative;
- add one scoped instruction or warning check for a miss;
- tune `auto_review` for workflow noise;
- prefer repository guideline files when the same rule should guide both coding agents and reviews.

Validate after every change. If the user authorized a live test, request a fresh review only when no equivalent review is already running for the current head. Keep unrelated PR state untouched. This skill does not grant merge authority; an explicitly authorized caller may merge its scoped configuration PR only after the real review and required checks are clean.

Before an authorized merge, record the reviewed head SHA and inspect both check runs and legacy commit statuses on that SHA, plus review outcomes and unresolved findings. Require the merge operation to atomically match that SHA to the current PR head and abort on mismatch; if the head changes, repeat validation and review for the new head. Success, skipped or neutral can represent no review, a quota limit or a review error. Confirm what was reviewed; never relax protection or claim approval from a status badge alone. See the reference for retry and completion semantics.

Completion criterion: every sampled repeated pattern is classified and addressed or explicitly accepted, the final config validates, and the maturity label below is honest.

## 7. Report maturity

Use one label:

- **Baseline**: repository-mapped and schema-valid, but not yet tested against representative CodeRabbit reviews.
- **Calibrated**: at least three reviews covering the configuration behavior being tuned, or every such review when only 1-2 exist, were triaged and every repeated config-driven pattern was handled.
- **Mature**: two subsequent review cycles across affected paths show no recurring config-driven false positives, and blocking checks have proven reliable in warning mode first.

Never call a one-pass configuration perfect. State what evidence would move it to the next label.

Finish with changed files, intentionally untouched areas, risks, validation commands/results, runtime verification status, and the maturity label. If editing left newly unused config or rule files, list them and ask before removal.

## Maintain the skill when requested

Compare relevant changes in the [official changelog](https://docs.coderabbit.ai/changelog), current configuration documentation and live schema with this skill. Update only guidance affected by verified changes; record source links and verification date in the PR, not daily no-op commits. Recheck examples and reference links. Do not enable a new product, paid scan, agentic fix or broader access merely because it was released.

For an authorized multi-repository run, discover active owned repositories from meaningful owner activity and ongoing work, not mirror/bot timestamps alone. Recheck the actual default branch and active ownership for each; do not create an inactive `main` or duplicate an existing tuning PR. Apply the same evidence, validation and merge gates separately to each repository. An unchanged, still-valid configuration is a successful no-op.
