# Changelog

This file records user-visible changes to `ultimate-web-performance`.

The version in `SKILL.md` frontmatter is the source of truth. Keep only one installed skill named `ultimate-web-performance`; do not install version-suffixed copies beside it because their trigger descriptions would overlap.

## Versioning policy

- **Patch** (`1.0.0` → `1.0.1`): clarifications, corrected references, safer wording, or fixes that do not materially change the workflow or output contract.
- **Minor** (`1.0.0` → `1.1.0`): new diagnostic coverage, tool strategy, mode behavior, or output capability that remains compatible with existing usage.
- **Major** (`1.0.0` → `2.0.0`): incompatible changes to triggering, authorization boundaries, workflow, or output contracts.
- Versions from `1.0.0` onward follow the compatibility rules above.

For every release:

1. Update `metadata.version` in `SKILL.md`.
2. Add a dated entry here describing behavior, not merely edited files.
3. State whether eval prompts or expected outcomes changed.
4. Run structural validation and the relevant eval set.
5. If distributing packaged copies, include the semantic version in the artifact filename while preserving the internal skill name.

## [1.0.0] - 2026-08-02

First stable release.

### Changed

- Promoted the skill from draft to stable status.
- Established the audit, execution, measurement, diagnosis, and output contracts as the public `1.x` behavior.

### Evaluation

- Accepted as ready for use.
- Initial behavioral eval prompts remain available for future regression testing.

## [0.1.0] - 2026-08-02

Initial draft.

### Added

- Read-only `AUDIT` and change-authorized `EXECUTE` modes.
- Baseline, attribution, experiment, remeasurement, and keep/revert workflow.
- Strict web-performance scope boundary.
- Field-versus-lab measurement protocol.
- Symptom-driven diagnosis playbook.
- Dependency-heavy Next.js/React application triage.
- Integration with `vercel-react-best-practices` for measured React/Next.js bottlenecks.
- Three initial evaluation prompts.

### Evaluation

- Structural/frontmatter validation passed using equivalent local checks.
- Behavioral eval runs have not yet been executed.
