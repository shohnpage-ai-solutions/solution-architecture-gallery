# Role-based access

![Role-based access diagram](../diagrams/role-based-access.png)

## Purpose
Decide what each person may do by giving them a role, instead of setting permissions person by person. Every request is checked and recorded.

## How it works
1. Each person is given one role, such as Admin, Staff or Client.
2. Each role carries a fixed set of permissions, and each permission applies to a kind of record.
3. When a request arrives, the system asks **who are you** (sign-in), then **what may you do** (role).
4. The request is allowed or denied, and the result is **written to the audit log**.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Role creep | People collect roles they no longer need | Review role holders on a schedule |
| Too much power | A role can do more than the job needs | Start from the least access and add only when asked |
| Silent denial | A denied request is never noticed | Log denials as well as approvals |
| Check forgotten | One screen skips the check | Do the check in one shared place, not on each screen |

## Trade-offs
- **Roles are simple to explain and audit**, but unusual cases do not fit neatly.
- **Fewer roles are easier to manage**, but each role then covers more people than ideal.
- **Checking in one shared place** is safer, but it becomes a single point that must be fast and reliable.

## Related decision
[0002 Roles instead of per-person permissions](../docs/decisions/0002-roles-not-individual-permissions.md)
