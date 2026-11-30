# Audit logging

![Audit logging diagram](../diagrams/audit-logging.png)

## Purpose
Keep a trustworthy record of who did what and when, so problems can be investigated and people can be held to the rules.

## How it works
1. A person or the system does something important.
2. The application writes **one entry per action**: who, what, when, from where, and the result.
3. Entries go to an **append-only log**. They can be added but never edited or deleted.
4. A **reviewer with read-only access** looks at a sample every week.
5. **Alert rules** watch for unusual activity and warn the owner.
6. A copy is kept somewhere else, as protection against loss.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Log is altered | Evidence is changed after the fact | Append-only storage, kept apart from the application's own database |
| Nobody reads it | Problems go unseen | Named reviewer and a weekly schedule |
| Sensitive data in the log | The log becomes a leak | Record identifiers and outcomes, never passwords or full personal records |
| Log is too noisy | Real signals drown | Decide what counts as important before turning it on |
| Log is lost | History disappears | Archive copy kept elsewhere, restore tested |

## Trade-offs
- **Append-only** means a mistaken entry stays, so corrections are added as new entries.
- **Logging more** helps investigations but costs storage and review time.
- **A separate store** is safer but is one more system to run.

## Related decision
[0003 Keep the audit log append-only and separate](../docs/decisions/0003-append-only-separate-audit-log.md)
