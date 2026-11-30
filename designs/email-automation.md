# Email automation

![Email automation diagram](../diagrams/email-automation.png)

## Purpose
Send the right message to the right person at the right time without someone writing each one by hand, while a person stays in charge of anything that leaves the organization.

## How it works
1. A **triggering event**, such as a sign-up or an invoice coming due, adds a message to a **queue**.
2. The **templates and rules** pick the next message and decide who gets what.
3. A **person approves** each outward message. Routine, low-risk notices can be moved to automatic sending later, once the record shows few corrections.
4. The **email provider** sends it to the recipient and reports back.
5. The **delivery log** records what was sent, bounced or opened.

## Risks and safeguards

| Risk | What could go wrong | Safeguard |
|---|---|---|
| Wrong recipient | A message reaches the wrong person | Preview the recipient list before approving |
| Wrong content | A template has an error | Approval step, plus tests on sample data |
| Message storm | A fault sends many copies | Daily send limit and a stop switch |
| Spam complaints | Provider blocks the sender | Honour unsubscribes and watch bounce rates |
| Personal data in logs | Addresses or details sit in plain view | Log message IDs and outcomes, not full content |

## Trade-offs
- **Human approval** slows things down but prevents the mistakes that are hardest to take back.
- **A queue** smooths out spikes and survives provider outages, and a failed send can be retried from it, but it adds a delay and one more thing to monitor.
- **An outside provider** is quicker to start than running mail servers, but you depend on it.

## Related decision
[0004 A person approves every outward email at launch](../docs/decisions/0004-human-approval-for-outward-email.md)
