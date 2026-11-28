# Security policy

## Reporting a vulnerability

Please don't open a public issue for a security problem. Report it privately instead: **[Report a vulnerability](https://github.com/jamalsjones/security-games/security/advisories/new)**. Only you and I can see the report.

Tell me what you found, how to reproduce it (a sample input is ideal), and what you think an attacker could do with it.

I maintain this on my own, so I can't promise a fixed response time. I'll reply, keep you posted while I work on a fix, and credit you in the advisory unless you'd rather I didn't.

## Supported versions

Only the latest commit on `main`. That's also what the hosted page at [https://jamalsjones.github.io/security-games/](https://jamalsjones.github.io/security-games/) runs. Fixes aren't backported.

## In scope

- Anything that makes the hosted page run script it shouldn't, or send data anywhere (the games have no backend, accounts or tracking)
- A vulnerable dependency that ends up in the built site
- Something a game teaches that's wrong in a way that would leave someone less secure, such as a token the Token Inspector passes that RFC 9068 says to reject

## Out of scope

- Cheating, or editing your personal bests in local storage. They only live in your browser.
- Bugs in the games themselves. Open an ordinary issue for those.
