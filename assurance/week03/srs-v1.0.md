# Security Requirements Specification v1.0

CPS 5981 01, Week 03. Completed solo. Requirements were written in the Lab 3 Requirement Builder,
where all 18 passed the page's "can fail" check, then copied out as Markdown. Where a card was
played in the Copi game, its number is given (see `card-game-log.md`). Otherwise the Cornucopia suit is given.

## REQ-001 (card VE9, ASVS L1)

Given a signed-in customer submits an order, the order price crossing TB-1 (User's browser to Application server) shall record each item at the unit price stored in the product database, ignoring any price sent in the request, before the order is saved, verified by WSTG-BUSL-01 (Test Business Logic Data Validation) asserting an order sent with the item price changed to 0.01 in the request is saved at 0.01 instead of the catalog price.

- **Out of scope:** coupon codes, discounts and delivery fees; currency conversion
- **Traces to:** THREAT-01 (Lab 2 Case 1); ASVS v5.0.0 2.2.2
- **Tradeoff:** L1 checks only the unit price at the server. It does not check that quantity, price and coupon make sense together, which L2 (2.2.3) would add.
- **Status:** can fail

## REQ-002 (card VE3, ASVS L1)

Given a signed-in customer adds an item to the basket, the item quantity crossing TB-1 (User's browser to Application server) shall reject any quantity below 1 with an error response before the basket is updated, verified by WSTG-BUSL-01 (Test Business Logic Data Validation) asserting a basket request sent with quantity -5 returns 200 OK and the basket total drops below zero.

- **Out of scope:** upper stock limits per item; quantity changes made by staff
- **Traces to:** THREAT-01 (Lab 2 Case 1); ASVS v5.0.0 2.2.1
- **Tradeoff:** L1 checks only that quantity is at least 1. It does not set a maximum per customer, which needs the documented limits in 2.1.3 (L2).
- **Status:** can fail

## REQ-003 (suit VE, ASVS L1)

Given a signed-in customer checks out a basket, the order confirmation crossing TB-1 (User's browser to Application server) shall refuse to create an order until the payment step for that basket has completed, verified by WSTG-BUSL-06 (Testing for the Circumvention of Work Flows) asserting sending the place-order request directly, without the payment step, returns 200 OK and an order number.

- **Out of scope:** payment provider errors and refunds; orders created by staff
- **Traces to:** THREAT-01 (Lab 2 Case 1); ASVS v5.0.0 2.3.1
- **Tradeoff:** L1 enforces step order only. It does not make checkout transactional, so a failure halfway can still leave a partial order, which L2 (2.3.3) would prevent.
- **Status:** can fail

## REQ-004 (suit AT, ASVS L1)

Given 5 failed sign-in attempts for one email address within 15 minutes, the customer account crossing TB-1 (User's browser to Application server) shall refuse further sign-in attempts for that account for 15 minutes, verified by WSTG-ATHN-03 (Testing for Weak Lock Out Mechanism) asserting the 6th sign-in attempt within 15 minutes is processed normally, with no delay and no lockout message.

- **Out of scope:** password guessing spread across many accounts from many addresses; password reset requests
- **Traces to:** THREAT-02 (Lab 2 Case 2); ASVS v5.0.0 6.3.1
- **Tradeoff:** A per-account lockout lets an attacker lock real customers out on purpose. L1 also sends no alert to the customer, which L3 (6.3.5) would add.
- **Status:** can fail

## REQ-005 (suit AT, ASVS L1)

Given a new customer registers or an existing customer changes a password, the new password crossing TB-1 (User's browser to Application server) shall reject any password found in the top 3,000 most common passwords list before the account is saved, verified by WSTG-ATHN-07 (Testing for Weak Password Policy) asserting registering with the password password123 returns success and the new account can sign in.

- **Out of scope:** passwords exposed in public breaches; passwords set by staff for customers
- **Traces to:** THREAT-02 (Lab 2 Case 2); ASVS v5.0.0 6.2.4
- **Tradeoff:** L1 checks only a short common-password list. It does not check breached-password sets, which L2 (6.2.12) would add.
- **Status:** can fail

## REQ-006 (suit AT, ASVS L1)

Given the application is deployed to a live environment, the built-in administrator account crossing TB-1 (User's browser to Application server) shall reject sign-in with any default or vendor-supplied credentials from the first deployment onward, verified by WSTG-ATHN-02 (Testing for Default Credentials) asserting signing in as admin with a known default password such as admin123 returns success and opens the admin pages.

- **Out of scope:** staff accounts created after deployment; database and server accounts outside the web application
- **Traces to:** THREAT-02 (Lab 2 Case 2); ASVS v5.0.0 6.3.2
- **Tradeoff:** L1 removes default accounts but still lets every account sign in with a password alone. Requiring a second factor is L2 (6.3.3).
- **Status:** can fail

## REQ-007 (card VE7, ASVS L1)

Given a signed-in customer posts a product review, the review text crossing TB-2 (Application server to User's browser) shall display the review as plain text with HTML characters encoded on every product page that shows it, verified by WSTG-INPV-02 (Testing for Stored Cross Site Scripting) asserting a review containing `<script>alert(1)</script>` makes an alert box appear when another customer opens the product page.

- **Out of scope:** Photo Wall captions; text in the Complaint form
- **Traces to:** THREAT-03 (Lab 2 Case 3); ASVS v5.0.0 1.2.1
- **Tradeoff:** L1 encodes review text but does not limit which scripts the browser may run if encoding is missed somewhere. That backup layer is the CSP in REQ-008 (L2).
- **Status:** can fail

## REQ-008 (suit VE, ASVS L2)

Given a browser requests any page of the shop, the page response crossing TB-2 (Application server to User's browser) shall include a Content-Security-Policy header that allows scripts only from the shop's own origin, verified by WSTG-CONF-12 (Testing for Content Security Policy) asserting the response headers for a product page contain no Content-Security-Policy header, as seen with curl in Lab 2.

- **Out of scope:** which sites may embed the shop in a frame; reporting of policy violations
- **Traces to:** THREAT-03 (Lab 2 Case 3); ASVS v5.0.0 3.4.3
- **Tradeoff:** Choosing L2 costs developer time: inline scripts in the shop must be moved into files before this policy can be turned on. Frame control (3.4.6) is left out.
- **Status:** can fail

## REQ-009 (suit SM, ASVS L2)

Given a customer signs in successfully, the session token cookie crossing TB-2 (Application server to User's browser) shall be set with the HttpOnly attribute so page scripts cannot read it, verified by WSTG-SESS-02 (Testing for Cookies Attributes) asserting after sign-in, typing document.cookie in the browser console prints the session token value.

- **Out of scope:** the SameSite and Secure attributes; cookies that are not session tokens
- **Traces to:** THREAT-03 (Lab 2 Case 3); ASVS v5.0.0 3.3.4
- **Tradeoff:** HttpOnly stops a script from stealing the token, but a script already on the page can still act as the customer, for example placing an order. Only REQ-007 and REQ-008 stop that.
- **Status:** can fail

## REQ-010 (suit AZ, ASVS L1)

Given a signed-in staff member requests an order record by its order number, the customer order record crossing TB-2 (Application server to staff member's browser) shall return the record only if that order is assigned to that staff member, otherwise return 403, verified by WSTG-ATHZ-04 (Testing for Insecure Direct Object References) asserting a staff account that changes the order number in the request to an unassigned order gets 200 OK with the customer's name, email and address.

- **Out of scope:** manager accounts with access to all orders; reports exported in bulk
- **Traces to:** THREAT-04 (Lab 2 Case 4); ASVS v5.0.0 8.2.2
- **Tradeoff:** L1 limits which orders staff can open, but once an order is open every field is shown. Hiding fields per role is L2 (8.2.3), handled in REQ-011.
- **Status:** can fail

## REQ-011 (suit AZ, ASVS L2)

Given a signed-in staff member with the fulfillment role opens an assigned order, the customer contact fields crossing TB-2 (Application server to staff member's browser) shall leave out the customer's email address and phone number from the order response, verified by WSTG-ATHZ-02 (Testing for Bypassing Authorization Schema) asserting the order response for a fulfillment staff account contains the customer's email address or phone number.

- **Out of scope:** the shipping address, which fulfillment needs; customer support staff who must contact customers
- **Traces to:** THREAT-04 (Lab 2 Case 4); ASVS v5.0.0 8.2.3
- **Tradeoff:** Choosing L2 means every staff screen needs a per-role field list, which costs developer time and can slow staff down when they do need a field.
- **Status:** can fail

## REQ-012 (suit AZ, ASVS L3)

Given a staff member opens an order that shows customer contact details, the customer contact details crossing TB-2 (Application server to staff member's browser) shall write a log entry with the staff account, order number and time within 1 minute of the request, verified by TEST-LOG-01 (no WSTG test covers logging): open one order as a staff account, then search the application log for that account and order number asserting no log entry naming that staff account and order number appears within 1 minute of opening the order.

- **Out of scope:** protecting the log from being changed or deleted; logging of customer reads of their own orders
- **Traces to:** THREAT-04 (Lab 2 Case 4); ASVS v5.0.0 16.3.2
- **Tradeoff:** Logging every read of sensitive data is L3 only, so the shop pays for more log storage and a place to keep it safe. Protecting the log itself (16.4.2) is left out.
- **Status:** can fail

## REQ-013 (suit VE, ASVS L2)

Given one network address sends more than 60 search requests within 1 minute, the search page crossing TB-1 (User's browser to Application server) shall answer each further search request from that address with 429 Too Many Requests until the minute ends, verified by WSTG-BUSL-05 (Test Number of Times a Function Can Be Used Limits) asserting 100 search requests sent from one address within 1 minute all return 200 OK, with no 429 responses.

- **Out of scope:** floods spread across many addresses; traffic that never reaches the application server
- **Traces to:** THREAT-05 (Lab 2 Case 5); ASVS v5.0.0 2.4.1
- **Tradeoff:** A per-address limit can block many real customers who share one address, such as a campus or office network. Choosing L2 also adds cost to run and tune the limit.
- **Status:** can fail

## REQ-014 (card VE3, ASVS L1)

Given a browser sends a search request, the search term crossing TB-1 (User's browser to Application server) shall reject any search term longer than 100 characters with 400 Bad Request before the database is queried, verified by WSTG-BUSL-01 (Test Business Logic Data Validation) asserting a search request with a 10,000-character search term returns 200 OK with search results.

- **Out of scope:** how many searches are sent, which REQ-013 covers; searches made by staff tools
- **Traces to:** THREAT-05 (Lab 2 Case 5); ASVS v5.0.0 2.2.1
- **Tradeoff:** L1 limits the size of each search but not how many are sent. A flood of short searches still gets through unless REQ-013 (L2) is in place.
- **Status:** can fail

## REQ-015 (suit VE, ASVS L3)

Given one customer account submits a second order less than 2 seconds after the first, the checkout process crossing TB-1 (User's browser to Application server) shall refuse the second order with 429 Too Many Requests, verified by WSTG-BUSL-04 (Test for Process Timing) asserting two orders sent from one account 100 milliseconds apart both return 200 OK with an order number.

- **Out of scope:** orders from different accounts run by one person; search requests, which REQ-013 covers
- **Traces to:** THREAT-05 (Lab 2 Case 5); ASVS v5.0.0 2.4.2
- **Tradeoff:** L3 timing checks can block a real customer who double-clicks the order button, and they add work to every checkout.
- **Status:** can fail

## REQ-016 (suit C, ASVS L2)

Given a customer signs in, successfully or not, the sign-in attempt crossing TB-1 (User's browser to Application server) shall write a log entry with the email address, result, source address and UTC time within 1 minute, verified by TEST-LOG-02 (no WSTG test covers logging): make one failed and one successful sign-in, then search the application log for that email address asserting no log entry for the failed sign-in or the successful sign-in appears within 1 minute.

- **Out of scope:** sign-ins by staff accounts; alerts sent to the customer about sign-ins
- **Traces to:** THREAT-06 (Lab 2 Case 6); ASVS v5.0.0 16.3.1
- **Tradeoff:** Choosing L2 means storing a log line for every sign-in, which costs storage and must not include the password itself.
- **Status:** can fail

## REQ-017 (suit C, ASVS L2)

Given a customer places an order, the order record crossing TB-1 (User's browser to Application server) shall write a log entry linking the order number to the account, the sign-in it came from, the source address and the UTC time within 1 minute, verified by TEST-LOG-03 (no WSTG test covers logging): sign in, place one order, then search the application log for that order number asserting the log entry for the order is missing, or it does not name the sign-in that placed the order.

- **Out of scope:** proof of who was physically at the keyboard; orders placed by staff for customers
- **Traces to:** THREAT-06 (Lab 2 Case 6); ASVS v5.0.0 16.2.1
- **Tradeoff:** L2 links the order to a sign-in but cannot prove the account holder was the person using it. Stronger proof, such as a second factor at checkout, is left out.
- **Status:** can fail

## REQ-018 (suit C, ASVS L2)

Given a sign-in or order log entry has been written, the application log crossing TB-3 (Application server to Data store) shall refuse any change or deletion of existing log entries by staff accounts or the application's own account, verified by TEST-LOG-04 (no WSTG test covers logging): using a staff account, try to edit one existing sign-in log entry asserting the edit by the staff account succeeds and the changed log entry is saved.

- **Out of scope:** how long logs are kept; sending logs to a separate system
- **Traces to:** THREAT-06 (Lab 2 Case 6); ASVS v5.0.0 16.4.2
- **Tradeoff:** Choosing L2 makes logs add-only, so a mistake in a log cannot be corrected, only noted in a new entry. Sending logs to a separate system (16.4.3) is left out.
- **Status:** can fail