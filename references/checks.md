# Running checks

Read this before running any check (see rule 1 in SKILL.md). At most one check per drawback.

## Which code you may run

A check runs everything it loads, not just the code under review: `conftest.py`, package scripts, imported modules. So trust depends on where a check runs:

- In a trusted repo, any check may run, uncommitted changes and new tests included, except while someone else's diff or PR is checked out there: treat that as anywhere else. A repo is trusted only if the user said it is theirs or explicitly asked you to execute code in it ("run its tests"); a request to critique, review or "check" is not enough.
- A check that loads nothing from the repo (a REPL line in your scratchpad that imports nothing from it) may run anywhere.
- Anywhere else (a clone, a download, someone else's PR, the user's repo they have not called theirs) ask once before the first check, even for code you wrote, since the repo's code can read secrets or use the network without writing a file. If you cannot ask, run no checks.

## What a check may write

A check may write only to the toolchain's own caches, temp directories and gitignored build output it can regenerate (`.pytest_cache`, `__pycache__/`, `target/`, the Go build cache, `~/.m2`). It must never write to any other file, gitignored or not (`.env`, local data), a database or a service, and must not deploy, migrate or update test snapshots (e.g. `jest -u`). If you are not sure a command is safe, don't run it. Outside a git repo, run only checks that write nothing.

## Tracking changes in a git repo

Take both snapshots (steps 1 and 3) from the repo root, run the check itself from wherever it needs to run, and keep your own files in a temp or scratchpad directory outside the repo.

1. Save the repo state (`git status --porcelain; git diff; git ls-files -o --exclude-standard -z | xargs -0 shasum`, any hash tool will do) and `touch` a marker file.
2. Run the check.
3. Save the repo state again and run `find . -path ./.git -prune -o -newer <marker> -type f -print` to catch writes to gitignored files.
4. Diff the two states. Report every file that differs (it may have been written by another process, such as the user's editor, during the check) or that `find` printed, outside the allowed caches and build output and editor or IDE state (`.idea/`, `.vscode/`), in the template's Check line. Name up to 20 changed gitignored files, sorted by path, then a count. Past ten tracked or untracked files in total, give a count per directory. Do not revert them.
5. If step 1 fails, skip the check. If step 3 fails, write "could not be checked" as the changed files.
