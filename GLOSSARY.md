# Glossary — Secure Git and CI/CD

A fuller glossary for the terms used in this project. The README has a
short glossary; this file adds the terms that come up when you actually
run a repository day to day and set up a pipeline, with a bit more
detail on each one.

## A–C

**Attestation** — A signed statement about how a build was made: which
commit, which pipeline, which tools. It lets someone else verify that
the artifact they received really came from the code they think it did,
instead of taking someone's word for it.

**CODEOWNERS** — A file in a repository naming who must review changes
to particular paths (for example, "all changes under `/auth/` need a
review from the security team"). It turns "the right person should look
at this" from a hope into a rule the platform enforces.

**Commit signing** — Signing a commit with a private key (usually GPG
or SSH) so anyone can verify it really came from the claimed author.
Without it, anyone with write access can make a commit that *looks*
like it came from someone else.

## D–G

**Dependabot** — GitHub's bot that watches your dependencies and opens
pull requests when a newer, safer version is available. It turns
"update vulnerable libraries" from a chore people forget into a
notification that arrives on its own.

**Environment** — A named deployment target in a pipeline (staging,
production), with its own secrets and its own approval rules. The
important rule is that a deployment to production goes through an
environment with a manual approval step, while staging does not need
one.

**Fork** — A personal copy of a repository under your own account.
Outsiders contribute by forking, changing their copy, and opening a
pull request back to the original. It means untrusted code never gets
write access to the real repository.

**GitOps** — Managing infrastructure and deployments through Git: the
desired state of a system is written in files in a repository, and
automation makes reality match the files. If it is not in Git, it is
not deployed — the same rule this project states in Part 5.

## M–R

**Merge conflict** — What happens when two branches change the same
lines and Git cannot decide which version is right. A human has to
choose. Conflicts are also a security moment: a careless resolution can
reintroduce a vulnerability that one branch had already fixed.

**Provenance** — The recorded history of where an artifact came from:
which commit, which pipeline run, which builder. Same idea as
attestation, seen from the artifact's side. SBOMs and attestations are
how provenance is recorded.

**Rebase** — Rewriting a branch's history so its commits sit on top of
the latest main, instead of merging main into the branch. It keeps
history linear and readable — but it rewrites commits, so it must never
be used on commits other people already have, and never on main.

**Runner** — The machine that actually runs a pipeline's jobs. It
checks out code, runs tests, and may hold deployment credentials —
which is why a runner that runs untrusted pull requests must be
isolated from one that can deploy to production.

## S–T

**Secret rotation** — Replacing a secret (an API key, a token, a
password) with a new one on a schedule, or after a suspected leak.
Rotation limits the damage of a leak: a stolen key that has already
been replaced is useless. The hard part is doing it without breaking
the services that use the key.

**Trunk-based development** — A way of working where everyone commits
small changes to main (the trunk) frequently, behind feature flags,
instead of long-lived feature branches. It works well for teams that
deploy often; it needs a good pipeline, because there is no branch
review to catch mistakes.

**Two-person rule** — The practice that no single person can push a
change to production alone: a change needs an author *and* a reviewer,
and a deployment needs a separate approval. It is the organisational
version of branch protection.

## W

**Webhook** — A message a platform sends to a URL when something
happens (a push, a pull request, a release). Pipelines are often
triggered by webhooks. A webhook URL is a kind of secret: anyone who
can call it can trigger your pipeline, so it should be validated
(usually with a signed payload).
