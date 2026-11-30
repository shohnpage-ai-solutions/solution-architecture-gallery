# Decision record 0003: Keep the audit log append-only and separate

- **Status:** Accepted
- **Decided by:** the design owner and the person responsible for risk

## The situation
The system needs a record that can be trusted when something goes wrong. A record that the same system can quietly change is not trustworthy.

## Options considered

| Option | Good | Bad |
|---|---|---|
| A. Append-only log in a separate store | Hard to alter, survives problems in the application | One more system to run |
| B. A table in the application's own database | Simple, one system | Anyone with database access can change history |
| C. Rely on the application's normal logs | Already exists | Mixed with noise, easily lost or edited |

## The decision
Option A. Entries can be added but not edited or deleted. Corrections are new entries that refer to the old one.

## What this means
- **Good:** the log can be used as evidence, and reviewers can rely on it.
- **Costs accepted:** extra storage and a separate system to monitor.
- **Next:** name the weekly reviewer and test restoring the archive copy.

## When to look again
If review shows that nobody is using the log, or if volume makes storage costly.
