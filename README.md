# Torch & Key Freelancer Scout

![Torch & Key Freelancer Scout emblem](assets/TK_Freelancer_Scout.png)

> Bounded opportunity intelligence for human-reviewed freelance project intake.

Torch & Key Freelancer Scout is an internal business-development aid for Torch & Key's freelance services work. It helps a human operator discover and review potentially suitable Freelancer projects. The Scout is not a marketplace, bidding bot, or autonomous contracting agent.

## Current public state

This repository is **public** and is the current public informational home for the early read-only Scout implementation.

Current maturity: **early read-only integration**. Human review is mandatory. No automated marketplace action is authorized.

The repository does not currently declare a packaged release, and no GitHub CI status is claimed here. The source includes offline boundary tests that can be run locally with the verification command below.

No repository license is currently declared or detected. Do not infer reuse or redistribution rights from public visibility alone. Any licensing change remains a separate owner decision.

## Initial capability boundary

The initial Scout is read-only. It may:

- search active project listings;
- retrieve project details needed for qualification;
- organize opportunities for human review; and
- prepare non-binding bid/no-bid recommendations.

It may not:

- place or withdraw bids;
- send or read messages;
- accept awards or projects;
- create, release, dispute, or otherwise manage milestones;
- modify account, profile, project, contest, or financial data; or
- take any contractual or financial action.

Any future capability beyond read-only retrieval requires explicit authorization from CJ before each action surface is enabled. A recommendation is not authorization.

## Evidence for the read-only boundary

`src/freelancer_scout.py` exposes one marketplace operation: search active projects. The implementation constructs an HTTP `GET` to the active-project endpoint and restricts the API base to Freelancer production or sandbox hosts.

`tests/test_read_only_boundary.py` checks that the search uses `GET`, targets the active-project endpoint, rejects unapproved API hosts, and enforces the bounded result limit.

These repository tests are evidence of the intended implementation boundary; they are not a claim that a current CI run has passed.

## Business model

Torch & Key earns revenue by completing freelance projects for clients. The Scout supports opportunity discovery and project intake; it is not sold as a service, and Freelancer data is not resold, redistributed, or monetized.

## Data and privacy

The public sample requests only the data needed to return matching active projects. Credentials are supplied at runtime and must never be committed. The sample prints API responses to standard output and does not create a local database, analytics stream, or evidence archive. See [PRIVACY.md](PRIVACY.md).

## Fastest first value

Run the bounded read-only sample from the repository root:

```powershell
$env:FLN_OAUTH_TOKEN = "your-local-token"
python .\src\freelancer_scout.py --query "data extraction" --limit 10
```

Use a Freelancer sandbox credential and `--sandbox` for development. Never paste a token into source code, issues, logs, screenshots, or commits.

## Verification

Run the offline boundary checks with:

```powershell
python -m unittest discover -s tests -v
```

## Support and security

For ordinary usage questions and non-sensitive defects, see [SUPPORT.md](SUPPORT.md).

For security-sensitive handling rules, credential exposure guidance, and the current reporting limitation, see [SECURITY.md](SECURITY.md).

## Application home

The concise reviewer-facing application description is in [index.md](index.md).

## Limitations

- The current implementation is Freelancer-specific; no neutral multi-marketplace core or additional target adapter is claimed by this repository.
- No multi-target portability proof is claimed.
- No packaged release or verified GitHub CI run is claimed by this README.
- No license is currently declared by this repository.

## Status

**Early read-only integration · public repository · human review required · no automated marketplace action authorized.**
