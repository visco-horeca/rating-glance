# AGENTS.md

Instructions for AI coding agents working in this repository. The conventions
themselves live in
[CONTRIBUTING.md](https://github.com/visco-horeca/.github/blob/master/CONTRIBUTING.md);
what follows is the subset agents get wrong.

## Before you change anything

Find out whether the person you are working for has write access here. If
`git push` is refused they are a reader, so write up what you found as an issue
and leave the branch alone.

Work from an issue. If none covers what you are about to do, write the issue
and stop there.

## Scope

Change what the issue asks for and leave the rest alone. No renames in passing,
no reformatting of files you had no other reason to touch, no reordered
imports, no dependency bumps as a side effect.

One concern per branch and per pull request. A diff that carries a fix and a
refactor together cannot be reviewed or reverted as either one.

Adding a dependency is a proposal, so make it in the issue with the reason.

## Things that look untidy and are deliberate

Where this repository has a Dockerfile, the Node version is pinned to the one
that image uses. A difference between CI and the image is a real difference, so
do not raise it here alone.

Third-party actions are pinned to a full commit SHA with the version in a
trailing comment. Keep the SHA; Dependabot moves these pins.

Merges are gated by the jobs listed in required status checks. A job added to a
workflow and nowhere else gates nothing, so add it in the same pull request.

## Pull requests

Branches are `feat/short-description`, `fix/short-description` or
`chore/short-description`. Commit messages follow Conventional Commits.

Run whatever tests this repository has before opening one, and say in the
description what you ran. If you could not run them, write that instead of
wording that implies you did.

Keep the diff small enough for one person to read in a sitting. Split the work
when it is not.

## Never

Commit secrets, tokens, `.env` files, customer data or guest data. Secret
scanning reads full history, so a leak means rotating the credential rather
than reverting the commit.

State that something works when you have not watched it work.
