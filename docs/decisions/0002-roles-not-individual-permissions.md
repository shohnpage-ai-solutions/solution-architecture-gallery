# Decision record 0002: Roles instead of per-person permissions

- **Status:** Accepted
- **Decided by:** the design owner

## The situation
The portal serves administrators, staff and clients. Someone must decide what each person may do, and keep that decision correct as people join and leave.

## Options considered

| Option | Good | Bad |
|---|---|---|
| A. Three roles with fixed permissions | Easy to explain, review and audit | Unusual cases do not fit |
| B. Permissions set per person | Fits every case | Hard to review, drifts over time |
| C. Everyone gets the same access | Nothing to manage | Not acceptable for client data |

## The decision
Option A, with a rule that a new role is added only when a real need cannot be met by the existing ones.

## What this means
- **Good:** a reviewer can read the role list in a few minutes and know what everyone can do.
- **Costs accepted:** occasional awkward cases, handled by adding a role rather than a one-off exception.
- **Next:** review who holds each role on a regular schedule.

## When to look again
If more than a handful of exceptions are requested in a quarter.
