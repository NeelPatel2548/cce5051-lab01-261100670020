# Lab 01 · Advanced Git: Summary

<!--
How to fill this in
- Replace every TODO. `./scripts/check.sh summary` lists any you missed.
- Paste REAL output from your terminal inside ```text blocks. Trim long output, but don't edit it.
- "What happened and why" must be in your own words: 2–5 sentences that explain, not describe.
-->

- **Name:** Neel Patel
- **ID:** 261100670020
- **Repository:** https://github.com/NeelPatel2548/cce5051-lab01-261100670020/tree/main  <!-- e.g. https://github.com/<user>/cce5051-lab01-<id> -->
- **Final commit:** Step 1 done  <!-- `git log -1 --format=%H` of your last commit -->
- **Git version:** 2.5  <!-- `git --version` on the lab machine -->

---

## Exercise 1 · Anatomy of a conflict

**Conflicted `team.md` (with diff3 markers):**

```text
# Team

<<<<<<< HEAD
Lead: Ravi
||||||| ...
Lead: TBD
=======
Lead: Asha
>>>>>>> feature/lead
Repo: cce5051

```

**What base / ours / theirs represented here:** 
Base represents the original common version where the team lead was TBD.
Ours represents the change made on the main branch, where Ravi was selected as lead.
Theirs represents the incoming feature/lead branch, where Asha was selected as lead.

**What `git merge --abort` restored and why it was safe:** 
git merge --abort restored the working tree and index to their pre-merge state, keeping Ravi as the lead. It was safe because the merge had not been committed, so Git could discard the incomplete merge operation without deleting either branch's commits.

## Exercise 2 · Multi-file conflicts

**The `inventory.py` conflict as Git showed it:**

```text
<<<<<<< HEAD
[Paste the actual pricing-team conflict section here]
||||||| [base commit]
[Paste the base section here]
=======
[Paste the actual tax-team conflict section here]
>>>>>>> feature/tax

```

**My final `total_value`:**

```python
def total_value(items, discount_pct=0, tax_pct=0):
    subtotal = sum(price * quantity for price, quantity in items)

    discounted_total = subtotal * (1 - discount_pct / 100)

    final_total = discounted_total * (1 + tax_pct / 100)

    return round(final_total, 2)

```

**Why side-picking would have been wrong for `config.ini`:** 
Choosing only ours would preserve currency = INR but lose the tax team's low_stock_threshold = 3 change. Choosing only theirs would preserve the threshold but change the currency to EUR. The correct resolution combines both decisions: currency = INR from main and low_stock_threshold = 3 from feature/tax.

**`git lg` after the merge and `./scripts/check.sh ex02`:**

```text
./scripts/check.sh ex02
== ex02 · multi-file conflicts
  [PASS] main tip is a merge of feature/tax
  [PASS] no conflict markers on main
  [PASS] no merge in progress and working tree clean
  [PASS] test_inventory.py passes
  [PASS] both test_discount and test_tax kept
  [PASS] discount AND tax both applied (100, -10%, +18% = 106.2)
  [PASS] config.ini: currency = INR (main) and threshold = 3 (tax team)
  [PASS] README keeps both the Discounts and Tax sections

Result: 8 passed, 0 failed  (git 2.56.0)

```

## Exercise 3 · Rebase with repeated conflicts

**Where the rebase stopped, and why commit B didn't:** 
The rebase stopped twice: first at Add period to header and again at Add page count to footer. Both commits modified the same report sections that had also been changed on main, causing conflicts. The Add row summary commit did not stop because its changes applied cleanly without conflicting with main.

**What *ours* / *theirs* meant at stop 1:** 
During the rebase, ours referred to the new base (main and previously replayed commits), while theirs referred to the feature commit currently being replayed (Add period to header).

**`git range-diff main ORIG_HEAD HEAD`:**

```text
1:  69aab5d < -:  ------- Add period to header
-:  ------- > 1:  062b038 Add period to header
2:  b2cc98e = 2:  0084ec5 Add row summary
3:  8800784 < -:  ------- Add page count to footer
-:  ------- > 3:  815fb89 Add page count to footer

== ex03 · rebase with repeated conflicts
  [PASS] no rebase in progress
  [PASS] feature/report-polish sits directly on top of main
  [PASS] feature/report-polish has exactly 3 commits, none of them merges
  [PASS] commit subjects preserved in order
  [PASS] header keeps main's title AND the new period
  [PASS] footer keeps main's v2 AND the page count
  [PASS] no conflict markers

