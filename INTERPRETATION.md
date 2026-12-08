# Findings and Interpretation

**Course/NetID:** [fill in, e.g. "ACC 625, jsmith22"]

This file is entirely yours — `bot.py` never reads or writes it. `FACTS.md`, the CSVs, and the charts are the computed half of this lab; this file is the judgment half. Replace every bracketed placeholder below with your actual answer. A few sentences per item is normally enough.

## Part 2 — Logins by day of week

[Does the day-of-week pattern make sense? Does the chart make anything easier to see than the numbers alone?]

## Part 3 — The failure-rate list

[What did you notice at the very top of the username failure-rate ranking, and why is it suspicious?]

**Post-termination logins:** [A sentence or two describing what you found.]

**Inactive accounts (30+ days, not terminated):** [A sentence or two describing what you found.]

**Non-employee logins:** [A sentence or two describing what you found.]

## Part 4 — Who deleted the records

Your candidate and one-sentence reasoning:

[Your answer and reasoning.]

The agent's take: I'll read the policy and background document first so the justification fits its terms.

**Justification (two sentences):**

ECarluccio12 sits next to 11 of the 418 LogEntry gaps. Based on how much it logged in on those same dates, we would expect about 1.8, so that is roughly six times the expected number, and pure chance would give a result this high only about 3 in a million times (Poisson). The 11 gaps are also spread over 7 separate dates, and the account was about 25% more active than usual on gap days, so the pattern can't be explained by one busy day or by the account simply logging in a lot. That warrants investigating the account, but it does not by itself show who deleted the records.

**Test to run before concluding anything:**

I'd run a permutation test across all users. Place 418 gaps at random in the log many times (say 10,000), keeping the same mix of dates. Each time, record the highest ratio of observed to expected gaps that *any* user reaches. The 3-in-a-million figure only holds for an account you picked before looking. You found ECarluccio12 by searching every user for the most extreme one, and with hundreds of users someone will always look unusual. If random placement often produces a user with a ratio near 11-to-1.8, the finding is noise. If it almost never does, the signal holds up.

**Before you send this:** being next to a gap doesn't tell you whether ECarluccio12 *deleted* the rows or *was the account whose rows got deleted*. A deleted row could easily be one of its own login attempts, such as a failed login or one from an odd location. That's why the justification says "warrants investigating" rather than "most likely deleted." To narrow it down, look at the rows on either side of each gap: their times and IP locations, whether the rows just before were failures, and whether the account had an EndDate before any of the gap dates.
- Do you agree? Yes

## Part 5 — Holidays

Your baseline/expectation and what the bot found:

[What did you expect, and what did the bot compute?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 6 — Travel distance

Your threshold and what the bot flagged:

[What threshold or rule did you use, and how many pairs did it flag?]

The agent's take:
- Agent's answer: [paste it]
- Do you agree? [yes/no, and why or why not]

## Part 7 — What we found on our own

[What did you look for? What (if anything) did you find? Do you think it's worth escalating? What's one additional check that would help you decide?]
