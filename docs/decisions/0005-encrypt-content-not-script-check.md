# Decision record 0005: Encrypt the content instead of hiding it with a script check

- **Status:** Accepted
- **Decided by:** the design owner

## The situation
A private page is shared with a small audience using one password. The page must not be readable by anyone without it.

## Options considered

| Option | Good | Bad |
|---|---|---|
| A. Store the content encrypted, unscramble in the browser | Content is never served readable | Extra build step |
| B. A script that hides the page until a password is typed | Easy | The real content is still in the page, visible with "view source" |
| C. Full accounts and server-side access control | Strongest | Much more to build and run |

## The decision
Option A for low-sensitivity material shared with a small audience. Option C for anything critical.

## What this means
- **Good:** the password truly protects the content, and changing the password invalidates remembered devices.
- **Costs accepted:** one shared password cannot identify individuals.
- **Next:** test by reading the server response directly, not only by looking at the screen.

## When to look again
If the audience grows, or if the content becomes more sensitive.
