# Single sign-on handoff

![Single sign-on handoff diagram](../diagrams/sso-handoff.png)

## Purpose
Let a visitor who is already signed in on one site move to a second site without typing a password again, while keeping each site in control of its own sessions.

## How it works
1. The visitor clicks a link on Site A that leads to Site B.
2. Site A creates a **signed handoff token**: a small message that says who the visitor is, signed so it cannot be forged, valid for seconds, and usable once.
3. The visitor's browser carries the token.
4. The browser shows the token to Site B.
5. Site B **checks the signature, the expiry and that the token has not been used before**.
6. If all three pass, Site B starts its own new session for the visitor.

This page shows the pattern only. It contains no addresses, keys or real settings.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Token is copied | Someone reuses it to sign in | Single use and a very short life |
| Signature is forged | Site B trusts a fake token | Site B verifies with a key only Site A can sign with |
| Token leaks in a log | A readable token sits in a log file | Keep tokens out of logs, and keep them short-lived so a leak expires quickly |
| Clocks differ | Good tokens are rejected | Allow a small tolerance and monitor rejections |
| Redirect abuse | A link sends visitors somewhere unsafe | Only hand off to sites on an approved list |

## Trade-offs
- **Short life** is safer but means a slow visitor may have to start again.
- **Sharing a sign-in across sites** is convenient, but a break in Site A's sign-in now affects Site B too.
- **Each site keeps its own session**, which is more work than one shared login but limits the damage if one site is compromised.

## Related decision
[0001 A short-lived signed handoff instead of a shared login](../docs/decisions/0001-signed-handoff-not-shared-login.md)
