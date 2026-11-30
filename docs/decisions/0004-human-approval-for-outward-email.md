# Decision record 0004: A person approves every outward email at launch

- **Status:** Accepted
- **Decided by:** the design owner and the sponsor

## The situation
Automation can draft and send messages without help. A wrong message to a customer cannot be taken back.

## Options considered

| Option | Good | Bad |
|---|---|---|
| A. A person approves each outward message | Safest, easy to explain | Slower, needs a reviewer |
| B. Send automatically, review a sample afterward | Fastest | A mistake reaches people before anyone sees it |
| C. Send automatically for routine notices only | Balanced | Needs a clear line between routine and not |

## The decision
Option A at launch. Option C may be adopted for named routine notices once the record shows few corrections.

## What this means
- **Good:** every outward message has a named person behind it.
- **Costs accepted:** slower sending and reviewer time.
- **Next:** track how often approvers change a draft, and add a daily send limit.

## When to look again
After the first review period, using the correction rate.
