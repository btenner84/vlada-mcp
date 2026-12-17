---
name: medicare-advantage-market-read
description: Use when someone wants a read on a Medicare Advantage market or company - a county or state, who the plans are, who is growing or leaving, how benefits changed for the new plan year, how a company's contracts rate on Stars, or everything about one contract or plan. Use it for market briefs, competitor reads and call preparation.
---

# Medicare Advantage market read

Build the read from typed tools, in this order. Stop when the user's question is answered; a full read is five calls,
not twenty.

## 1. Fix the scope

A market read needs a place (county or state) or a company, and a plan year. If the user named a company, call
`resolve_entity` to get its parent and contract ids. Say which plan year you are reading.

## 2. The market

| What you need | Tool |
|---|---|
| One county's whole Medicare Advantage market | `get_county_view` |
| The plans offered in a plan year, from CMS's Landscape file | `get_landscape` |
| Plans that are not continuing, and the members affected | `get_landscape_exits` |
| A contract's enrollment over time | `get_enrollment` |
| A contract's share by county | `get_market_share` |

## 3. Benefits

| What you need | Tool |
|---|---|
| How benefits changed from one year to the next (dental, over-the-counter, flex card, maximum out-of-pocket, premium) | `get_benefit_change`, `get_landscape_benefit_change` |
| What a plan's benefits are worth on a common basis | `get_plan_value` |
| One plan's filed benefit in detail | `get_pbp_benefit` |

Five things get called "value" and they are different: a filed maximum is not what members actually use, and what a
plan pays is not what a member saves. Use the name the tool gives its number and do not rename it.

## 4. Quality

| What you need | Tool |
|---|---|
| Stars by company, state or plan type | `get_stars_rollup` |
| One contract's rating and measures | `get_stars` |
| Bonus dollars tied to the rating | `get_quality_bonus` |
| What a rule change or lawsuit would do | the stars-what-if skill |

## 5. One contract or plan in full

`get_contract_profile` returns one contract or plan in full. Use it instead of several separate calls when the
question is about one contract.

## 6. Put it together

Lead with what changed and for how many members, then the proof. For each number give its source and the month or
year it is true of. Enrollment is a count from CMS's monthly files; say which month. If two tools disagree, report
both with their dates and do not average them.

Send independent calls together in one batch, for example one `get_county_view` per county.
