---
name: hospital-price-check
description: Use when someone asks what a hospital service costs, what insurers pay hospitals, how a hospital's prices compare with others in a state or with Medicare, or wants a negotiated rate for one hospital, payer and plan. Covers a single billing code (CPT, HCPCS or MS-DRG), a whole service line such as imaging or maternity, and a price with a receipt that can be re-checked.
---

# Hospital price check

Vlada's hospital prices come from the machine-readable price files hospitals publish. Use the steps in order.

## 1. Pin the question down

You need a billing code or a service line. If the user gave a procedure in words, ask for or find the code. Pass the
state whenever the user has one: a national comparison is allowed but slower, and most questions are about one market.

## 2. Choose the tool

| The question | Tool |
|---|---|
| One code across hospitals: cheapest, median, range, by payer and line of business, multiple of Medicare | `compare_hospital_rates` |
| A whole service line or department | `get_service_line_prices` |
| One hospital, one code, by payer and plan, with a receipt | `plan_hospital_price`, then `prove_hospital_price` (both need the hospital's CCN) |
| What Medicare pays for the code | `medicare_allowed` |

Send these price tools one at a time, not in a batch. If one answers that it is busy, wait about 25 seconds and retry.

## 3. Read the answer carefully

- **Quote the comparable benchmark.** `compare_hospital_rates` returns a `comparable_benchmark`: one payment basis,
  each hospital counted once. Quote that median, not the blended one, and say how many hospitals it covers.
- **Say what was assumed.** With nothing else said, the tool compares commercial plans and facility charges. The
  answer lists the defaults it applied and the prices it set aside; pass both on.
- **One payment type per number.** A median is over one basis only. Never average a fee schedule amount with a per
  diem or a percent of charges, and never mix commercial with Medicare Advantage.
- **A missing payer is not a missing contract.** Hospitals write payer names their own way. A Blue Cross plan is often
  filed under its licensee's name, not "Blue Cross". Try the licensee name before you say a hospital has no rate.
- **A hospital with no price for a service may not offer it.** A delivery price from a hospital with no obstetric unit
  is not a real comparison. Check before ranking.
- **Small counts.** If the answer says a figure is below its floor, do not quote a dollar number for it.
- **An empty answer means nothing matched**, not that nothing exists. Check the code, the state and the payer name.

## 4. When the user needs proof

Each row of `compare_hospital_rates` carries the hospital's CCN (its Medicare provider number); the proof tools need
it. `plan_hospital_price` says what a proof would cost. `prove_hospital_price` returns the price with the file it came
from and a receipt. `replay_hospital_price` re-runs a receipt later and says whether it still holds. Offer this when
the number will be used in a negotiation or a report.

## 5. When you report

Give the price, the payment basis, the payer and plan as the hospital filed them, the hospital, and the date of the
file. Say how many hospitals the comparison covers. Insurer-published rate files are not served yet; say so if asked,
and do not present hospital-file rates as if they came from an insurer's file.
