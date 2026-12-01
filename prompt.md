Follow AGENTS.md.

Investigate the failure in DefaultPwvServiceIT.

1. Inspect existing Maven Surefire and Failsafe reports.
2. Identify the exact failing test and root cause.
3. Use Graphify to locate relevant dependencies and execution paths.
4. Limit each Graphify query to 1000 tokens.
5. Read only relevant source code sections.
6. Identify the minimal necessary fix.
7. Request approval before modifying code or executing targeted tests.
8. Verify the fix using the relevant integration test.

Do not load the entire repository or complete Maven logs into context.

Do not modify unrelated code. Do not execute tests against production systems.

Preserve findings before context compression.