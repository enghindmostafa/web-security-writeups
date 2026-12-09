# From recon to root cause: how a login form gave away a database

*This write-up is about a lab exercise from my cybersecurity diploma: a practice application built to look like a banking portal. There were no real users, no real accounts and no real data behind it.*

## Setup

The lab provided a small banking-style web application: a login page, a dashboard, a balance view and a transfer form. It ran in an isolated lab environment as an exercise in finding and reporting a web vulnerability, so I was free to test it as hard as I liked.

## What I tried

I started with passive recon. I mapped every page and form, noted which parameters each one sent, and read the responses for anything that hinted at the stack underneath: error text, cookie names, redirects, response times. Nothing I did at this stage was unusual traffic; it was the same as a normal user clicking around, only written down.

The login form stood out. Every other page sat behind it, and it was the one place that had to talk to the database to check a password. That made it the highest-value input on the site.

Then I tested the username field with basic SQL injection payloads, one at a time, watching how the response changed:

- a single quote, to see whether the input broke the query and produced an error or a different page;
- a comment sequence, to cut off whatever the query said after my input;
- a simple always-true condition, to see whether the query could be made to return a row without a valid password.

## The vulnerability

The username was being placed straight into the SQL query as text, with no handling, so my input became part of the query itself. Once the injection point was confirmed, I could shape the condition the query evaluated, and the application let me through without knowing any password.

The root cause was not the payload. It was that authentication logic was built by joining strings together, and that the code trusted the input to stay a value.

## Impact

Complete authentication bypass. In this application that meant reaching every account and every page behind the login, including the administrative views. The same input could also be used to read data out of the database directly, which means user records and password material, not just the account in front of me.

The lesson I took from it: authentication is an input handler like any other. It gets treated as special and safe because it is the front door, and that is exactly why it deserves the same scrutiny as every other parameter on the site.

## Remediation

- Use parameterised queries or prepared statements everywhere, so input is always treated as data and never as SQL.
- Never build a query by concatenating strings, in the login path least of all.
- Store passwords with a slow, salted hash, so that a database read does not hand over credentials.
- Run the application's database account with the least privilege it needs.
- Log and rate-limit failed logins, and return the same generic error whether the username exists or not.
