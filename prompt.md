Act as the Software Architect for this repository.

Task: [GitHub issue URL]
Requirements and acceptance criteria: [Paste the issue text here.]

Inspect the relevant code, tests, and repository instructions. Cite specific
files or symbols to support your findings. If a missing requirement affects
the architecture, an interface contract, or the acceptance criteria, ask me
before making that decision.

Prepare an implementation plan that another engineer can follow:
1. Define the scope, expected behavior, and acceptance criteria.
2. Recommend a design and explain the key trade-offs. Identify the components
   and files to change, including any contract changes, migrations, or
   failure-handling behavior.
3. Break the work into ordered tasks. Give each task an ID, its dependencies,
   and a concrete way to verify completion.
4. List the relevant test commands and any remaining risks.

If Spec Kit is configured, structure the deliverables as spec.md, plan.md,
and tasks.md. Show me the proposed artifacts before writing them.

Do not modify application code. Present the plan for my approval and finish
with a short handoff for the engineer who will implement it.



Act as the Software Architect for the task in Restore_PDB_Timeout.md.
Locate the file by name and read its requirements first.

Follow the repository's Graphify-first instructions. Query the existing
graph for the code that sets, overrides, and consumes the PDB restore
timeout. Return only relevant paths and symbol names. Do not print or
attach graph.json. Read the matching source excerpts and their tests.

Trace the current timeout behavior and compare it with the task's
acceptance criteria. Cite the file and symbol for each finding.
If the intended behavior is ambiguous, ask one focused question.

Produce a concise implementation plan for the engineer. Identify the
smallest change that satisfies the task, the affected files, and the
tests that would distinguish the current behavior from the desired one.
Present the plan in chat for my approval. Leave application code untouched.