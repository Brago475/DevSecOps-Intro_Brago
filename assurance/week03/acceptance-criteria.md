# Acceptance criteria

Security Requirements Specification v1.0: CPS 5981 01, Week 03

For each requirement: the named test, how to run it, what a pass looks like, and the observation
that shows the requirement is violated. WSTG IDs refer to the OWASP Web Security Testing Guide.
WSTG has no test category for logging, so REQ-012 and REQ-016 to REQ-018 use named tests
(TEST-LOG-01 to TEST-LOG-04) written for this specification. That gap is recorded as a finding.

## THREAT-01: Order price changed in the browser

### REQ-001
- **Test:** WSTG-BUSL-01 (Test Business Logic Data Validation)
- **How to run:** place an order, change the item price to 0.01 in the request before it is sent, then open the saved order.
- **Passes when:** the saved order shows the catalog price.
- **Violated when:** the saved order shows 0.01 instead of the catalog price.

### REQ-002
- **Test:** WSTG-BUSL-01 (Test Business Logic Data Validation)
- **How to run:** send a basket request with quantity -5.
- **Passes when:** the request is refused with an error and the basket does not change.
- **Violated when:** the request returns 200 OK and the basket total drops below zero.

### REQ-003
- **Test:** WSTG-BUSL-06 (Testing for the Circumvention of Work Flows)
- **How to run:** fill a basket, skip the payment step, and send the place-order request directly.
- **Passes when:** the request is refused and no order is created.
- **Violated when:** the request returns 200 OK and an order number.

## THREAT-02: Password guessing against the sign-in page

### REQ-004
- **Test:** WSTG-ATHN-03 (Testing for Weak Lock Out Mechanism)
- **How to run:** make 5 failed sign-in attempts for one email address, then a 6th attempt within 15 minutes.
- **Passes when:** the 6th attempt is refused with a lockout message.
- **Violated when:** the 6th attempt is processed normally, with no delay and no lockout message.

### REQ-005
- **Test:** WSTG-ATHN-07 (Testing for Weak Password Policy)
- **How to run:** register a new account with the password password123.
- **Passes when:** registration is refused because the password is too common.
- **Violated when:** registration succeeds and the new account can sign in.

### REQ-006
- **Test:** WSTG-ATHN-02 (Testing for Default Credentials)
- **How to run:** sign in as admin with a known default password such as admin123.
- **Passes when:** the sign-in is refused.
- **Violated when:** the sign-in succeeds and the admin pages open.

## THREAT-03: Review text that runs as script

### REQ-007
- **Test:** WSTG-INPV-02 (Testing for Stored Cross Site Scripting)
- **How to run:** post a review containing `<script>alert(1)</script>`, then open the product page as a different customer.
- **Passes when:** the review shows the text exactly as typed and nothing runs.
- **Violated when:** an alert box appears.

### REQ-008
- **Test:** WSTG-CONF-12 (Testing for Content Security Policy)
- **How to run:** request a product page with curl and read the response headers.
- **Passes when:** a Content-Security-Policy header is present and allows scripts only from the shop's own origin.
- **Violated when:** no Content-Security-Policy header is present. This was the result in Lab 2.

### REQ-009
- **Test:** WSTG-SESS-02 (Testing for Cookies Attributes)
- **How to run:** sign in, open the browser console, and type `document.cookie`.
- **Passes when:** the session token does not appear in the output.
- **Violated when:** the session token value is printed.

## THREAT-04: Staff reading customer details beyond their task

### REQ-010
- **Test:** WSTG-ATHZ-04 (Testing for Insecure Direct Object References)
- **How to run:** signed in as a staff account, change the order number in the request to an order not assigned to that account.
- **Passes when:** the request returns 403.
- **Violated when:** the request returns 200 OK with the customer's name, email and address.

### REQ-011
- **Test:** WSTG-ATHZ-02 (Testing for Bypassing Authorization Schema)
- **How to run:** signed in as a fulfillment staff account, open an assigned order and read the response.
- **Passes when:** the response contains the shipping address but no email address or phone number.
- **Violated when:** the response contains the customer's email address or phone number.

### REQ-012
- **Test:** TEST-LOG-01 (named test; no WSTG test covers logging)
- **How to run:** open one order as a staff account, then search the application log for that account and order number.
- **Passes when:** a log entry naming the staff account, order number and time appears within 1 minute.
- **Violated when:** no such log entry appears within 1 minute.

## THREAT-05: Automated client flooding the search page

### REQ-013
- **Test:** WSTG-BUSL-05 (Test Number of Times a Function Can Be Used Limits)
- **How to run:** send 100 search requests from one address within 1 minute.
- **Passes when:** requests after the 60th return 429 Too Many Requests.
- **Violated when:** all 100 requests return 200 OK, with no 429 responses.

### REQ-014
- **Test:** WSTG-BUSL-01 (Test Business Logic Data Validation)
- **How to run:** send a search request with a 10,000-character search term.
- **Passes when:** the request returns 400 Bad Request.
- **Violated when:** the request returns 200 OK with search results.

### REQ-015
- **Test:** WSTG-BUSL-04 (Test for Process Timing)
- **How to run:** send two orders from one account 100 milliseconds apart.
- **Passes when:** the second order is refused with 429 Too Many Requests.
- **Violated when:** both orders return 200 OK with an order number.

## THREAT-06: Customer denies placing an order

### REQ-016
- **Test:** TEST-LOG-02 (named test; no WSTG test covers logging)
- **How to run:** make one failed and one successful sign-in, then search the application log for that email address.
- **Passes when:** both sign-ins appear with email address, result, source address and UTC time within 1 minute.
- **Violated when:** either sign-in has no log entry within 1 minute.

### REQ-017
- **Test:** TEST-LOG-03 (named test; no WSTG test covers logging)
- **How to run:** sign in, place one order, then search the application log for that order number.
- **Passes when:** the entry links the order number to the account, the sign-in, the source address and the UTC time.
- **Violated when:** the entry is missing, or it does not name the sign-in that placed the order.

### REQ-018
- **Test:** TEST-LOG-04 (named test; no WSTG test covers logging)
- **How to run:** using a staff account, try to edit one existing sign-in log entry.
- **Passes when:** the edit is refused and the entry is unchanged.
- **Violated when:** the edit succeeds and the changed entry is saved.