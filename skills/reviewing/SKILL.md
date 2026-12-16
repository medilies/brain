---
name: reviewing
description: Multi-agent review of a branch against its target, or of the whole project, at a fast, normal or deep grade - impact explorers, parallel reviewers that run new logic on edge inputs, then verification of every finding. Keeps a review record in the repo that holds only what the next review reads, records decisions as ADRs, reviews only what changed since the last review, and can loop review and fix until a round finds no bug. Runs only when the user invokes it.
argument-hint: "[loop] [fast | normal | deep] [full] [target branch | project]"
disable-model-invocation: true
---

# Reviewing

## Project overrides

Before following a step, check the project's `CLAUDE.md` and `AGENTS.md`, and the files they link to, for rules on the same step. Where they conflict with this skill, follow the project. Where they add to it, do both. Project rules also extend the reviewers' checklist.

## Scope

`$ARGUMENTS` may start with `loop` (see "Loop" below), then a grade: `fast`, `normal` or `deep`; the default is `normal`. Then `full` may follow, to ignore the last reviewed point (see "Record"). If the rest is `project`, review the whole project: follow the steps below with the changes under "Project review" below. Otherwise review the branch: the diff from the merge-base with the target to the working tree, so uncommitted changes count, plus the untracked files (`git ls-files --others --exclude-standard`), passed as whole files. Never stage anything to include them. The target is the rest of `$ARGUMENTS` if given, else the PR's base branch, else the repo's default branch. Report only; don't edit code, except in a loop.

**Delta.** When the branch record has a last reviewed commit that is an ancestor of HEAD, and `full` wasn't given, the review targets the delta: the diff from that commit to the working tree. The delta's files are what the A reviewers and explorers get; B and C get the delta and the full diff, and review how the delta fits into the branch. The 300-line rule under Grades counts the delta. When there is no record, the commit is gone (rebase) or `full` was given, review the full diff.

## Record

A review record, committed in the repository with the code it reviews. Its folder is the one the project's instructions name, else `.reviews/` at the repo root. It holds only what a later review reads: what is done is in git, and what is decided is in the project's ADRs and docs. It holds:

- `known.md`, for the whole project: bugs open at the target branch that outlive any branch, and the accepted entries: behaviours and judgments kept on purpose, which reviewers must not raise again. Each entry has an id (`K12`), a one-line description, the trigger or the reason it stays, its date and its status (`open` or `accepted`). When the project has its own doc for behaviour kept on purpose, the accepted entries go there, in that doc's form, and not in `known.md`.
- `branches/<branch, with / as ->.md`, one per branch: the target, the last reviewed commit (and whether uncommitted changes were part of it), the last round on one line (number, date, grade, scope, verdict), the decisions settled for this branch that no ADR or doc states, then one line per finding that still waits: id (`R3.2`, round 3 finding 2), file:line, criterion, a one-line description with its trigger, and its status: `open`, `fixed, uncommitted` or `pre-existing: K12`. With none, the section says so.

Record facts and decisions, never a narrative, and no machine-local paths (scratchpads, harnesses) since the record is shared. Its changes go in the branch's next commit, under the project's commit rules.

**Keep it clean.** At every record update, and in the same turn as each decision of the user's on a finding (fix, drop, accept), not at the next review:

- **Fixed and committed:** delete the line of the finding or known bug. Check first that the fix holds: a test fails without it, or the code no longer shows the problem.
- **Dropped or settled as kept on purpose:** check it still holds in the code, then move it to the accepted entries with why it stays, and delete its line. Name the function or test, not a line number, which moves.
- **Decided:** record the decision as under "ADRs" below.
- **Stated elsewhere:** the record never repeats an ADR, the glossary or another project doc. Delete a line they cover, and keep only the part they do not state.
- **No longer true:** delete a decision or entry whose work is done, whose code is gone, or that a later decision replaced.
- **Rounds:** a new round's line replaces the last one. Its number keeps the finding ids going.
- **Checked, no issue:** these areas go in the report, never in the record.

**ADRs.** Decisions live in the project's ADRs, read and written the way the `domain-modeling` skill does it:

- **Read:** in step 3, the ADRs are the first source of settled decisions. Give the reviewers the paths of those the change touches. Code that contradicts an ADR is a finding; a finding an ADR already decides is tagged `settled: ADR <number>`.
- **Write:** when the user decides on a finding, call the Skill tool for `domain-modeling` if the project has it, and record the decision with it. Without it, follow its rule: offer an ADR only when the decision is hard to reverse, surprising without context, and the result of a real trade-off. If any of the three is missing, skip the ADR. Write it at `docs/adr/NNNN-slug.md`, with the next number: a title, then one to three sentences on the context, the decision and why. The user decides whether it is written.
- **Otherwise:** a decision that fails the test, and that a reviewer would raise again, becomes an accepted entry. One that holds for this branch alone stays in its branch file. Any other is not recorded.

