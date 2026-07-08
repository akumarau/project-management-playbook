# 4. Execution & Risk

Planning gets you a map. Execution is the daily work of moving along it while the terrain shifts. This chapter is about driving delivery, staying ahead of risk, and finishing well.

## Driving delivery

The core loop of execution is simple and never stops: **know the current state, spot what's off track, remove the blocker, repeat.**

- **Track the truth, not the theatre.** People will tell you things are "nearly done." Anchor on evidence — merged code, signed-off tests, a demo — not optimism. "90% done" for three weeks running means the estimate was wrong.
- **Protect the team's focus.** A big part of execution is saying no — to scope creep, to low-value interrupts, to the eighth priority that quietly displaces the first. Guarding focus is guarding the schedule.
- **Unblock fast.** When someone's stuck, the clock is running on idle capacity. Removing blockers should be the first thing you do each day, not the last.
- **Keep momentum visible.** Progress that no one can see feels like no progress. Celebrate milestones, close things out cleanly, and make the burndown legible.

## Managing risk before it manages you

A risk is something that hasn't gone wrong yet but could. Managing risk is cheaper than managing crises, so make it a habit, not a phase.

**Identify** — keep a running list of what could go wrong. Invite the team to add to it; the person doing the work usually sees the risk first.

**Assess** — for each risk, weigh two things: how likely it is, and how bad the impact would be. Focus your energy on the high-likelihood, high-impact ones and don't drown in trivia.

**Plan a response** — for each risk that matters, pick one:

- **Mitigate** — reduce the likelihood or the impact now (the most common and useful).
- **Avoid** — change the plan so the risk can't occur.
- **Transfer** — shift it to someone better placed to carry it (a vendor, another team).
- **Accept** — consciously decide to live with it, and note what you'll do if it hits.

**Track** — review the risks on a regular cadence. Risks change: some fade, new ones appear, and a risk you accepted last month may need action this month. A RAID log ([`templates/raid-log.md`](../templates/raid-log.md)) keeps this in one place.

## Issues: risks that came true

When a risk materialises it becomes an issue — something wrong *now*. Handle it in order: **contain the immediate damage, communicate to whoever's affected, then fix the root cause.** Resist the urge to jump straight to the elegant permanent fix while the fire is still burning. Stop the bleeding first.

## Decisions and their trail

Programs are a long chain of decisions. Record the significant ones — what was decided, why, and by whom — somewhere durable. This isn't bureaucracy: it stops you relitigating settled questions, and six months later it answers "why on earth did we do it this way?" without a witch-hunt.

## Closing well

The end of a program is a real phase, not an afterthought. Finishing well means:

- **Confirm the outcome was actually delivered** — measure against the success criteria you set in planning, not just "we shipped the thing."
- **Tie off the loose ends** — the deferred items, the handover, the documentation, the access that needs revoking.
- **Run a retrospective** — capture honestly what worked and what didn't, so the next program starts smarter. A retro nobody acts on is just a venting session; turn the top lessons into concrete changes.
- **Acknowledge the people.** They gave you their effort. Close the loop with genuine recognition — it's the right thing to do and it's how you earn their trust for next time.

---

*Previous: [← 3. Stakeholders & Communication](03-stakeholders-and-communication.md) · Back to [README](../README.md)*
