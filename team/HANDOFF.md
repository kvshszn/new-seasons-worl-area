# Handoff

Every handoff carries the same five fields:

- TASK ID: one id that follows the work through every bot
- OWNER: exactly one bot per result
- INPUTS: what it was given, with links
- EVIDENCE: what it checked and where the proof lives
- OPEN: what the next bot still has to resolve

The same id at every stage is how a made-up detail gets caught.

## Forks

Answer forks from a fixed menu. Do not write an essay.

- ROUTE: who acts next? chief / inbox / research / admin / human_review
- CHECK: use this research? accept / verify_more / reject
- DONE: is it finished? complete / verify_more / incomplete
- GUARD: may this action run? allow / confirm / human_review / deny

Only list options that exist right now.

A "which one" question always picks something, so pair it with a yes or no: is any of these worth doing at all?