The two subagents, `impact-explorer` (finds locations) and `code-reviewer` (reviews and runs code), are project agents. The reviewers' checklist is in `../../agents/code-reviewer.md`, relative to this skill's directory. Write every file this review creates to the session's scratchpad, or to a new temporary directory when there is none; that is "the scratchpad" below. Only the record lives in the repo.

## Grades

The grade sets how many subagents run, and on which model.

| | fast | normal | deep |
|---|---|---|---|
| Explorers (step 2) | none | 2 | 1 per module holding changed code, at most 3 |
| A reviewers (step 4) | none | 1 per module, at most 2 | 1 per module, at most 3 |
| B reviewer (step 4) | none | 1 | 1 |
| C reviewer (step 4) | none | 1 | 1 |
| Other reviewer (step 4) | 1, focus "fast" | none | none |
| `needs:` fact checks (step 5) | you | 2 explorers | 1 explorer per module, as in step 2 |
| Refute (step 5) | you, on unreproduced Correctness and Tests findings | 1 reviewer, on unreproduced Correctness and Tests findings | 1 reviewer on opus, on every Correctness and Tests finding |

Explorers run on haiku and reviewers on sonnet, as their agent files set; only deep's refuter is spawned with `model: opus`. You are the session's model.

- A diff under 300 changed lines drops `normal` to `fast`.
- A delta under 300 changed lines drops `deep` to `normal`, and no further. `deep` on the full diff always runs in full.
- A project review runs at `normal` or `deep`; `fast` becomes `normal`.

## Process

1. **Diff.** Save the full diff (`git diff <merge-base>`), the delta when there is one (`git diff <last reviewed commit>`), and `git log --format='%h %s%n%b' <merge-base>..HEAD` to the scratchpad. From `git diff --stat` and the signature lines only, of the delta when there is one, list the changed, added, removed and renamed public symbols (functions, types, interfaces, config keys, routes, schema fields, events). Get the signature lines with a pattern fitted to the project's languages, e.g. `git diff -U0 <merge-base> | grep -E '^(\+\+\+|[+-].*\b(class|interface|enum|struct|type|function|func|def|const|export)\b)'`.

2. **Impact map.** Skip this step in fast. Spawn the `impact-explorer` subagents the grade gives, each with a report path in the scratchpad and, in deep, its module's symbols, to find, for those symbols:
   1. callers, implementations and consumers outside the diff;
   2. existing utilities or library functions that do what new code does;
   3. docs, comments, READMEs and changelogs that mention them;
   4. remaining references to removed or renamed symbols.

   If the signature lines exceed ~300, pass the diff path to the explorers and have them extract the symbols themselves.

3. **Tools, while the explorers run.** Run the project's strict type checker, linter, and dead-code/duplicate detectors on the branch, each under 4 GiB of memory and two CPUs (on Linux with systemd: `systemd-run --user --scope --quiet -p MemoryMax=4G -p MemorySwapMax=0 -p CPUQuota=200% <command>`; elsewhere, no limit). A tool killed by its limit is reported as not run. Find dead and duplicate code with tools, not by reading: a dedicated detector if the project has one, else the type checker's unused-code rules (e.g. PHPStan level 4 on the changed files). Save the output to the scratchpad, separating errors on lines this branch touched from pre-existing ones. Read the record: `known.md` and the branch file. Collect the settled decisions for this change from the project's ADRs first, then the branch file, the accepted entries and the project's memory notes. The commit log says what the author did, not what was agreed: pass it as context, never as a settled decision.

4. **Review.** In fast, spawn one `code-reviewer` with focus "fast", the diff path and the inputs below. Otherwise spawn the A, B and C reviewers the grade gives, each with the commit log path, the tool output path, the settled decisions, the paths of `known.md` and the branch file, your scratchpad path and one focus:
   - **A. New logic: run it and try to break it.** One A reviewer per module (directory or package) holding new code, up to the grade's cap. Give each its module's slice of the delta, or of the full diff when there is none (`git diff <base> -- <paths>`, saved to the scratchpad) and the full diff path for context. An A reviewer stays inside its slice: callers, permissions, CI, docs and settled performance figures belong to B. Spawn the A reviewers as soon as step 3 is done, without waiting for the explorers.
   - **B. Integration:** callers, permissions, data volume, CI, docs, migrations, with the full diff and the explorers' report paths. Spawn it once the explorers have reported.
   - **C. Design:** with the full diff and the explorers' report paths; it runs nothing. For each new or changed class, method, parameter, dependency, config key and build step, it asks:
     - Is it needed?
     - Does it have more than one caller?
     - Does it sit in the layer that owns the rule?
     - Does it impose policy on subclasses or callers?
     - Does an existing utility or library already do it?
     - How do failures cross the boundary: thrown, returned, swallowed?

     Spawn it with B.

   Pass facts and settled decisions, not your own conclusions about the code.

   Until the reviewers report, read no source or diff content yourself: steps 1-4 run on tool output, signature lines and the explorers' replies.

