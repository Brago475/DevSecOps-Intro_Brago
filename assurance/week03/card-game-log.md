# Card game log

CPS 5981 01, Week 03

**Game:** Copi, Cornucopia Web edition, all six suits dealt, no companion suits
**Session name:** CPS 5981 Lab 3 Juice Shop
**Players:** played solo across three seats (ff, jj, j2), 25 cards each
**Played:** one round, suit led: Data validation & encoding

Each card was argued against the Lab 2 data-flow diagram (`assurance/week02/dfd-v1.0.mmd`).

## Round 1: Data validation & encoding

| Card | Seat | Threat on the card | Applies? | Reason, for this system | Threat | Requirements |
| --- | --- | --- | --- | --- | --- | --- |
| VE3 | ff | Malicious data gets in because format, type, range, size or length is not checked | Yes | A basket quantity of -5 and a 10,000-character search term both cross TB-1 with no stated check | THREAT-01, THREAT-05 | REQ-002, REQ-014 |
| VE7 | jj | Special payloads get past validation through encoding tricks or missing canonicalization | Yes | Review text encoded so a filter misses a script tag would still run on other customers' product pages | THREAT-03 | REQ-007 |
| VE9 | j2 | Validation can be bypassed because validation failures are not rejected | Yes | If only the browser checks the price, the server still accepts a changed price | THREAT-01 | REQ-001 |

## Cards not reached

Only one round was played. Requirements for the other threats were written from the Lab 2
abuse cases and are labeled with the Cornucopia suit that covers them (AT, SM, AZ, C, and VE for
the remaining validation requirements) instead of a specific card number.