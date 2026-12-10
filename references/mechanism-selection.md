# CodeRabbit mechanism selection

Read this before drafting or tuning CodeRabbit configuration. Fetch the current live schema during every run; this file contains selection rules, not a frozen field catalog.

## Source hierarchy

1. Resolved configuration from `@coderabbitai configuration`
2. Live authoring schema for the effective version: [V2](https://coderabbit.ai/integrations/schema.v2.json) by default; [V3](https://docs.coderabbit.ai/schema/schema.v3.json) for a root YAML or exported TypeScript configuration with numeric `version: 3` on hosted GitHub Cloud reviews in CodeRabbit Cloud.
3. Current official configuration reference: [V2](https://docs.coderabbit.ai/reference/configuration) or [V3](https://docs.coderabbit.ai/reference/configuration-v3), as applicable.
4. Repository contracts, code, CI, and review history
5. Official examples: <https://docs.coderabbit.ai/configuration/example>
6. Community configurations, including <https://github.com/coderabbitai/awesome-coderabbit>

Use examples to discover candidates only. Validate every copied key against the live schema and every copied policy against the target repository.

## Repository settings export

For GitHub Cloud, CodeRabbit CLI 0.9.8 or later can read the stored repository baseline when an existing authorized credential has the required repository and organization settings access. Use [the documented effective-config command](https://docs.coderabbit.ai/api/cli#export-effective-configuration):

```bash
coderabbit api repositories list --full-name owner/repo
coderabbit api repositories effective-config <repository-id>
```

Use the provider repository ID returned by the first command. Check the resolved settings and their layers. An unavailable result is not an empty configuration. Do not create credentials, change the plan, or start a review solely to obtain this baseline. Keep exported settings out of version control. The export does not identify the settings used for a past review or resolve uncommitted changes; use the PR review information and selected revision for that.

The separate [saved-instructions export](https://docs.coderabbit.ai/api/cli#export-saved-instructions) requires an Enterprise user API key and accepts up to 20 explicit repository-relative paths. Check the status, reasons, and snapshot time. Partial or unavailable output cannot prove guidance was absent, and the snapshot is not attached to a commit.

## Configuration formats

Inspect both YAML suffixes and `.coderabbit.config.ts` before choosing a format. Committed YAML wins over TypeScript; CLI discovery also checks undotted YAML names. Preserve the effective source and its conditions. Do not delete a file or migrate formats just to activate another one without authorization.

TypeScript supports context-driven configuration and shared fragments. Keep evaluation pure and preserve author gating. Its optional SDK supplies local types; use the repository's supported compiler rather than adding tooling by default. Verify evaluated output for relevant contexts as well as the source. `mergeConfig` concatenates arrays, unlike keyed inheritance merging, so repeated path rules can accumulate.

[Official TypeScript configuration and validation](https://docs.coderabbit.ai/configuration/typescript-configuration)

For hosted GitHub Cloud reviews in CodeRabbit Cloud, the repository file selects its own version: omit `version` or use numeric `2` for V2; use numeric `3` to opt into V3. This does not enroll the organization’s web settings editor or alter its saved settings. Central configuration files, other Git hosting platforms, and self-hosted CodeRabbit continue to use V2. Do not opt into V3 during routine tuning. An authorized migration must map moved keys and check replacement gates for any built-in title, description, or issue-assessment check that V3 disables. See the [official migration guide](https://docs.coderabbit.ai/configuration/guides/migrate-to-v3).

## Pin local calibration inputs

For a versioned local comparison, record the CLI version, exact base and tested commit, and configuration source separately. With CLI 0.9.9 or later, the base can be an unpushed local commit; use `coderabbit review --base-commit <sha>` when there is no suitable branch. This is a local selector, not a way to change hosted review scope. `--base <branch>` also writes the repository's `coderabbit.baseBranch` preference; do not use it as an incidental probe on someone else's checkout.

For `--committed`, automatically discovered settings come from the selected Git snapshot, but explicit `--config` files and the YAML `reviews.auto_review.base_branches` base-selection hint are read from disk. A dirty YAML edit can therefore affect the inferred base without being the config reviewed. Use a clean isolated checkout for exact-head comparisons, and do not change hosted `base_branches` just to select a local diff.

See the [official CLI comparison rules](https://docs.coderabbit.ai/cli#comparison-base) and [CLI 0.9.9 release notes](https://docs.coderabbit.ai/changelog#cli-v0-9-9). Keep paid review settings unchanged and verify hosted PR results separately.

## Review harness versus configuration version

The [December 7, 2026 review-harness release](https://docs.coderabbit.ai/changelog#v2-review-harness) is separate from the repository's V2 or V3 configuration format. Use the root configuration and the configuration reference to select the schema; do not infer it from the harness name. The new harness is usage-billed and existing seat-based reviews can remain on the existing harness. Keep plan, billing, and review-trigger settings unchanged during routine maintenance; do not use a paid review to validate a YAML or TypeScript change without separate authorization.

## Repository-scoped Markdown rules

Use [configuration directories](https://docs.coderabbit.ai/configuration/configuration-directory) when a review rule is easier to maintain next to its owning package. On CodeRabbit Cloud with GitHub Cloud, discovery is automatic; V2 users do not need a flag or a V3 migration. Keep review-trigger settings in the existing YAML, TypeScript, or UI source. Directory rules do not change source precedence and are loaded from the reviewed repository, not from central config. Check the revision allowed by the repository's source policy before expecting a PR to exercise a new rule.

- Put guidance in `.coderabbit/instructions/` and custom checks in `.coderabbit/pre-merge-checks/`. Use regular lowercase-extension Markdown files with YAML front matter, a stable `id`, and a nonempty body when enabled. Use scope-relative patterns, no absolute or parent paths, and check the documented front-matter fields and limits for each kind. Start custom checks in warning mode and respect plan limits.
- A directory under a package scopes its rules to that package. CodeRabbit chooses the nearest definition of the same kind and ID before testing path patterns: a narrower child rule can suppress the parent even for a path the child does not match. Use a distinct ID for additive guidance. Reject duplicate IDs of the same kind in one scope, even when filenames differ.
- In V2, inline rules and directory rules can both apply. Move one definition at a time, preserve its scope and behavior, and avoid leaving an active duplicate. A directory check must not reuse the display name of an active inline check. Do not migrate an otherwise working config just to use this mechanism.
- Validate every discovered file against the official directory rules separately from the settings schema. Test matching, excluded, sibling, and nested-override paths; verify the selected revision and actual review or check result before calling it calibrated.

## Guideline scope

Local guideline strings normally govern their containing directory and descendants. Use `{ files, applyTo }` when a document outside that tree governs specific source paths. Claude rules are auto-discovered with their `paths` scope; an explicit object mapping overrides that scope. Avoid repeating those documents in path instructions. Cross-repository sources require the platform's supported ownership/access boundary; do not assume access or add links merely for completeness.

Before adding instructions, check what CodeRabbit already reads as Agent Skills. A supported agent directory at the repository root (`.agents`, `.claude`, `.codex`, `.cursor`, `.gemini`, or `.github`) can contain `skills/<name>/SKILL.md`. CodeRabbit discovers those files automatically and can apply their guidance repository-wide, not just under the skill folder. Use the PR review summary to see which guideline files reached that review. Verify the effective source-path patterns under Knowledge Base → Code Guidelines in the CodeRabbit UI before duplicating or narrowing rules.

Do not assume a plain `skills/` publishing directory or a skill nested within a package is auto-discovered. When the content is authoritative for review, use an explicit `filePatterns` object with `{ files, applyTo }` for package-scoped guidance; avoid making a published workflow into a repository-wide review rule by default. Central-only configuration does not read the reviewed repository’s own skills; if a local file is warranted, preserve applicable central policy through supported inheritance. Reviews of PRs that edit a skill can use its new content, so keep independent checks and do not treat the skill as a merge gate.

[Official code guideline scope](https://docs.coderabbit.ai/knowledge-base/code-guidelines)

## Review completion and merge gates

On the exact head, inspect check runs, legacy commit statuses, review outcomes, covered commits and unresolved findings. A green check can mean a skipped, rate-limited or failed review; `fail_commit_status` does not make skips or quota limits fail. A merge-queue success is not a review of that queue commit. Bind an authorized merge atomically to the reviewed head SHA; abort and revalidate if it has changed.

When a hosted PR finding includes [formal verification evidence](https://docs.coderabbit.ai/pr-reviews/formal-verification), compare the model and its assumptions with the exact reviewed code. Confirm that the modeled inputs or event order can occur before treating a counterexample as actionable. A proof or a search with no counterexample covers only the stated model and bounds; it does not establish correctness of the implementation or replace a focused regression test. This evidence is automatic on supported hosted reviews, not a configuration switch or a merge gate.

For reviews using V3, distinguish a missing progress report from a missing review. An explicit `reviews.behavior.status.progress_updates: false` without `legacy_commit_status` in that layer suppresses both formats, subject to global overrides, even if a parent supplied the legacy setting. An explicitly enabled legacy setting can still take effect at runtime when it survives inheritance and overrides, but the V3 authoring schema rejects that deprecated key. If GitHub requires the CodeRabbit report, preserve progress reporting and verify the report name and app on a real review before relying on the gate. V2 keeps its separate progress and commit-status controls; do not migrate or change branch rules to recover a missing report. See the [official V3 progress guidance](https://docs.coderabbit.ai/configuration/guides/migrate-to-v3#progress-reporting).

An approval can also exist without a completed review. The V2 setting `reviews.auto_approvals.approve_on_skipped_review` defaults to `false`. When automatic approvals are enabled, opting in can approve an intentionally skipped review (for example, a draft or file-limit skip), but does not cover review errors or cancellations. Existing findings, pre-merge checks, and configured risk limits still apply. Preserve the setting; never enable it as a recovery step or use an approval on a skipped review as evidence that the head was reviewed. See the [V2 configuration reference](https://docs.coderabbit.ai/reference/configuration).

A completed review can also approve while actionable findings remain advisory. Check the effective `min_blocking_severity` at `reviews.auto_approvals` in V2 or `reviews.behavior.auto_approvals` in supported V3. When unset, all actionable findings block automatic approval; `major` blocks Major and Critical, and `critical` blocks Critical only. Actionable findings without a severity still block. On Perforce, the threshold counts findings only if CodeRabbit publishes them inline, not in the review summary. Inspect advisory findings separately, including summary feedback, and respect provider discussion rules, risk limits, and pre-merge checks. Preserve existing thresholds and do not add or raise one to unblock a PR. See [Automatic Approvals](https://docs.coderabbit.ai/pr-reviews/automatic-approvals#set-the-minimum-blocking-severity).

For a real failed or skipped review, read the cause and use the supported recovery command when authorized; a full review can recover cases where a plain incremental request says the commit was already reviewed. Do not duplicate a running review, purchase allowance, weaken required checks or use administrator bypass. Local validation and a successful merge are separate evidence from runtime config propagation.

[Official status-check semantics](https://docs.coderabbit.ai/pr-reviews/status-check)

## Mechanism matrix

| Need | Mechanism | Evidence required | Avoid |
|---|---|---|---|
| Exclude irrelevant changed files | `reviews.path_filters` | actual generated/vendor paths beyond defaults | broad exclusions that hide reviewable code |
| Guide review for a code area | `reviews.path_instructions` | path-specific invariant or observed miss | generic review advice or style rules already linted |
| Reuse written engineering standards | auto-detected code guidelines or `filePatterns` | authoritative instruction document and correct scope | copying the same prose into YAML |
| Run a supported analyzer | `reviews.tools` | relevant source files and required config | enabling tools only because they exist |
| Enforce a deterministic PR invariant | custom pre-merge check | explicit pass/fail rule inspectable read-only | tests, builds, approvals, or subjective quality judgments |
| Control when reviews run | `reviews.auto_review` | actual labels, bot names, branch targets, and cadence | guessed usernames or inherited workflow assumptions |
| Change presentation | summary, walkthrough, and tone settings | team preference or observed noise | mixing product policy into tone |
| Share organization policy | central config and inheritance | known hierarchy and resolved source | setting `inheritance: true` by habit |
| Supply cross-repository context | linked repositories | concrete dependency and access | linking loosely related repositories |

## Risk-rating instructions

Use `reviews.merge_risk_instructions` for evidence-backed merge-risk criteria, and `reviews.security_risk_instructions` for verified architecture facts that affect security risk. Both are strings limited to 3,000 characters. They shape ratings, not review comments or Security scan findings; keep finding criteria in path instructions, guidelines, or supported Security scan context.

Merge-risk instructions can classify a changed area as risky even without a detected defect. Security-risk instructions apply only when a Security Architecture Review is produced under existing coverage (Advanced or Enterprise, or an eligible legacy trial/add-on). Do not infer coverage from a valid schema or a missing assessment.

Inspect inherited risk policy before adding local text: repository text replaces organization text, while blank text preserves inherited instructions. PR descriptions and `@coderabbitai review --with-config` cannot override these fields. Do not invent low-risk exemptions or use these instructions to weaken approvals. Preserve approval thresholds and merge rules; changing them is a separate policy decision requiring authorization. Do not enable paid coverage as part of configuration maintenance.

Official guidance: [Merge Risk](https://docs.coderabbit.ai/pr-reviews/merge-risk) and [Security Architecture Review](https://docs.coderabbit.ai/security/architecture-review).

## Path instruction test

A path instruction earns its place only when all are true:

1. Its glob matches verified repository paths.
2. The rule is narrower than a repository-wide guideline.
3. The rule identifies observable risk, not a vague quality preference.
4. Existing CI, linters, and types do not already enforce it reliably.
5. A reviewer can tell what evidence would make a finding valid.

Prefer:

```yaml
reviews:
  path_instructions:
    - path: "db/migrations/**"
      instructions: |
        Flag destructive schema changes that lack the repository's documented
        expand-and-contract sequence. Cite the changed migration and the missing
        phase. Do not flag additive nullable columns.
```

Avoid global prompts such as "review for bugs, security, performance, style, and best practices." They spend attention without adding repository context.

## Custom check test

Use a custom check only when CodeRabbit's sandbox can decide from changed files, repository text, git history, PR metadata, linked issues, or configured MCP context. It cannot run the test suite, install dependencies, execute arbitrary repository code, inspect approval state, or post inline comments.

Authorized linked repository files may supply evidence. If an explicit source/ref is inaccessible, report Inconclusive rather than silently using another revision. Write one concern per check with explicit Pass, Fail, and Inconclusive conditions. Start in `warning`. Move to `error` only after representative warnings are correct and the repository intentionally uses the request-changes workflow.

Official behavior and limitations: <https://docs.coderabbit.ai/pr-reviews/custom-checks>

## Defaults and inheritance

Omitting a field accepts the active default or inherited value. Explicitly setting a default can still be justified when it is a deliberate local override, but record that reason in the evidence ledger.

Inheritance is disabled by default at a configuration level, but organization and workspace global overrides can change the effective chain. Objects deep-merge, arrays merge and deduplicate by stable keys, and scalars override. Verify the resolved configuration rather than reasoning from the repository YAML alone.

Official inheritance behavior: <https://docs.coderabbit.ai/configuration/configuration-inheritance>

## Calibration heuristics

- Remove a rule after repeated false positives before adding exceptions around it.
- Narrow a rule by path before lengthening its prompt.
- Prefer a deterministic analyzer over natural-language duplication.
- Treat a one-off miss as evidence to investigate, not automatic permission to add a rule.
- Promote a warning to an error only after it is both accurate and operationally understood.
- Revisit auto-review cadence when comments are useful but arrive too often.
- Use `@coderabbitai emit path instructions` as candidate generation after several reviews, then audit every suggestion before accepting it.

Official path guidance: <https://docs.coderabbit.ai/configuration/path-instructions>
Official auto-review controls: <https://docs.coderabbit.ai/configuration/auto-review>
Official YAML setup: <https://docs.coderabbit.ai/getting-started/yaml-configuration>
