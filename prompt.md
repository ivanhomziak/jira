docker model logs 2>&1 | grep -E 'n_slots|n_ctx_slot' | tail -5

Perform read-only environment diagnostics.

Report:

1. Loaded project instruction files.
2. Available Agent Skills.
3. Available MCP servers.
4. Graphify CLI availability.
5. SpecKit availability.
6. Current working directory.

Distinguish automatically loaded instructions from files discovered through tools.

Do not modify files, execute tests, or access external services.