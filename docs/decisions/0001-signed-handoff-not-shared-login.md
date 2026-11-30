# Decision record 0001: A short-lived signed handoff instead of a shared login

- **Status:** Accepted
- **Decided by:** the design owner

## The situation
Two sites need to feel like one for a signed-in visitor. They are run separately and should stay independent.

## Options considered

| Option | Good | Bad |
|---|---|---|
| A. Signed handoff token, each site keeps its own session | Sites stay independent, token is short and single use | More steps to build and test |
| B. One shared session for both sites | Simplest for the visitor | One site's fault or breach affects both |
| C. Ask the visitor to sign in again | Nothing to build | Poor experience, more forgotten passwords |

## The decision
Option A. The visitor's experience is smooth, and each site stays in charge of who is signed in to it.

## What this means
- **Good:** a stolen token is useless after seconds, and a break in one site does not hand over the other.
- **Costs accepted:** a shared signing arrangement must be set up and kept safe, and slow visitors may need to retry.
- **Next:** test token expiry and single use before launch.

## When to look again
If the sites are merged under one owner, or if a third site is added.