5. **Verify.** Check every finding against the code, batching the reads for all findings into as few calls as possible. Check the `needs:` claims as the grade says: yourself in fast, else in one batch to the grade's `impact-explorer` subagents, then judge each finding on the evidence they return. Drop any Correctness finding without a concrete triggering input; in deep, the refuter sees it first (see Refute). Keep a design finding when it names the concept that can go or move and what replaces it; don't refute design findings. Merge duplicates. Drop a finding that an ADR, an accepted entry or a known bug already covers, unless the code changed since in a way that reopens it: then keep it, citing the ADR or the entry. Use the impact map to check for consumers the reviewers missed.

   **Refute.** Take the Correctness and Tests findings the grade names. In fast, try to break each one yourself: find the guard that prevents it, or reproduce it under the reviewers' resource limits. Otherwise, spawn one `code-reviewer` (in deep with `model: opus`) with focus "refute", the full diff path, your scratchpad path and those findings as the reviewers wrote them, without your verdicts. In deep, the refuter gets every Correctness and Tests finding the record check left, including the ones you would drop for lacking a trigger or a real producer, before you drop any of them. Give it the facts you gathered (fact-check reports, data you queried) but not your verdicts, so it can find the producer you missed as well as the guard. Keep a finding that is reproduced, drop one refuted with quoted code, and judge the rest yourself, weighing its answer with your evidence. Skip this when no such finding remains.

6. **Report.** Findings sorted by checklist priority, each with file:line, the criterion it violates, what goes wrong, and a suggested fix. Then the findings tagged `settled`, under "Settled: confirm these still hold". Pre-existing problems separately, briefly. Then the areas checked with no issue, one line each. End with a one-line verdict: ship / ship after fixes / needs rework.

7. **Record.** Update the record before replying: in the branch file, replace the round's line, add the new findings as `open`, and set the last reviewed commit to HEAD. Add new pre-existing bugs to `known.md` and cite their ids in the branch file. Then clean the record as under "Keep it clean". A design finding the user rejects is a decision: record it as under "ADRs".

## Loop

`loop` runs rounds of review and fix until a round finds no bug:

1. Round 1 reviews at the given grade, on the delta when the record has one.
2. Fix every Correctness finding reproduced or confirmed in step 5 that has one clear fix inside the branch's scope, and mark it `fixed, uncommitted`. Leave the rest `open` for the user: design, simplicity and other non-bug findings, fixes with several reasonable options, product decisions, and Tests findings unless the project's instructions allow writing tests unasked.
3. Run the project's formatter and the tests covering the fixes. Then review the fixes alone at `fast`, with the refuter. To isolate them, snapshot the working tree before fixing with `git stash create`, which writes an object and touches neither the index nor the files (it prints nothing on a clean tree: use HEAD); the fixes are `git diff <snapshot>`.
4. Stop when a round has no reproduced Correctness finding, when a finding needs the user's decision, or after the third round. Report every round's findings with their status, and the open ones to decide. Never commit; follow the project's rules on commits.

## Project review

There is no diff, so every issue counts and nothing is pre-existing. The steps change as follows:

1. **Modules.** Instead of a diff, list the modules (directories or packages) with their size, and rank them by churn: `git log --since=6.months --name-only --format= | sort | uniq -c | sort -rn`. Save both to the scratchpad. Pick at most three modules to review in depth, the most churned first, unless the user named some.
2. **Map.** The explorers find, for the picked modules: their entry points and public symbols, their callers in other modules, utilities duplicated across modules, and the docs that describe them.
3. **Tools.** Run them on the whole project. All their output counts.
4. **Review.** Give each A reviewer one picked module's paths, with focus "project: whole module", instead of a diff slice. B gets the module list and the explorers' reports, with focus "project: integration", and reviews how the modules fit together. C gets the picked modules' paths, with focus "project: design". Always use the subagents.
5. **Verify** and **Refute** as above, with module paths instead of the diff path.
6. **Report.** Findings without a pre-existing section. Name the modules that weren't reviewed in depth. End with the three findings to fix first instead of a verdict.
7. **Record.** Add the findings to `known.md`, not to a branch file. `loop` doesn't apply.
