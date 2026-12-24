---
title: "Audit trail"
source: https://straion.com/docs/concepts/audit-trail
description: "The audit trail records a decision on every rule that applies to a session, and who approved each violation that ships."
section: "Concepts"
order: 8
prev: rule-matching.md
next: ../guides/write-a-good-rule.md
---

# Audit trail

The audit trail is the record of which rules applied in a session and the decision on each one.

Your agent gets your rules from Straion. The audit trail shows whether it followed them and who approved any exceptions.

For every task, Straion hands the agent the rules that apply. The agent has to record a decision on each rule before it can finish. If it wants to ship code that breaks a rule, it has to ask you first, and Straion records it if you approve.

You end up with one record per session. It answers two questions:

- Did the agent follow the rules for this change?
- Why does this code break a rule, and who approved it?

## How a session becomes a report

![A row of five steps: Find, Work, Record, Block, Report. Find gets the rules for the task. Work is where the agent writes code. Record captures one decision per rule. Block holds the turn while any rule is unresolved. Report is the one record you read. At the Record step, you approve anything that ships as an exception](https://straion.com/.netlify/images?url=_astro%2F01-session-to-audit-report.BUQPNOj_.png&w=2400&h=466&dpl=6b2c03fb54a243b061b32009)

1. **Find.** The agent asks Straion which rules apply to the task. Straion writes every rule it returns into the trail.
2. **Work.** The agent writes the code. It can’t edit or delete the trail.
3. **Record.** For each rule, the agent records whether the code meets it, and what happens if it doesn’t.
4. **Block.** While any rule is still open, the agent can’t end its turn. Straion sends it back with the list of open rules.
5. **Report.** You read one report for the whole session.

## What the agent decides

For each rule, the agent first judges the code as **compliant**, **partial**, or a **violation**. Partial compliance counts as a violation.

![The states a rule moves through. A rule holds the agent's turn while it has no verdict, needs fixing, or is stale. It settles as compliant, accepted, or not applicable. To accept a violation, or to rule it not applicable, Straion asks you first. If you change a covered file after a decision, the settled rule reopens](https://straion.com/.netlify/images?url=_astro%2F02-verdict-lifecycle.pip4Saip.png&w=2432&h=1332&dpl=6b2c03fb54a243b061b32009)

Every rule starts without a verdict. A rule is settled once it’s compliant, an accepted violation, or not applicable. The agent can hand the work back only when every rule is settled. That’s the whole mechanism.

When the code breaks a rule, the agent picks one of three decisions:

| Decision | What it means | Needs your approval |
| --- | --- | --- |
| **fix** | Correct the violation. | No |
| **accept** | Ship the violation on purpose. | Yes |
| **not applicable** | The rule does not apply to this code. | Yes |

Nobody is asked about a fix. The agent can’t finish until the fix is in. Accepting a violation or calling a rule not applicable is a judgment call about your codebase, so the agent has to ask you.

That table covers most rules. A rule marked `gate: deny` can’t be accepted at all. See [Rules that can’t be accepted](#rules-that-cant-be-accepted).

## When Straion asks you

Straion asks you only when the agent wants to leave a violation unfixed. Nothing else interrupts you:

- A rule the agent found compliant: no question.
- A violation the agent fixes: no question.
- A rule you already decided in this session: no second question, unless the code changed since.

The question shows up in your coding agent’s own approval prompt. Straion fills it from the rule as written, not from the agent’s summary of it:

```text
Rule  [3kQ9fX2a]  (Backend conventions)
  MUST NOT throw GraphQLError from service classes; resolvers and
  filters own GraphQL error shaping.

Agent claims:  violation
Proposed:      accept, ship the violation
Reason:        "legacy invite path, tracked in JIRA-412"
Files:         services/gateway/src/organization/invite.service.ts

Approving records your decision in the audit trail.
```

If you approve, Straion records the exception. If you reject, nothing is recorded. The rule stays open and the agent has to come back to it.

### The agent can’t fake your approval

The agent never tells Straion that you approved. In `gate` mode, the command that records an exception only runs if you click approve in your coding agent’s own permission prompt. The agent can’t skip that prompt or answer it for you. The report shows, for every exception, whether a person was asked.

## Rules that can’t be accepted

Some rules should never ship broken, no matter who signs off. Add `gate: deny` to the rule’s frontmatter:

```md
---
$schema: https://straion.com/schemas/rule/v1.json
gate: deny
meta:
  tags: [security]
provenance:
  updatedBy: <jane@example.com>
---

MUST NOT write access tokens to logs.
```

A rule without `gate` gets `ask`, which is everything described above. The only other value is `deny`. You set it on each rule. Collections don’t have a gate.

To enforce a `deny` rule in every repository, bind its collection to `all`. See [Apply collections to every repository](../guides/apply-rules-to-other-repositories.md#apply-collections-to-every-repository).

Nobody can accept a violation of a `deny` rule, not the agent and not you. If the agent tries, Straion refuses and tells it to fix the code. The turn stays open until the fix is in.

| Decision | `ask` rule | `deny` rule |
| --- | --- | --- |
| **fix** | No question | No question |
| **accept** | You approve | Not possible |
| **not applicable** | You approve | You approve, then a second person approves before the build passes |

Not applicable stays available because rule search sometimes gets it wrong. It can hand the agent a logging rule for a task that never touches a log. With nothing to fix and nothing it’s allowed to accept, the agent would be stuck, and the turn would never end. So Straion asks you, with the same prompt as any other decision.

What you’re approving is different, though. On an `ask` rule you can say “yes, this breaks the rule, ship it anyway.” On a `deny` rule you can’t. The only thing you can approve is “there’s no violation here, this rule doesn’t fit this change.” That’s a claim about the code, and the trail records that you made it.

One person’s word isn’t enough for that claim. A not-applicable decision on a `deny` rule fails the build until a second person approves it. Calling a real violation not applicable is the only way left to get it through, and it takes two people.

## When code changes after a decision

If any file in the repository changes after a decision, the decision reopens:

- A compliant rule goes back to the agent to judge again.
- An accepted violation comes back to you, because the code you approved is no longer the code that ships.

This is the one case where you see the same rule twice in a session.

## What it doesn’t do

The agent grades its own work. When it says a rule is met, nothing else checks the code against that rule, and the trail doesn’t pretend otherwise.

So the trail doesn’t promise your code is correct. In `gate` mode, it promises something that you can rely on:

> Every rule that applied got a decision, and every violation that shipped was accepted by a person.

## Related

- [Read the audit report](../guides/read-the-audit-report.md): read the report for a session and set the audit mode.
- [Use the live pane in Claude Code](../agent-integrations/claude-code-live-pane.md): follow the audit trail while the agent works.
- [Turn on Automode](../guides/automode.md): make the agent look up your rules in every session.
- [Rules and collections](rules-and-collections.md): what a rule is and how Straion uses it.
