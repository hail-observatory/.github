# AGENTS.md

Guidance for automated contributors to this repository. See
[CONTRIBUTING.md](CONTRIBUTING.md) and [GOVERNANCE.md](GOVERNANCE.md) for the
maintainer-approved contribution and decision-making process.

## Scope and confidentiality

- This is the public organization profile and community-health repository,
  not an application. Only high-level ecosystem boundaries belong here; detailed
  implementation guidance belongs in the individual repositories.
- Keep the organization profile in `profile/README.md` and default community
  documents and templates in their existing locations.
- Assume every commit, branch, issue and pull request here is public. Never
  include private repository contents, credentials, institutional data,
  unpublished results, private infrastructure details or commercial discussions.
- Do not infer a license or permission to disclose information from access to
  a repository. Preserve the stated licensing and access policy.

## Ecosystem architecture and dependency boundary

HAIL is the authoritative acquisition, storage, canonical identity, provenance,
and versioned data API layer. HAIL Local and HAIL Observatory are two
independent applications and peers: Local is an institutional analysis and
reporting toolkit; Observatory is an independently operated headless
research-analytics service with its own analytical API. The dashboard is one
consumer of that service, not the service itself.

- Both applications integrate directly with HAIL through its documented,
  versioned API and HAIL-issued immutable export contracts. A published export
  may be downloaded and replayed offline with independent identity and checksum
  pins; it is not an application-to-application handoff.
- There must be no cross-repository code dependencies among the three
  applications: no sibling checkout, source import, shared application package,
  submodule, vendored sibling implementation, build/CI dependency, or runtime
  dependency. Ordinary third-party libraries are unaffected.
- Local and Observatory must never consume each other's APIs, caches,
  analysis outputs, generated artifacts, or test fixtures. Each owns its own
  client, analysis, cache, tests, configuration, and release lifecycle.
- Where both need a common data surface or canonical metric definition, propose
  a versioned API or data-contract change in HAIL, not a dependency between
  applications. Independently implement application-specific calculations;
  independently test against HAIL's published schemas or synthetic HAIL
  responses. Do not couple deployments or require either sibling to run.
- Review architecture against these boundaries before approving changes.
  Cross-repository coordination of documented contracts is allowed; copying
  or importing application implementations is not.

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