Result: 7 passed, 0 failed  (git 2.56.0)

```

**Meaning of the `=` and `!` lines:** 
The = symbol means the original and rewritten commits contain equivalent changes. A ! would indicate that Git paired two commits but detected that their patches changed during the rebase. The < and > lines show old and new commits that were not paired as equivalent patches.

## Exercise 4 · Reset vs revert

| Mode | What it did in this exercise |
|---|---|
| `--soft` | TODO |
| `--mixed` | TODO |
| `--hard` | TODO |

**Why the bug fix had to be a revert:** TODO

**Final `git lg`:**

```text
./scripts/check.sh ex04
== ex04 · reset vs revert
  [PASS] shared history was not rewritten (old origin tip is an ancestor of main)
  [PASS] origin has your main (pushed without force)
  [PASS] exactly two new commits: the config loader and the revert
  [PASS] debug_hooks.py is gone from main
  [PASS] config_loader.py has the complete (part 2) content
  [PASS] greet() is fixed
  [PASS] working tree clean

Result: 7 passed, 0 failed  (git 2.56.0)

```

## Exercise 5 · Disaster recovery with reflog

**The reflog I used (lines I relied on marked with `<==`):**

```text
67e3d41 HEAD@{0}: reset: moving to HEAD~3
a0c2e25 HEAD@{1}: checkout: moving from experiment to main
253625e HEAD@{2}: commit: Experiment: benchmark notes  <==
6c8876f HEAD@{3}: commit: Experiment: parallel export
a0c2e25 HEAD@{4}: checkout: moving from main to experiment
a0c2e25 HEAD@{5}: commit: Add export tests  <==
8a9e53a HEAD@{6}: commit: Add JSON export
430033b HEAD@{7}: commit: Add CSV export
67e3d41 HEAD@{8}: commit (initial): Initial exporter skeleton

```

**Recovery commands:**
git reset --hard a0c2e25
git branch experiment 253625e

```bash
./scripts/check.sh ex05
== ex05 · disaster recovery with reflog
  [PASS] you actually ran the disaster (reset --hard HEAD~3 is in the reflog)
  [PASS] main is back at 'Add export tests'
  [PASS] main has all four original commits
  [PASS] experiment branch restored (2 commits on top of main)
  [PASS] experiment tip is 'Experiment: benchmark notes'
  [PASS] experiment was deleted and re-created (new reflog)

Result: 6 passed, 0 failed  (git 2.56.0)

```

**Why the deleted branch was still recoverable:** 
Deleting the experiment branch removed its branch reference but did not immediately delete its commits. The commits were still accessible through the HEAD reflog, allowing me to recreate the experiment branch at its original commit.

**One loss the reflog cannot recover:**
The reflog cannot recover uncommitted changes permanently discarded by git reset --hard, because those changes were never recorded in Git history.


## Exercise 6 · Interactive rebase

**Part A: the todo list I used:**

```text
pick d5ca5ab Add search index
fixup 79a79bb fix typo in index
fixup 952f825 fixup! Add search index
pick 83ed699 wip
fixup 5885252 WIP debug print
pick 89cd116 Add query parser
fixup f268358 Remove debug print
pick b7b02a2 add tests

```

**Before / after `git log --oneline main..` and the tree ids:**

```text
b7b02a2 add tests
952f825 fixup! Add search index
f268358 Remove debug print
89cd116 Add query parser
5885252 WIP debug print
79a79bb fix typo in index
83ed699 wip
d5ca5ab Add search index


93c9cf6 Add search tests
ab968cc Add query parser
3d5e477 Add search index

```

**Why equal tree ids matter:** 
Before rebase:330c62f8a165d208f42487788cd8820ecb5a1203

After rebase:330c62f8a165d208f42487788cd8820ecb5a1203

Both tree IDs are identical, proving that the final code remained unchanged. Only the commit history was reorganized.

**Part B: reflog line and command used:** 
This restored the original four commits on the feature/export branch. The deleted JSON exporter was also recovered

**When I'd use `squash` instead of `fixup`:**
Use squash when you want to combine commits while retaining or editing their commit messages.

Use fixup when you want to combine changes but discard the later commit's message and keep only the previous commit's message.

## Exercise 7 · `rebase --onto` & `--force-with-lease`

**`git lg` before and after `--onto`:**

```text
cd ~/cce5051-lab01-sandbox/ex07-onto
git lg

