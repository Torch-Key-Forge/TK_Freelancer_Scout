# Security

## Current security boundary

Torch & Key Freelancer Scout is a small read-only integration that consumes a Freelancer OAuth token at runtime. Credentials are not intended to be stored in the repository.

## Credential exposure

If a Freelancer OAuth token or other credential is exposed, revoke or rotate it through the relevant provider before doing anything else. Do not paste the credential into a GitHub issue, pull request, commit, screenshot, or log.

## Reporting

This repository does not currently publish a dedicated private security contact or claim a verified private vulnerability-reporting channel.

Do **not** disclose secrets or exploit details in a public issue. Public GitHub Issues may be used only for sanitized, non-sensitive security hardening questions that can be discussed safely in public.

A dedicated private reporting route remains a repository governance gap and should be established before this project is presented as having a complete public security-support surface.

## Supported state

The current public implementation is an early read-only integration on the default branch. No packaged release or long-term support version is currently declared.

## Out of scope claims

This policy does not claim security review, penetration testing, production certification, or support for write-capable marketplace actions.
