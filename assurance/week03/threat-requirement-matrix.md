# Threat-to-requirement matrix

Security Requirements Specification v1.0: CPS 5981 01, Week 03

Every Lab 2 abuse case is traced forward to requirements and tests, or to a waiver.
Threat details are in `threat-register.md`. Requirements are in `srs-v1.0.md`.
Tests are in `acceptance-criteria.md`.

## Threats to dispositions

| Threat | Lab 2 case | STRIDE | Requirements | Waiver | Disposition |
| --- | --- | --- | --- | --- | --- |
| THREAT-01 | Case 1 | Tampering | REQ-001, REQ-002, REQ-003 | None | Mitigated by requirements |
| THREAT-02 | Case 2 | Spoofing | REQ-004, REQ-005, REQ-006 | None | Mitigated by requirements |
| THREAT-03 | Case 3 | Tampering, Information disclosure | REQ-007, REQ-008, REQ-009 | None | Mitigated by requirements |
| THREAT-04 | Case 4 | Information disclosure | REQ-010, REQ-011, REQ-012 | None | Mitigated by requirements |
| THREAT-05 | Case 5 | Denial of service | REQ-013, REQ-014, REQ-015 | WAIVER-01 | Single-address floods mitigated; floods from many addresses waived |
| THREAT-06 | Case 6 | Repudiation | REQ-016, REQ-017, REQ-018 | None | Mitigated by requirements |

## Requirements to threats and tests

| Requirement | Traces to | ASVS v5.0.0 | Level | Test |
| --- | --- | --- | --- | --- |
| REQ-001 | THREAT-01 | 2.2.2 | L1 | WSTG-BUSL-01 |
| REQ-002 | THREAT-01 | 2.2.1 | L1 | WSTG-BUSL-01 |
| REQ-003 | THREAT-01 | 2.3.1 | L1 | WSTG-BUSL-06 |
| REQ-004 | THREAT-02 | 6.3.1 | L1 | WSTG-ATHN-03 |
| REQ-005 | THREAT-02 | 6.2.4 | L1 | WSTG-ATHN-07 |
| REQ-006 | THREAT-02 | 6.3.2 | L1 | WSTG-ATHN-02 |
| REQ-007 | THREAT-03 | 1.2.1 | L1 | WSTG-INPV-02 |
| REQ-008 | THREAT-03 | 3.4.3 | L2 | WSTG-CONF-12 |
| REQ-009 | THREAT-03 | 3.3.4 | L2 | WSTG-SESS-02 |
| REQ-010 | THREAT-04 | 8.2.2 | L1 | WSTG-ATHZ-04 |
| REQ-011 | THREAT-04 | 8.2.3 | L2 | WSTG-ATHZ-02 |
| REQ-012 | THREAT-04 | 16.3.2 | L3 | TEST-LOG-01 (no WSTG test) |
| REQ-013 | THREAT-05 | 2.4.1 | L2 | WSTG-BUSL-05 |
| REQ-014 | THREAT-05 | 2.2.1 | L1 | WSTG-BUSL-01 |
| REQ-015 | THREAT-05 | 2.4.2 | L3 | WSTG-BUSL-04 |
| REQ-016 | THREAT-06 | 16.3.1 | L2 | TEST-LOG-02 (no WSTG test) |
| REQ-017 | THREAT-06 | 16.2.1 | L2 | TEST-LOG-03 (no WSTG test) |
| REQ-018 | THREAT-06 | 16.4.2 | L2 | TEST-LOG-04 (no WSTG test) |

Every requirement traces back to one threat and forward to one named test. No requirement is an orphan.

**Finding:** four requirements (REQ-012, REQ-016, REQ-017, REQ-018) have no WSTG test, because WSTG has
no test category for logging. Each uses a named test instead. This is recorded as a gap, not hidden.

## WAIVER-01

- **Threat:** THREAT-05, a flood of search requests sent from many network addresses at once. REQ-013 limits one address at a time and does not stop this.
- **Why not, today:** stopping a flood from many addresses needs an outside protection service in front of the shop. That costs money and setup time, which was traded against the low exposure of this deployment.
- **Approver:** James W. Mardi, who deployed and runs this Juice Shop instance
- **Duration:** until December 21, 2026, the end of the Fall 2026 semester
- **Compensating control:** the shop listens only on 127.0.0.1:3000 and is reached only through SSH port forwarding, so no outside client can send it traffic. REQ-013 and REQ-014 still limit any single address.
- **Expiry condition:** the shop is made reachable from any address other than 127.0.0.1, or the semester ends, whichever comes first
- **Written by / date:** James W. Mardi, November 29, 2026