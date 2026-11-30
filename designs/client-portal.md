# Client portal

![Client portal diagram](../diagrams/client-portal.png)

*The diagram shows the main parts only. The audit log and the message queue the safeguards below rely on are drawn in their own designs: [audit logging](audit-logging.md) and [email automation](email-automation.md).*

## Purpose
Give clients a place to see their own information and send requests, while staff manage the same records through a separate console. One set of business rules sits behind both, so the two front doors never disagree.

## How it works
1. Clients use the **client portal**. Staff use the **admin console**.
2. Both send requests to one **application service** that holds the business rules.
3. Before doing anything, the service asks the **sign-in and access checks** who the person is and what they may do.
4. The service reads and writes the **database**, stores documents in **file storage**, and sends notices through an outside **email service**.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Wrong person sees a record | A client reads another client's data | Access check on every request, based on role ([role-based access](role-based-access.md)) |
| Staff mistake | A bulk change cannot be traced | Every action recorded ([audit logging](audit-logging.md)) |
| Outside provider fails | Notices stop going out | Queue messages and retry ([email automation](email-automation.md)) |
| Data loss | Records or documents disappear | Regular backups, tested by restoring one |

## Trade-offs
- **One service behind two front doors** keeps the rules consistent, but a fault in the service affects everyone at once.
- **A separate admin console** limits what clients can ever reach, at the cost of building and maintaining two screens.
- **Using an outside email service** is faster than running one, but you depend on its uptime and rules.

## Related decisions
[0002 Roles instead of per-person permissions](../docs/decisions/0002-roles-not-individual-permissions.md), [0003 Keep the audit log append-only and separate](../docs/decisions/0003-append-only-separate-audit-log.md)
