Follow the repository instructions in AGENTS.md.

Enter REVIEW mode.

Load .github/skills/feature-review/SKILL.md and use Graphify to verify the current local feature implementation against the requirements defined in:

docs/requirements/feature-requirements.md

Use the relevant Spring Boot, JUnit and Testcontainers skills on demand.

Review all applicable committed, staged, unstaged and untracked changes against the local develop branch.

Process requirements sequentially. Provide concrete source-code evidence, requirements traceability, severity-ranked findings, regression risks and missing test scenarios.

Limit Graphify query results to 1500 tokens per query. Do not load the entire repository into context.

Do not modify application code or tests. Request approval before executing tests.

Return a complete feature implementation review report.