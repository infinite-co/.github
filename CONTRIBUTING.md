# Contributing

Read the target repository's README, contribution instructions, license, and AGENTS.md if present before starting. Repository-specific policies, scientific specifications, and acceptance criteria govern the work.

## Development

- Make focused, reviewable changes. Discuss substantial architectural or scientific changes before implementation.
- Preserve existing behavior unless a change is intentional and documented.
- Follow the repository's formatting, dependency, testing, and documentation conventions.
- Run applicable tests, lint checks, and builds. Report exact commands and outcomes, including failures or checks not run.
- Add regression tests for defects and meaningful tests for new behavior.
- Disclose material assumptions, limitations, deviations, and unresolved questions.
- Do not commit credentials, confidential information, protected evaluation labels, or data without appropriate usage rights.
- Follow the target repository's licensing and contribution requirements; sign off commits where a DCO is required.

## Scientific and quantitative work

Where applicable:

- Document equations, units, assumptions, parameter sources, model versions, and applicability boundaries.
- Verify mathematical and numerical behavior against independent reference cases and appropriate limiting conditions.
- Record data provenance, experiment configuration, random seeds, and dependencies needed for reproduction.
- Distinguish implementation, mathematical verification, numerical verification, calibration, and independent empirical validation.
- Do not fabricate observations, benchmark results, citations, or test outcomes. Clearly identify synthetic examples.
- Protect evaluation integrity: prevent leakage, respect evidence cutoffs, and keep protected outcomes out of training and predictor development.

## Review

Open a pull request with a clear summary and evidence of verification. Human and AI-assisted contributions are held to the same standards. Authors remain responsible for correctness, security, and applicable rights. Review depth should be proportional to the scientific, engineering, and security risks of the change.

These guidelines evolve as evidence from actual engineering work accumulates.
