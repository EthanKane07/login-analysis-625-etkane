# Findings and Interpretation

**Course/NetID:** [fill in, e.g. "ACC 625, jsmith22"]

This file is entirely yours — `bot.py` never reads or writes it. `FACTS.md`, the CSVs, and the charts are the computed half of this lab; this file is the judgment half. Replace every bracketed placeholder below with your actual answer. A few sentences per item is normally enough.

## Part 2 — Logins by day of week

Yes, it makes sense for a Monday-to-Friday company. The weekdays are very even, at about 8,000 attempts a day. Saturday drops to about a quarter of that and Sunday to under a tenth. The chart makes that weekend cliff obvious at a glance. It shows totals, though, so Monday looks a bit low. That's only because three of the Mondays were holidays.

## Part 3 — The failure-rate list

At the top is Admin, which isn't an employee. It failed all 1,277 of its attempts, from 42 countries and none from the U.S., which looks like outsiders guessing passwords. Second is EJeanneau51, a real employee that failed about 82% of its attempts, almost all of them on July 4.


**Post-termination logins:** Five former employees logged in after their end date, 4,595 times, and most of those attempts succeeded. KMathwen54 left in 2013 but was active for the whole 2022 log.

**Inactive accounts (30+ days, not terminated):** Two current employees hadn't logged in for 30+ days: AFilon70 (107 days) and EJeanneau51 (45 days).

**Non-employee logins:** The only non-employee username is Admin. All of its attempts failed, and all came from outside the U.S.

## Part 4 — Who deleted the records

Your candidate and one-sentence reasoning: ECarluccio12, because it sits next to 11 gaps when only about 2 would be expected, and those gaps are spread across 7 different dates.


The agent's take: I'll read the policy and background document first so the justification fits its terms.

**Justification (two sentences):**

ECarluccio12 sits next to 11 of the 418 LogEntry gaps. Based on how much it logged in on those same dates, we would expect about 1.8, so that is roughly six times the expected number, and pure chance would give a result this high only about 3 in a million times (Poisson). The 11 gaps are also spread over 7 separate dates, and the account was about 25% more active than usual on gap days, so the pattern can't be explained by one busy day or by the account simply logging in a lot. That warrants investigating the account, but it does not by itself show who deleted the records.

**Test to run before concluding anything:**

I'd run a permutation test across all users. Place 418 gaps at random in the log many times (say 10,000), keeping the same mix of dates. Each time, record the highest ratio of observed to expected gaps that *any* user reaches. The 3-in-a-million figure only holds for an account you picked before looking. You found ECarluccio12 by searching every user for the most extreme one, and with hundreds of users someone will always look unusual. If random placement often produces a user with a ratio near 11-to-1.8, the finding is noise. If it almost never does, the signal holds up.

**Before you send this:** being next to a gap doesn't tell you whether ECarluccio12 *deleted* the rows or *was the account whose rows got deleted*. A deleted row could easily be one of its own login attempts, such as a failed login or one from an odd location. That's why the justification says "warrants investigating" rather than "most likely deleted." To narrow it down, look at the rows on either side of each gap: their times and IP locations, whether the rows just before were failures, and whether the account had an EndDate before any of the gap dates.
- Do you agree? Yes

## Part 5 — Holidays

Your baseline/expectation and what the bot found:

I expected holidays to look like a quiet weekend day. Memorial Day, Labor Day and Thanksgiving did, at about 2% of a normal day. Independence Day didn't: it was slightly busier than a normal Monday. Almost all of that was EJeanneau51, which made about 8,400 failed attempts between 4 and 7 AM, all from North Korea. Everyone else treated July 4 like a holiday. It wasn't a date mix-up, because the days before and after were normal.

The agent's take:
- Agent's answer: Independence Day (Monday, July 4, 2022) doesn't match the expectation: 8,533 attempts, 105% of the normal-Monday baseline of 8,095, while the other three holidays fell to about 2% (164–180 attempts). Since the same baseline method worked for the other three holidays, the baseline isn't the problem. The agent suggested investigating, in order: (1) a date shift, by comparing July 1, 4 and 5; (2) who logged in, whether the usual staff or a few heavy accounts; (3) where logins came from (state, country, IP); (4) failure rates and accounts that are terminated or not employees; (5) time of day, where round-the-clock activity would suggest automation; and (6) whether any LogEntry gaps fall on or near July 4. It said to start with (1) and (2) to tell a data problem apart from a normal business day or unauthorized activity.
- Do you agree? Yes, with one change. I agree the baseline isn't the problem, and its checklist was the right one. Most of it can be answered with our data, and the bot has already done that. It wasn't a date shift, because July 1 and July 5 were normal. It wasn't the usual staff: one account, EJeanneau51, made almost all the attempts, nearly all failed, and they came from North Korea. There were also no gaps on July 4. Where I'd push back is on time of day. The agent expected round-the-clock activity if this was automated, but it was actually a short burst between 4 and 7 AM. That's still too many attempts for a person to type, so it points to automation anyway, just not in the way the agent described. The agent also didn't expect EJeanneau51's July 4 entries to be out of time order. That is a data problem on top of the unauthorized activity.


## Part 6 — Travel distance

Your threshold and what the bot flagged: I flagged pairs that would mean travelling faster than 75 mph over more than 100 miles, since that's faster than anyone can drive. This flagged 44 pairs, all from MPiddlesden66 switching between Illinois and California, and never on the same day. None was faster than a plane could manage. The logins start around 8 AM in either state, so it looks like one person whose network location changes, not a shared account. This assumes the times are local, which the data doesn't say.



The agent's take:
- Agent's answer:All 44 flagged pairs belong to one account, MPiddlesden66, alternating between Champaign, Illinois and the Santa Barbara/Goleta area of California, so this is one pattern, not 44 incidents. Every pair is overnight (8–23 hours, SameDay false), so implied speeds of 77–219 mph are physically possible by plane, and ImpliedMPH means little over overnight gaps. The repeated exact coordinates look like IP geolocation rather than GPS. The agent's three calls: Aug 16→17 (5697846→5699269), explainable; Jun 16→17 (5324631→5324938), explainable even though it's the fastest pair at 219 mph; Thanksgiving Nov 23→24 (6299306→6299548), investigate, because of a 19:14 login on a day with only 180 company-wide attempts that breaks the user's usual ~07:50 start. It also flagged the Labor Day pair (5811280). At the account level, flying back and forth every 1–3 days for seven months isn't believable. It is either one person with a changing VPN or network exit, or two people sharing a login. To decide, check for same-day logins from both states, whether the IPs are VPN or corporate, and whether the time-of-day patterns match. (Note: the city names, the Aug 16, Thanksgiving and Labor Day pairs, the 19:14 login and the ~07:50 start come from the agent and the CSV, not from FACTS.md.)
- Do you agree? Mostly. I agree it's one pattern, not 44 incidents. Every pair is overnight and none is faster than a plane, so no single pair is impossible. T

## Part 7 — What we found on our own

I looked for a successful login right after five or more failures, where the success came from a different IP. That might mean someone guessed a password and then got in from somewhere else. This happened in about 5% of cases, which is the same rate as normal logins. The successes all came from IPs the users normally use, usually the next day. The one exception was EJeanneau51 on July 4: the North Korea failures, then a success from Illinois about two hours later.

I don't think this is worth escalating on its own, because the pattern matches normal behaviour and the exception is already covered in Part 5. One more check: rerun it with three failures instead of five, to see if shorter guessing runs look different.
