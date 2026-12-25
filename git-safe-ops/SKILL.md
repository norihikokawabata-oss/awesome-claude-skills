<img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/5232455b-9a6e-4f0e-b2fd-0e860cdf45fa" /><img width="1920" height="1020" alt="image" src="https://github.com/user-attachments/assets/dea89f42-430f-4407-acc2-f721fb498985" />---
name: git-safe-ops
description: Safety checklist for dangerous git operations (push, force push, reset --hard, history rewriting, repository deletion, automated commit/push setups) — check before, verify after, and know when to stop.
---

# git-safe-ops

Destructive and outward-facing git operations are only safe when three phases are run as one set: check before, execute, verify after. This skill is a standing checklist built from incidents that actually happened — a secrets file nearly swept into a commit by `git add -A`, a branch mix-up, a `filter-branch` run that went wrong, and a force push that turned into a swamp. It exists so an agent (or a human directing one) stops at the moment a quiet failure is about to become a public one.

## When to Use This Skill

- Before any `git push`, especially a first push to a new remote
- Before `git push --force` / `--force-with-lease`, `git reset --hard`, or rebasing published history
- Before history rewriting with `git filter-branch` / `git filter-repo`
- Before deleting a repository or its `.git` directory
- When building automated commit/push setups (scripts plus schedulers or hooks)
- When pushing to a public repository, or to any remote whose visibility is unverified

## What This Skill Does

1. **Declares the target first**: the exact branch, repository, account, and files are stated before anything runs — this is what prevents wrong-repo and wrong-branch operations in multi-repo setups.
2. **Previews the content**: dry-runs staging (`git status`, `git add -An`, `git diff --stat`) so nothing is committed on a guess.
3. **Scans for secrets**: greps the staged set for `.env`, credentials, and key files, and confirms `.gitignore` coverage with `git check-ignore -v`.
4. **Bans `git add -A`**: stages tracked changes only (`git add -u`) or explicit paths, so untracked secrets are never swept in.
5. **Splits add and commit, and measures between them**: lists the staged files after `git add`, and records `HEAD` before committing, so success can be proven afterwards instead of assumed.
6. **Prefers the safer force**: `--force-with-lease` over `--force`; treats history rewriting and deletion as last resorts, after alternatives (`git revert`, a fresh repository).
7. **Verifies after the operation**: confirms what was committed, that `HEAD` actually moved, that no secrets are tracked (`git ls-files | grep -iE '\.env|local\.json|credential'` must be empty), and that the remote really received the push, checked independently of local state.

## How to Use

### Basic Usage

```
Push this branch to the remote — run the git-safe-ops checklist first.
```

### Advanced Usage

```
Set up a nightly auto-commit script for this repo. Follow git-safe-ops: no git add -A,
secret scan before staging, record HEAD before each commit, and verify the remote
state after every push.
```

## Example

**User**: "Commit everything and push."

**Output**:

```
Target: branch main, repo github.com/example/project (private), account @example.
Dry run (git add -An): 14 files. One untracked file flagged: .env — excluded
(added to .gitignore; git check-ignore confirms). Staging tracked changes only
(git add -u) plus 3 explicit new paths. Staged list verified: 16 files, no secrets.
HEAD before: a1b2c3d. Committed. HEAD after: e4f5g6h (moved ✓).
git ls-files secret scan: empty ✓. Remote: git status -sb shows no ahead/behind ✓.
```

**The incident behind rule 5**: in a real run, `git add <paths> && git commit ...` included one `.gitignore`d path. `git add` exited 1 and staged *nothing at all* — and because the commands were chained with `&&`, the commit never ran. A `git log -1` later in the same script then displayed the *previous* commit, making the failure look exactly like success. The only reason it was caught was that the pre-commit `HEAD` had been written down. Hence: derive paths from `git status --short` (ignored files never appear there), split add and commit, measure the staged set between them, and compare `HEAD` before and after.

**Credit:** One of 3 complete skills in the free Agent Skills Playbook sampler: https://github.com/norihikokawabata-oss/ai-agent-skills-sampler

## Tips

- `git log -1` alone never proves a commit happened — on failure it happily shows the previous commit. Compare `HEAD` against the value recorded before.
- A dry run (`git add -An`) costs seconds. A leaked key costs rotating every credential in the file.
- If a secret did get committed: add it to `.gitignore`, untrack it with `git rm --cached`, then decide whether history removal is warranted.
- Destructive and outward-facing operations get explicit human approval before they run. The checklist is a gate, not a rubber stamp.

## Common Use Cases

- Letting an AI agent commit and push on your behalf
- Automated backups of a working repository to a remote
- Cleaning up history before open-sourcing a project
- Any force push to a shared branch
