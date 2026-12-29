# Claude review for ARS-Codex maintainers

[Claude PR review](workflows/claude-pr-review.yml) provides the Claude portion of
a review. Codex maintains this distribution and Gemini reviews the same revision
separately. Only the maintainer decides whether to merge. A successful run means
the selected operation completed. Even a clean report covers only the supplied
diff.

This workflow is separate from the distributed skills and the upstream ARS
maintenance process. Installing the plugin does not activate it.

## One-time setup

1. After the workflow reaches `main`, use **Settings → Environments** to create
   `ars-review`. Restrict deployment branches to the branch `main` with no tag
   rules. Preflight works without a model credential.
2. For live reviews, set exactly one environment secret. Use
   `ANTHROPIC_API_KEY` with a dedicated budget or `CLAUDE_CODE_OAUTH_TOKEN`
   with a supported subscription. Avoid repository or organization secrets
   under these names. They could be inherited even if the environment is empty.
   See [Claude authentication](https://code.claude.com/docs/en/github-actions).
3. Keep the built-in workflow token at `pull-requests: read`. The pinned
   [Action](https://github.com/anthropics/claude-code-action/releases/tag/v1.0.298)
   receives that token explicitly. No personal access token, Claude GitHub App
   installation, or OIDC grant is needed for this path.

## Review one revision

Only the repository owner can start or rerun the job from `main`. A fork PR
is eligible when its base is this public repository's `main`. The workflow
reads the PR and the diff between its two commits through GitHub's API. It never
checks out or executes the PR.

1. Select an open, non-draft PR. In **Actions → Claude PR review → Run
   workflow**, select `main`, enter the PR number and exact PR head commit,
   and leave **Send this public diff…** unchecked. This default validates the
   diff and shows the two SHAs, file count, encoded size, a SHA-256 over both
   SHAs and the diff, and a link to the diff. It makes no model call.
2. Read the diff through that link, not on the PR page. The link stays on the
   two commits that the preflight checked, even if the PR changes. Exclude
   sensitive material, private security reports, credentials and manuscript
   data. There is no automatic redaction. The diff is untrusted, including
   instructions embedded in text files.
3. To request a review, dispatch again with the same inputs, check the box and
   enter that SHA-256. If the diff or either commit differs from the preflight,
   the run stops before it calls Claude. Otherwise it sends the public diff
   and both SHAs to Anthropic. Workflow logs and the summary are public.
   Sonnet is limited to three turns and the job has an eight-minute timeout.
   The USD 1 CLI budget uses an estimate and actual charges can exceed it.
   See [CLI limits](https://code.claude.com/docs/en/cli-reference).
4. Read the Traditional Chinese run summary for up to three findings and
   coverage limits. Control and format characters appear as codes such
   as `[U+200D]`, except tabs and line breaks, which become spaces. Verify each
   finding. Obtain Gemini's assessment of the same SHA separately. If either
   revision changes, discard the old report. This workflow has no PR comment, approval, branch update or merge step.

The CLI equivalent for preflight uses an open PR number in place of `123` and
its full head commit in place of the zeros.

```sh
repo=Imbad0202/academic-research-skills-codex
pr=123
head=0000000000000000000000000000000000000000
gh workflow run claude-pr-review.yml --repo "$repo" --ref main \
  -f pr="$pr" -f head="$head" -f send_to_claude=false
```

To opt in, read the diff through the link in the preflight summary. Then run the
last command again with the same `head`, change `send_to_claude=false` to
`send_to_claude=true` and add `-f preflight_sha256=<the SHA-256 it shows>`. If the
run stops because the PR differs from the preflight, start again from step 1. The
diff may contain text that you have not read.

## Interpreting failures

- `NOT_RUN` means no usable review. Check the revision, credentials and scope.
  Binary or non-UTF-8 diffs, mismatched file counts, more than 30 changed
  files, or more than 80,000 bytes of ASCII-encoded JSON require a separate
  review. A diff with very many quotation marks or backslashes can be refused
  below that size. File counts alone cannot establish completeness of every
  hunk. Use the existing scoped review process for large sync PRs.
- `STALE` means the base, head or PR eligibility changed before publication.
  Inspect the current PR before requesting a fresh review.
- `INVALID`, a failed job, or a missing report gives no review conclusion.
  Do not treat a skipped or preflight-only job as sign-off.

## Local verification

From a trusted checkout, use actionlint and Python with pytest and PyYAML.
The tests run the workflow's two Python steps with synthetic GitHub responses.
They do not call a provider or start a hosted runner.

```sh
actionlint .github/workflows/claude-pr-review.yml
python3 -m pytest -q .github/tests/test_claude_pr_review.py
```
