---
name: vlada-data-guide
description: Use for any question about US healthcare data that Vlada can answer - Medicare Advantage plans, enrollment, benefits or Star Ratings; hospital, insurer or Medicare prices; Part D formularies and drug prices; Medicaid; ACA Marketplace plans; providers and networks. Use it before the first Vlada tool call in a conversation, when a Vlada tool refuses or returns nothing, or when you are unsure which Vlada tool fits.
---

# Answering with Vlada

Vlada serves measured public healthcare data through typed tools. Every answer carries its source, its method, the
date it is true of, and caveats. Your job is to pick the right tool, read what it says about itself, and pass that on.

## 1. Pick a typed tool first

A typed tool applies the right method for you. Use the list below before you search or write SQL.

| The question is about | Tool |
|---|---|
| Medicare Advantage plans leaving a market | `get_landscape_exits` |
| One county's whole Medicare Advantage market | `get_county_view` |
| Stars by company, state or plan type; who fell below 4 stars | `get_stars_rollup` |
| One contract's Star Rating | `get_stars` |
| A Star Ratings what-if (remove or re-weight measures, a lawsuit, a rule year) | `get_star_scenario` (see the stars-what-if skill) |
| Quality bonus dollars | `get_quality_bonus` |
| Star odds for next year | `get_star_risk` |
| Benefits and how they changed year to year | `get_benefit_change`, `get_landscape_benefit_change` |
| What a plan's benefits are worth | `get_plan_value` |
| One contract or plan in full | `get_contract_profile` |
| One plan's filed benefit | `get_pbp_benefit` |
| Enrollment for a contract, and its county shares | `get_enrollment`, `get_market_share` |
| Hospital price of one billing code | `compare_hospital_rates` |
| A hospital service line or department | `get_service_line_prices` |
| One hospital's rate for a named payer and plan, with a receipt | `plan_hospital_price`, then `prove_hospital_price` |
| Medicare fee schedules | `medicare_allowed` |
| Part B drug prices (ASP) | `asp_pricing_lookup` |
| Part D coverage, tier, prior authorization, step therapy | `formulary_churn` |
| Medicaid managed care enrollment | `get_medicaid_mco_enrollment` |
| ACA Marketplace plans and premiums | `get_exchange_plan_profile` |
| A hospital's CMS quality stars | `get_hospital_quality` |
| A company, contract or plan you only have a name for | `resolve_entity` first |

Read the tool's own description for its arguments. Do not guess an argument name: a wrong one is refused, and the
refusal lists the names the tool accepts.

## 2. Only when no typed tool fits

1. `find_data_sources` with a few plain words. It returns the matching facts and tables.
2. `describe_data_source` on the table you chose. Read its required filters and traps before you write anything.
3. `query_substrate` with one read-only SELECT. Aggregate in SQL (GROUP BY, COUNT) and add a LIMIT. Never pull rows to
   count them yourself.

## 3. Rules that keep the numbers honest

- A refusal or an error is not "no data". Read `recover_with` in the answer and take the route it names.
- An empty answer means nothing matched what you asked. Check the filters and the year before you say something does
  not exist.
- Never blend payment types in one average: fee schedule, per diem and percent of charges are different things, and
  commercial is not Medicare Advantage.
- Pin the year on annual data. In your own SQL over hospital price tables, always filter the hospital's state.
- If an answer says it was cut short (`truncated`), any count or total from it is a floor. Narrow the question or
  aggregate.

## 4. Make calls efficiently

- Send independent calls together in one batch (one per state, code or plan), not one after another.
- The exception is the heavy hospital price tools (`compare_hospital_rates`, `plan_hospital_price`,
  `prove_hospital_price`): send those one at a time. On a busy answer wait about 25 seconds and retry.
- The same call within 15 minutes is cached. Reuse an answer you already hold.

## 5. When you report

Give the number, then its source and the date it is true of, as the tool stated them. Pass on any caveat that changes
how the number should be read. If Vlada refused or does not hold the data, say that plainly; do not fill the gap from
memory.
