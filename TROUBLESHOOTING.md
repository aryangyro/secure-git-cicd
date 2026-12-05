# Troubleshooting — when your Git and CI/CD setup fights back

This is the "something is broken, what do I check first?" companion to
the README. Each problem below is a common one in real teams, with the
first checks that actually help — and the mistake people usually make
instead.

## 1. "The pipeline is green, but the bug still shipped"

**Symptoms:** every check passed, the code deployed, and the bug is
live in production anyway.

**Check first:**
- Did the tests actually run, or did they get skipped? A test step
  that exits 0 without running anything is green and useless. Look
  for the test count in the log, not just the colour.
- Did the pipeline test the code that was merged, or an older commit?
  A pipeline that tests the wrong branch is checking yesterday's code.
- Is the failing case even covered by a test? A green pipeline only
  proves the tests you wrote pass — it says nothing about the test
  you forgot to write.

**Common mistake:** adding more checks to the pipeline instead of
asking why the existing ones did not catch it. A check that cannot
fail is not a check.

## 2. "I can't push — permission denied"

**Symptoms:** `git push` fails with an authentication or permission
error, even though it worked yesterday.

**Check first:**
- Did your token or SSH key expire? Personal access tokens expire on
  a schedule, and the error message rarely says so plainly.
- Are you pushing to the right branch, with the right permissions?
  Branch protection can block a direct push to `main` while allowing
  it on a feature branch — that is the protection working, not a bug.
- Did your access change? A role change, a team move, or a repository
  transfer can quietly remove your write access.

**Common mistake:** disabling branch protection or giving yourself
admin access to "fix" it. The protection was doing its job; fix the
token, the branch, or the access instead.

## 3. "The secret leaked into the repo"

**Symptoms:** a password, API key or token was committed, maybe months
ago, and someone just noticed.

**Check first:**
- Revoke the secret *first*, then clean the history. Cleaning the
  history without revoking leaves a live key in the wild.
- Check whether the secret was ever pushed to a fork, a CI log, or a
  cached build. Git history is not the only copy.
- Find how it got in. Was it a `.env` file that was never gitignored,
  or a secret pasted into a config file by hand?

**Common mistake:** deleting the commit and calling it done. Anyone
who cloned the repo before the cleanup still has the secret, and the
secret still works until it is revoked.

## 4. "Merging is a nightmare every time"

**Symptoms:** every pull request has conflicts, reviews take days, and
merges are feared rather than routine.

**Check first:**
- How long do branches live? A branch that is three weeks old has
  drifted far from `main`, and the merge is where that drift is paid
  for. Short-lived branches merge cleanly.
- Are several people editing the same files at once? That is a
  coordination problem, not a Git problem — split the work or agree
  on who owns which files.
- Is the diff actually one change? A pull request that fixes a bug,
  refactors three files and updates the docs is three reviews hiding
  in one, and reviewers skim it.

**Common mistake:** resolving conflicts by accepting "theirs" wholesale
to make the pain stop. That throws away someone else's work, and the
bug it reintroduces is worse than the conflict was.

## 5. "The deploy worked on my machine"

**Symptoms:** the code runs locally but fails in CI, or passes CI and
fails in production.

**Check first:**
- Is the environment actually the same? A different version of the
  language, a missing environment variable, or a dependency that was
  installed locally but never declared will break the build
  somewhere else.
- Are the tests using real data that only exists on your machine? A
  test that depends on a file on your laptop cannot pass anywhere
  else.
- Did the deploy use the artefact the pipeline built, or a fresh
  copy built somewhere else? If production was built separately, it
  was never actually tested.

**Common mistake:** adding a step that makes CI look like your laptop.
Fix the environment definition so every machine builds from the same
one, instead of patching each machine to match.

## A short checklist to keep

- [ ] A green pipeline shows a real test count, not just a pass.
- [ ] Secrets are revoked before history is cleaned.
- [ ] Branches live days, not weeks.
- [ ] Every environment builds from the same definition.
- [ ] A blocked push is investigated, not worked around.
