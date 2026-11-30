# Analysis Memo 2

CPS 5981 01, Week 02, 10 points, two pages maximum

## As a vulnerability

The finding: The application sends no Content-Security-Policy header on any page.
Named as: CWE-693, Protection Mechanism Failure. It's a missing protection rather than a flaw in the code.

## As a risk

If an attacker gets any script onto a page that a signed-in customer opens, then that script can act as that customer, and nothing on our side records that it happened.

## Which one goes in front of the manager, and why

The manager is the shop owner, Brago475, who is deciding whether the next release of the shop ships as planned or waits until the header is added.

The risk version goes in front of them. "CWE-693, Protection Mechanism Failure" tells a developer what to fix, but it does not tell the owner what they are deciding about. The risk version does: a customer's account can be used by someone else, and the shop would have no record of it. That connects to what the owner already cares about from the threat model, which is orders the shop cannot prove were genuine and refunds it cannot contest.

The vulnerability version still matters, but it belongs with the developer who adds the header. The owner needs to choose between shipping now and accepting that risk, or waiting for a fix that is small to add but needs testing so it does not break the shop's own scripts.

## What I am not sure about

I could not confirm whether files uploaded through the Complaint form are served back to other customers, which would change how easily a script gets onto a page.