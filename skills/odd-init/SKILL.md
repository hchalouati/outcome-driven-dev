---
name: odd-init
description: Set up outcome-driven development in the current repository. Creates the rules file, the project configuration (.claude/odd.md) with its verification commands, and the RFC and spec folders. Use when a team adopts the method, or runs /odd-init.
---

# Set up outcome-driven development

You install the method into the current repository and leave a configuration that the other skills can
read. You ask the user only for values you cannot discover.

## Steps

1. **Check the repository.** It must be a git repository. If `.claude/odd.md` already exists, stop and
   show what is there: the setup already ran.
2. **Discover the commands.** Look for the build and test entry points the project already has (a
   `Makefile`, `justfile`, `package.json` scripts, `Cargo.toml`, `pyproject.toml`, CI workflow files).
   Propose a value for each verification level, using commands the project really runs. Do not invent
   commands that do not exist.
3. **Ask for what is left**, in one `AskUserQuestion` call (at most four questions): the reviewer (agent or
   human), who merges (agent or human), where heavy runs may happen, and the human gates. Offer a
   recommendation on each. Use the defaults from the template for anything the user skips.
4. **Create the files:**
   - `.claude/rules/outcome-driven-dev.md`: copy of `rules/outcome-driven-dev.md` from the package.
   - `.claude/odd.md`: the template `templates/odd.md` with every value filled in.
   - `docs/rfcs/` and `docs/specs/`, each with a `.gitkeep` file.
   - `docs/rfcs/README.md` and `docs/specs/README.md`: one paragraph each explaining the folder and linking
     to `.claude/rules/outcome-driven-dev.md`.
5. **Verify.** Run each configured command once, from the repository root. Report which exit 0 and
   which do not. A command that fails is reported, not removed from the configuration.
6. **Report** the files created, the values chosen, the values left as `TODO`, and the failing commands.
   Suggest the next step: write the first RFC with `/draft-rfc`.

## Rules

- Never overwrite an existing rules file or configuration. Merge only with the user's agreement.
- Keep every created file in English.
- Do not add a CI workflow. Say what it would run; the team decides.
