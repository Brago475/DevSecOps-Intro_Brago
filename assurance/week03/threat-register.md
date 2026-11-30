# Threat register

Security Requirements Specification v1.0: CPS 5981 01, Week 03

Every threat below is carried in from the Lab 2 abuse cases (`assurance/week02/abuse-cases.md`).
All six are treated as high priority, so each one must leave this lab with a requirement or a waiver.

Trust boundaries are numbered as in `assurance/week02/trust-boundaries.md`:

- **TB-1:** User's browser to Application server
- **TB-2:** Application server to User's browser
- **TB-3:** Application server to Data store
- **TB-4:** Data store to User's browser

## THREAT-01: Order price changed in the browser

- **Lab 2 source:** Case 1
- **STRIDE:** Tampering
- **Boundary crossed:** TB-1 (order details)
- **Asset:** the price recorded on an order
- **Lab 2 evidence:** not tested in Lab 2; carried in as an abuse case

## THREAT-02: Password guessing against the sign-in page

- **Lab 2 source:** Case 2
- **STRIDE:** Spoofing
- **Boundary crossed:** TB-1 (email address and password)
- **Asset:** customer accounts
- **Lab 2 evidence:** five wrong passwords in a row caused no delay, lockout, captcha or email

## THREAT-03: Review text that runs as script

- **Lab 2 source:** Case 3
- **STRIDE:** Tampering, Information disclosure
- **Boundary crossed:** TB-1 (review text in), TB-2 (page shown to other customers)
- **Asset:** other customers' signed-in sessions
- **Lab 2 evidence:** the review box puts content into pages other customers see, and no Content-Security-Policy header is sent

## THREAT-04: Staff reading customer details beyond their task

- **Lab 2 source:** Case 4
- **STRIDE:** Information disclosure
- **Boundary crossed:** TB-2 (Application server to staff member's browser)
- **Asset:** customer contact details on order records
- **Lab 2 evidence:** not tested in Lab 2. Staff do not appear on the Lab 2 diagram. This threat adds a staff member's browser as a new endpoint of TB-2, which the diagram should show in its next version.

## THREAT-05: Automated client flooding the search page

- **Lab 2 source:** Case 5
- **STRIDE:** Denial of service
- **Boundary crossed:** TB-1 (search terms)
- **Asset:** the ability of customers to place orders
- **Lab 2 evidence:** not tested in Lab 2; carried in as an abuse case

## THREAT-06: Customer denies placing an order

- **Lab 2 source:** Case 6
- **STRIDE:** Repudiation
- **Boundary crossed:** TB-1 (sign-in and order details)
- **Asset:** the record of which sign-in placed each order
- **Lab 2 evidence:** no sign-in record was visible in the interface. Server-side logs were not checked.