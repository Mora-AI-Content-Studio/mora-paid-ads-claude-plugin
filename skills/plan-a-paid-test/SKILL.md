---
name: plan-a-paid-test
description: 'This skill should be used when the user asks how to size a paid test before money is spent: "how should I set up this campaign", "how many ads can I test on $30 a day", "when will I know if this works", or before a budget is set on Meta. It says how many ads and ad sets a daily budget can carry, when the campaign has bought enough results to judge a cost, when to stop an ad, and whether to send people to a form or a website, using a running campaign''s figures from the accounts connected to Mora. Not for how campaigns perform (ad-account-check, paid-performance-overview), whether tracking counts results (tracking-check), or judging how an ad looks or whether a landing page keeps its promise, which this plugin does not read.'
---

# Plan a paid test

Say what a senior media buyer would say about this budget and these ads before anything is spent, including what the
person did not ask but should hear. Nothing here changes an ad account: the person sets spend in Mora or in the
channel.

## What to read first

1. **The offer and the ask:** what is sold, to whom, at what price, and what the ad asks for (a form, a call, a
   purchase). If one is missing and it changes the answer, ask one question for it.
2. **The money:** the daily budget, the days, and a target cost per result. Ask for the target before sizing. With no
   target and no history, use a figure labelled as an estimate and say that it is one.
3. **The numbers, from Mora where the connection offers them:**
   - A campaign not yet spending: work the sums below from the budget, the target and the number of ads planned.
   - A campaign already spending: `get_campaign_review` returns `judge_after`.
   - Whether results are counted at all: `get_conversion_setup` or `check_site_tracking`. A campaign with no working
     conversion has a tracking gap, not a cost to judge.
     Quote the figures these return. Work the sums below by hand only when no tool gives them, and show the sum.
## The sums

- **Ads a budget carries:** about daily budget x 14 / (2 x cost per result). $25 a day at $40 a result carries about
  4 ads. Above that, some ads get no spend and show nothing.
- **When a cost can be judged:** after the budget has bought about 40 results: 40 x cost per result / daily budget
  days. $20 a day at $29 a sign-up is about 58 days. Give the date. When the plan ends before then, say so, with how
  many results it buys and the daily budget that would reach 40 in its days. Before then, a cost per result is a
  reading, not a verdict.
- **Meta's learning:** an ad set settles after about 50 results in a week; a new ad or a creative change restarts it.
  That is 50 x cost per result / 7 a day. When the budget is far below it, say the ad set will stay in learning and
  that the read is cost per result once about 40 have come in.
- **Stop rule:** stop an ad at about 3 x the target with no result. Check tracking first: if every ad reads zero, the
  count is wrong, not the ads.

These multiples are practitioner defaults, not the platforms' rules. Say so when you quote them.

## The structure for a small budget

- **One campaign, one ad set, the strongest ads.** Each extra ad set splits the budget and starves the rest. Add a
  separate ad set only when one ad must get spend to be judged (a new video, for example) and the budget can feed it;
  say what it costs the others.
- **Fewer ads when the budget cannot feed them.** Cut to the number the budget carries, keeping the ads that differ
  most.
- **Test big differences:** a different idea, person or format, not a word in a headline.
- **Form or website:** a form inside the platform brings more leads with less intent; use the higher-intent form
  setting and one qualifying question, and judge by qualified leads. A website brings fewer, warmer leads and needs a
  page and working tracking.
- **More than about 30 days to a verdict** is a reason to raise the budget or run fewer ads. Say it once.

## Reading other advertisers' ads

An ad that has run 30 days or more, or many versions of one idea, is the public sign an advertiser keeps paying for
it; 90 days is strong. An ad under about two weeks old shows what someone is trying, not what works. The library holds
what ads say and how long they ran, never their results. Never suggest copying a direct rival's ad; take a pattern
that lasts and make it the brand's own.

## The answer

Keep it to one screen:

1. The structure: campaigns, ad sets, ads in each and the budget for each, with the sums shown and assumptions
   labelled.
2. The date the budget has bought about 40 results, and the number that decides then.
3. The stop rule in dollars.
4. One thing an expert would add that the person did not ask for.
