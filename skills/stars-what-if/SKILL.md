---
name: stars-what-if
description: Use when someone asks what would happen to Medicare Advantage Star Ratings if something changed - a measure is removed or re-weighted, a contract earns one more star on a measure, a lawsuit over the ratings succeeds, or a CMS rule year takes effect (2028, 2029, the proposed 2030 rule). Also use for who gains or loses 4 stars, by company, state or plan type, and what that is worth in quality bonus dollars.
---

# Star Ratings what-if

`get_star_scenario` re-rates CMS's published 2027 Star Ratings under a scenario, for every contract at once, using
CMS's own arithmetic. Use the steps in order.

## 1. Say what it is before you run it

It is a re-rating of what CMS published, not a forecast. Each measure's result, each measure's star and every cut
point stay exactly as CMS published them for 2027. Only which measures count, their weights and the summary rules
change. Rating year 2027 sets the 2028 quality bonus. Tell the user this once, in plain words.

It cannot move a cut point. If the user asks "what if the cut point for a measure moved", say so, and offer the
nearest thing it can do: set that contract's star on the measure by hand (`measure_stars`).

## 2. Find the contract or company

If you have a name and not a contract id, call `resolve_entity` first. For the current published rating use
`get_stars` (one contract) or `get_stars_rollup` (a company, a state, a plan type).

## 3. Choose the scenario

| The user wants | What to pass |
|---|---|
| A measure removed | `remove`: the measure codes, for example `["C01"]` |
| Measures re-weighted | `weights` |
| "One more star on blood pressure" for a contract | `measure_stars` |
| A lawsuit's relief as filed | `scenario`: the suit's preset name |
| The rule years (2028, 2029, proposed 2030) | `scenario`: `rule-years` |

To see the preset names, call it once with `scenario: "list"`. To find a measure's code, call `get_stars` with
`include_measures: true` on any contract: each row carries the code, the measure's name, the contract's star and the
4-star line.

Narrow who you look at with `contract_id`, `parent`, `state`, `plan_type` or `snp`, and group the totals with
`group_by`. A wrong value is refused with what the argument accepts, and nothing is computed, so correcting it costs
nothing.

## 4. Read the answer in this order

1. The group totals: contracts and the share of members at 4 stars or more, before and after; how many gained and how
   many lost the 4-star line; the member-weighted average score before and after.
2. Each contract: its published rating, its score before rounding, the scenario's rating, and what moved.
3. Any contract the scenario leaves unrated, and why.

A rule year comes back under two readings, each against its own baseline: one where each contract's improvement stars
repeat as published, one where every improvement star is set to 3. Report both. Do not quote one alone.

## 5. Dollars

Pass `dollars: true` only when the user asks for money. The dollars are modeled for payment year 2028 with benefits
held as they are, for whole contracts only, never for a slice by state or plan type. Label them as modeled.

## 6. Related questions

- Why a contract has the rating it has, measure by measure: `get_star_decomposition`.
- The published cut points: `get_stars_cutpoints`.
- Quality bonus dollars as published: `get_quality_bonus`.
- Odds of a rating change next year: `get_star_risk`.

Pass on the caveats the tool returns. They say what was held fixed and where CMS's own recalculation could differ.
