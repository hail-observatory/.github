# AGENTS.md

Guidance for automated contributors to this repository. See
[CONTRIBUTING.md](CONTRIBUTING.md) and [GOVERNANCE.md](GOVERNANCE.md) for the
maintainer-approved contribution and decision-making process.

## Scope and confidentiality

- This is the public organization profile and community-health repository,
  not an application or a source of repository-specific technical guidance.
- Keep the organization profile in `profile/README.md` and default community
  documents and templates in their existing locations.
- Assume every commit, branch, issue and pull request here is public. Never
  include private repository contents, credentials, institutional data,
  unpublished results, private infrastructure details or commercial discussions.
- Do not infer a license or permission to disclose information from access to
  a repository. Preserve the stated licensing and access policy.

## Changes and verification

- Check related issues and pull requests first; use a focused branch and pull
  request, not direct changes to the default branch.
- Keep organization-wide guidance consistent with the existing contribution,
  conduct, governance, support and security documents. Repository-specific
  commands and architecture belong in each application repository.
- Check Markdown formatting, relative links and template structure; run
  `git diff --check` against the intended base. There is no application test
  suite in this repository. Record the actual verification in the PR template.
- Follow [SECURITY.md](SECURITY.md) for vulnerability reporting. Never put
  vulnerability details in public issues, pull requests or agent logs.
- Changes to licensing, visibility, permissions, security policy, releases or
  organization settings require an explicit maintainer decision. Do not
  weaken safeguards to make an automated check pass.

Keep changes small, address review feedback and verify the final pull request
head before claiming completion. If a required check or reviewer is unavailable,
state that limitation clearly.
