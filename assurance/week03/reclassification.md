# Reclassification record

Security Requirements Specification v1.0: CPS 5981 01, Week 03

Each item below started as one kind of statement and was moved to another while the
requirements were written. The test for every move was the same: can a person name the
observation that would show it violated? If yes, it is a requirement. If yes but it will
not be built now, it is a waiver. If no, it is a goal or a control.

| ID | Original statement | Moved from | Moved to | Reason | Where it went |
| --- | --- | --- | --- | --- | --- |
| RC-01 | "Every order is one the customer meant to place" (Lab 2 mission) | Requirement | Goal | No single test output shows what a customer meant. Intent cannot be observed. | Split into REQ-016 and REQ-017, which log observable facts: which sign-in placed which order |
| RC-02 | "Prove the account holder was the person placing the order" | Requirement | Goal | No server-side observation can show who was physically at the keyboard, so no test can fail. | Listed as out of scope in REQ-017 |
| RC-03 | "Staff only see what they need" | Requirement | Goal | "Need" is not defined, so no response can be shown to break it. | Split into REQ-010 (which orders) and REQ-011 (which fields), each with a 403 or a field that must be absent |
| RC-04 | "Staff shall not copy customer details off the screen" | Requirement | Control | Copying by hand or by photo happens outside the system, so no system test can observe it. | A staff policy and training control, not part of this specification. REQ-012 records each view so the scope of a leak can be measured. |
| RC-05 | "Lock the account and alert the customer after repeated failures" | Requirement | Two items | Two behaviors in one sentence: a failure would point at two places. | Lockout became REQ-004. The alert was left out at L1 and named as the L3 tradeoff (ASVS 6.3.5). |
| RC-06 | "Keep the shop available during a flood" | Requirement | Goal | "Available" has no stated bound, so no request count or response shows it failed. | Split into REQ-013 (429 after 60 searches per minute) and REQ-014 (400 for search terms over 100 characters) |
| RC-07 | "Stop floods from many addresses at once" | Requirement | Waiver | The failing observation can be stated, but it needs an outside protection service that will not be built this semester. | WAIVER-01 in `threat-requirement-matrix.md` |
| RC-08 | "Logs shall be protected" | Goal | Requirement | Too broad as written. Narrowed to one action with a visible result: a staff account tries to edit a log entry. | REQ-018, tested by TEST-LOG-04 |
| RC-09 | "Document business logic limits" (ASVS 2.1.3) | Requirement | Control | A document existing does not show the system enforcing anything. Writing it is a process step, not a system behavior. | Named as the L2 tradeoff in REQ-002 |
| RC-10 | "Document brute-force defenses" (ASVS 6.1.1) | Requirement | Control | Same reason as RC-09. The document can exist while the sign-in page still accepts unlimited guesses. | Covered by the observable behavior in REQ-004 |

## Finding from this record

Four requirements (REQ-012, REQ-016, REQ-017, REQ-018) could be stated as requirements but
had no WSTG test, because WSTG has no test category for logging. They were kept as requirements
because each has a named test with a visible failing result, rather than moved to goals.