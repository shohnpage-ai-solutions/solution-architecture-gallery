# Access gate pattern

![Access gate pattern diagram](../diagrams/access-gate-pattern.png)

## Purpose
Protect a private page so that its real content is never served to someone without the password, not even through "view source".

**This is a pattern only.** It contains no passwords, keys, addresses or settings.

## How it works
1. The server stores the content **already scrambled** (encrypted). It never holds the readable version.
2. A visitor opens the **gate page**, which has no readable content, only a password box.
3. The visitor's browser **derives a key from the password** using a standard, slow method that makes guessing expensive.
4. The browser **unscrambles the content** with that key. If the password is wrong, nothing readable appears.
5. Optionally, the browser remembers the device by keeping the derived key, never the password.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Weak password | Someone guesses it | Long, random password and a slow key-derivation method |
| Shared password | One leak exposes the page for everyone | Change the password and re-scramble the content when someone leaves |
| Remembered device is lost | A stolen laptop opens the page | Limit how long a device is remembered; changing the password invalidates old devices |
| Looks secure, is not | A script that only hides the page appears to work | Test by reading the server's response directly, not just the screen |
| Not suited to everything | Highly sensitive content needs stronger controls | Use proper accounts and access control for anything critical |

## Trade-offs
- **Scrambling the content** is much stronger than a script that only hides it, but costs extra build steps.
- **One shared password** is simple for a small audience, but cannot tell people apart or remove one person.
- **Remembering a device** is convenient, but keeps a key on that device.

## Related decision
[0005 Encrypt the content instead of hiding it with a script check](../docs/decisions/0005-encrypt-content-not-script-check.md)