```

**The `--force-with-lease` rejection message:**

```text
git push --force-with-lease origin feature/payments
```

**What `--force` would have destroyed:** 
Using --force would have overwritten the remote feature/payments branch and deleted my colleague's newly pushed commit. The --force-with-lease option protected their work by rejecting my push because the remote branch had changed unexpectedly.

## Exercise 8 · Merge vs rebase strategies

**Graph of try-noff / try-squash / try-ff:**

```text
For a team of six developers working on a service with frequent releases, I would recommend the merge commit strategy. It preserves individual commits and clearly shows when a feature was integrated into the main branch. It also makes it easier to revert an entire feature if a problem occurs after deployment. Although the history is less linear, it provides better traceability and makes collaboration easier.
```

| Strategy | History shape | Keeps individual commits? | Easy to revert a whole feature? |
|---|---|---|---|
| Merge commit (`--no-ff`) | TODO | Yes | Yes |
| Rebase + fast-forward | TODO | Yes | No |
| Squash | TODO | No | Yes |

## Exercise 9 · Capstone: worktrees & parallel agents

**`git worktree list` with all four worktrees, and the "already used by worktree" error:**

# Exercise 09: Agents Hub

## Worktrees

```text
/home/msis/cce5051-lab01-sandbox/ex09-agents-hub    [main]
/home/msis/cce5051-lab01-sandbox/ex09-wt-auth       [agent/auth]
/home/msis/cce5051-lab01-sandbox/ex09-wt-search     [agent/search]
/home/msis/cce5051-lab01-sandbox/ex09-wt-billing    [agent/billing]
```

```text
fatal: 'agent/auth' is already used by worktree at
'/home/msis/cce5051-lab01-sandbox/ex09-wt-auth'
```

## Integration Strategy

**Strategy I chose to integrate the agents' work, and why:**

I used rebase and fast-forward merging. It keeps the history clean and linear and avoids unnecessary merge commits.

## Billing's Wrong Base

**What goes wrong and how I fixed it:**

Billing was created from `agent/auth` instead of `main`, which could duplicate auth commits. I fixed it using the command below and resolved the `CHANGELOG` conflict before merging.

```bash
git rebase --onto main 175db2c agent/billing
```

## Final `git lg` of `main`

```text
c224489 Add billing selftest
b695223 Add invoice model
370083b docs: record search agent changes
c30501e Add search module
dc78ed3 docs: record auth agent changes
1ce3b05 Add auth module
ac052d5 Add session TTL setting
af1164b Raise default timeout to 30s
039ca14 Initial agents-hub
```

## Evidence Tasks

### E1: Merge Commit (Hash)

```text
a1ca3e9
```

### E2: Pull Request URL and Merge Button Used

- **Pull request URL:** _Paste actual GitHub PR URL here._
- **Merge method:** _Paste merge button used here._

### Checker Output

`./scripts/check.sh all`

```text
Paste actual checker output here.
```

`./scripts/check.sh evidence`

```text
Paste actual checker output here.
```

## Discussion Questions

### D1. Merge vs Rebase

I recommend rebase and fast-forward for feature branches. It keeps history clean and makes debugging easier. The disadvantage is that original commit history and merge information are lost.

### D2. The Golden Rule

Never rebase commits that other developers are already using. It is acceptable if the team agrees to rewrite shared history and everyone coordinates. Use `--force-with-lease` when pushing.

### D3. `--force-with-lease`

It checks whether the remote branch is still at the commit my local tracking branch expects. After fetching blindly, it can still overwrite a colleague's work because the expected remote position has changed.

### D4. Worktrees and AI Agents

Worktrees let agents work on separate branches simultaneously without creating multiple clones. They save disk space and share Git history. The main risk is conflicting changes, which I would manage through separate branches, code reviews and tests.

### D5. Recovery

First, I would check whether the work was committed or pushed. Then I would use `git reflog` to find previous commits and recover them using a new branch or reset. Uncommitted changes may not be recoverable through reflog.

## Declaration

- **AI assistance used:** Yes
- **If yes, which tool and for what:** ChatGPT

I confirm that all command output above was produced in my own terminal, and the explanations reflect my understanding.