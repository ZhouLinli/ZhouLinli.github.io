---
title: "Four Methodological Habits That Improve Survey Analysis"
date: 2026-12-03
permalink: /posts/2026/12/survey-analysis-habits/
excerpt: "Assessing nonresponse, choosing uncertainty intervals, estimating rates in small groups, and making meaningful comparisons."
expertise_topic: Survey Research
related: false
tags:
  - Survey Research
  - Analytics Methods
---

I used to think the most interesting part of survey analysis came after the results were in. Which groups differed? Which items had changed since last year? Was there a better model I could use? The more I worked through those questions, the more I found myself going back to an earlier one: **Whose experience does this number represent?**

That question changed the order in which I work. I now spend more time on who was eligible to answer, who actually answered, and what assumptions I would need to make before drawing a broader conclusion. Whether I’m working with a student, alumni, or employee survey, I come back to four habits.

## 1. Check who is missing before breaking down the results

A response rate tells me how much of the eligible group I heard from. I also want to know *who* I heard from. Before interpreting a program-level result or comparing individual items, I check who was eligible, how many gave a valid answer, and whether the people who answered look different from the people who didn’t on characteristics relevant to the question. Someone who never used a service, for example, belongs outside the denominator for a question about the quality of that service.

Consider an illustrative survey where 700 of 1,000 eligible people answered an item and 630 gave a favorable rating. That’s **90% favorable among respondents**. Suppose the organization’s goal is 85% across everyone eligible. To reach that goal, about **73% of the 300 people with missing answers** would also have needed to respond favorably. I find that a much better question to bring to a meeting: *What do we know that makes 73% plausible?*

When I have good background data for the eligible population, weighting or modeling can help. Response-propensity methods use information about who tends to answer. Multilevel regression and poststratification estimates outcomes for different groups and combines them using the known population mix. I would explore either when the available data support it, and I would still show whether a different assumption about missing answers would change the conclusion.

**Make this routine:** Report the eligible count, the valid response count, and the observed rate. Check who is missing. If you make a claim about the full population, show how sensitive it is to your assumptions about nonresponse.

## 2. Show uncertainty where it can change the interpretation

I used to think of the interval as something to add after I had settled on the main finding. Now I look at it before deciding what the finding is. A difference that looks striking in a bar chart can tell a much less definitive story once I see the range of values the data support.

Use a confidence interval or a Bayesian credible interval that fits the analysis and explain it briefly. Keep that interval separate from any sensitivity analysis for missing responses. A narrow interval under one model can sit alongside a conclusion that changes considerably when you make a different assumption about who didn’t answer.

**Make this routine:** Put the interval beside the estimate. If plausible values would lead to different decisions, say so in the main findings.

## 3. Keep the original counts visible when a group is small

Imagine seeing a favorable rate drop from **92% to 62%**. My first question is how many answers went into each number. Here, the change is from **34 out of 37** to **18 out of 29**. Seeing the counts helps me decide how much weight to put on the change and what else to investigate. Did the question change? Did different people answer? Did something about the experience itself change?

Bayesian methods can help when comparable groups or earlier survey rounds offer relevant information. I’m especially interested in how much the estimate moves when I change how much information I borrow. If last year’s result pulls this year’s estimate substantially upward, I want readers to see that before they interpret the revised number.

**Make this routine:** Show the raw count and rate alongside any modeled estimate and its interval, where disclosure rules permit. If you borrow from other groups or years, explain why they are comparable and show what happens when you borrow less.

## 4. Decide what difference would matter before comparing groups

When someone asks, “Is Group A doing better than Group B?” I try to find out what they would do with the answer. A small gap might matter for a service that reaches thousands of people. A larger but uncertain gap might be enough to justify talking with participants before making a budget decision.

I’d report the difference in **percentage points** and show how uncertain it is. If I’m using a Bayesian analysis, I might also report the probability that the gap exceeds a threshold the team cares about, such as five percentage points. And if the groups have very different mixes of participants, I’d decide whether the question calls for comparing the groups as they are or comparing them at a common mix.

**Make this routine:** Agree on the comparison and what would count as a meaningful difference before looking at the results. Report the size of the gap, its uncertainty, and who the comparison represents.

## Where to learn more

- **Response rates and who is represented.** The American Association for Public Opinion Research explains how to define and report response rates and how they fit into a broader assessment of survey quality. [AAPOR Standard Definitions](https://aapor.org/standards-and-ethics/standard-definitions/)
- **Survey design and weighting.** Statistics Canada’s guide is a reference for understanding how sampling and weighting affect what a survey estimate represents. [Survey Methods and Practices](https://www150.statcan.gc.ca/n1/pub/12-587-x/12-587-x2003001-eng.htm)
- **Bayesian updating and small-group estimates.** Johnson, Ott, and Dogucu’s free online book is a starting point for learning how prior information, observed data, and partial pooling inform an estimate. [Bayes Rules!](https://www.bayesrulesbook.com/)

Before I send a survey report, I ask whether a colleague could answer four questions from the main findings: **Who did we hear from? Who might be missing? How uncertain is the result? What would we do differently because of it?** If those answers are clear, the report gives people something they can use in their next decision.
