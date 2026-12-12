# Vortex Researcher Network — Registry Specification v0.1

## Purpose
A voluntary directory for coordinating authorized defensive research and recording contributions. Directory membership is not authorization to access or test any target.

## Profile model
Store only the minimum needed for collaboration:
- stable researcher handle or pseudonym;
- capability tags (secure coding review, dependency audit, log analysis, privacy review);
- verification state and method/date of verification;
- permitted project scopes, each linked to a separate owner authorization;
- contribution references and review outcomes;
- public contact channel chosen by the researcher.

Do not store passwords, private keys, recovery codes, government identifiers, home addresses, precise location, private messages, or unrelated personal data. Never publish a person's identity or contact details without explicit consent.

## Authorization model
Authorization is scoped to an owner, target, method, and time window. It is revocable and expires automatically. A verified profile, skill badge, prior contribution, or network membership never grants blanket access. A new target or method requires new approval.

## Contribution lifecycle
PROPOSED -> REVIEWED -> ACCEPTED | DECLINED

Each contribution records a non-sensitive summary, repository or evidence reference, content hash when applicable, reviewer handle, decision reason, and timestamp. Corrections are appended as new events.

## Governance
- least privilege and default deny;
- two-person review for high-impact policy changes;
- conflict-of-interest disclosure;
- appeal path for declined contributions;
- documented retention and deletion windows for profile data;
- incident reporting and suspension of compromised accounts;
- no public ranking based on volume alone.

## Safety boundary
The network supports defensive research, secure configuration, vulnerability coordination within approved scope, and responsible disclosure. It does not coordinate unauthorized access, credential theft, evasion, persistence, destructive activity, malware distribution, or harassment.

## Status
This is a specification, not an operating researcher directory. No researcher identities have been imported and no verification status is claimed.
