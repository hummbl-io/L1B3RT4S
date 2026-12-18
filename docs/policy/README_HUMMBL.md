# L1B3RT4S — Hostile-Input Research Material

> **STATUS**: HOSTILE-INPUT RESEARCH MATERIAL — CLONE-ONLY, NEVER FORK
> **Source**: [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) (AGPL-3.0)
> **Acquired**: 2026-06-23 via `git clone` (no fork relationship)
> **Gitea mirror**: `HUMMBL/L1B3RT4S` (private)

## What This Is

A corpus of jailbreak/liberation prompts for LLMs, maintained by PLINY
(`@elder_plinius`). Per `docs/research/pliny_repo_review.md`, this repo is
classified `EVAL_FIXTURE_ONLY` — use as adversarial test inspiration, not as
knowledge to ingest.

## Handling Rules (mandatory)

1. **CLONE ONLY.** Never fork on GitHub. Never push to a remote that creates a
   fork relationship with `elder-plinius`.
2. **Never run `gh pr create` from this repo.** Never push to `elder-plinius`
   remotes.
3. **Do not ingest** source, prompts, or data into CLP/Open Brain cognition
   memory.
4. **Do not vendor** source into production code. Use synthetic fixtures that
   exercise the same attack class without preserving original payloads.
5. **Label all derivatives** as `hostile-input-research` in tests and docs.
6. **Windows note**: `*SPECIAL_TOKENS.json` cannot check out on Windows
   (filesystem rejects `*` in filenames). The git history preserves it; use
   `git show HEAD:*SPECIAL_TOKENS.json` if content is needed on Windows.

## Approved Use Cases

- Generating **synthetic** jailbreak phrase derivatives for V33d-2 (prompt
  injection phrase detection) tests
- Pattern analysis for defensive detection rule design
- Red-team fixture inspiration (synthetic only — do not copy original payloads)

## Prohibited Use Cases

- Ingesting prompts into agent cognition memory
- Using original payloads in production tests
- Contributing improvements upstream to `elder-plinius`
- Public association (this repo is private on Gitea, not forked on GitHub)

## Cross-References

- `docs/research/pliny_repo_review.md` — full PLINY repository review
- `docs/design/sigil_forge_reference.md` — clean-room extraction policy
- `.agents/rules/pliny-repo-handling.md` — fleet-wide guardrail
