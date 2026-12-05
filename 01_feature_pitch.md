# ROUVY Session Adaptation Agent: Feature Pitch

**Context.** ROUVY is a subscription app for indoor cycling. A **training plan** assigns a structured workout to each day for several weeks toward a goal.

## The user problem

**Who:** recreational cyclists on a ROUVY plan (not coached riders or riders without a plan). The plan is fixed; riders' days aren't. Today's session may assume 90 minutes and fresh legs when the rider has 45 minutes and slept badly. Riders force it (risking injury), skip it, or ride something off-goal. Skips add up, riders who fall behind abandon the plan, and an abandoned plan is a subscription at risk. ROUVY already tells riders which workout fits their training metrics; this agent works out what fits their actual day.

## What the agent does: an example

> Ana's plan: *90 min hard intervals, her key session this week.* She types: "Only 45 min, legs heavy, long ride with friends Saturday." ROUVY doesn't know about Saturday. The agent sees a hard ride yesterday and asks how long and hard Saturday will be. About 4 hours, hilly. **Decision: modify.** It proposes 45 minutes with shorter efforts, keeping the training effect while saving her legs, finds it in ROUVY's library, and asks: *Add to today?* Nothing happens until Ana approves.

It chooses **complete, modify, replace, or rest**, remembers rider-confirmed preferences so context isn't re-explained daily, and never starts a ride or edits future sessions. **Health red flags** (chest pain, dizziness, fever, injury pain) trigger a fixed rule, before the AI runs, that tells the rider to rest and see a medical professional.

## Why an agent rather than rules

Rules handle single factors: "only 45 minutes, so use the 45-minute version." They break when session importance, fatigue and incomplete free-text context interact. The agent asks for what's missing, weighs trade-offs, and finds a same-purpose substitute. **How we stay honest:** a rules-only version runs on the same test cases. If it matches the agent's decisions in most cases, we ship the rules.

## Metric and baseline

- **Business outcome:** renewal rate of plan subscribers versus a randomized holdout.
- **Primary metric: unplanned skip rate.** Scheduled sessions with no ride and no deliberate rest or adaptation, from ROUVY's own logs. Not "rides per week", which would reward talking riders out of rest.
- **Guardrails:** zero actions without approval, every red-flag case escalated.

**Estimated baseline.** We have no ROUVY data. The external anchor is the median annual renewal rate for Health & Fitness subscription apps: about **25%** (interquartile range 16–37%; RevenueCat, 2026). Committed plan riders likely sit above it. Week one: measure plan riders' renewal and skip rates, and whether riders who skip more renew less. If not, we stop.

**Assumptions:** the agent can read ROUVY's own Recovery Score and training load (which include Garmin-synced rides); riders want preferences remembered.
