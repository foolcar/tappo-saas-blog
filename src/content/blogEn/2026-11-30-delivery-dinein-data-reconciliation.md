---
title: "Why Delivery and Dine-In Numbers Never Seem to Match"
description: "Delivery GMV, POS sales, customer payments, cash received and recognised revenue can all be different numbers for the same trading period. The answer is not one forced total, but clear definitions, owners and traceability."
date: 2026-11-30
updated: 2026-11-30
category: "Product Design"
tags: ["Restaurant SaaS", "Data Governance", "Financial Reconciliation", "Delivery Platforms", "Restaurant Operations", "Omnichannel", "Data Hub"]
image: "/og-delivery-dinein-data-reconciliation-en.jpg"
originalSlug: "2026-11-30-delivery-dinein-data-reconciliation"
---

> **A note before we begin:** I previously wrote about [bringing multi-platform orders into one backend](/en/blog/2026-08-04-multi-platform-delivery-how-en/) and about why [shift handovers do not reconcile simply because a restaurant changes systems](/en/blog/2026-11-03-switch-system/).
>
> Those were workflow questions. This article is about definitions: once the orders are all in, why do the numbers still differ?

## “So, what did we actually make this month?”

Ask five people in the same restaurant group that question, and you may get five answers.

The delivery-platform dashboard says 820,000. The POS says 960,000. The platform settlement statement says 660,000. The bank says 890,000. Finance says 880,000.

**Nobody is lying. They are answering different questions.**

| Source | Number | What it covers |
| --- | --- | --- |
| Delivery-platform dashboard | GMV: 820,000 | Customer transaction value reported under the platform's own order and adjustment rules |
| POS / transaction hub | Sales: 960,000 | Dine-in plus orders from all channels that entered the store workflow; it can therefore exceed one platform's GMV |
| Platform settlement statement | 660,000 | Amount due after commission, campaign sharing, refunds and other adjustments |
| Bank receipts | 890,000 | Funds actually received across channels during the month; this may include prior-period settlements and exclude orders placed at month-end |
| Finance system | Recognised revenue: 880,000 | Revenue calculated under the company's accounting policy and period-recognition rules |

The figures are illustrative, but the situation is not unusual. In many restaurant groups, the debate is not caused by a broken system or someone doing the maths wrong. It is because “sales” does not mean the same thing to every role.

Putting data into one report does not solve that. Putting five differently defined numbers in the same column only makes the confusion look tidier.

**A unified report is not about forcing one number. It is about making sure everyone knows what the number they are looking at represents.**

## One delivery order can produce at least five numbers

Take an ordinary delivery order. A customer places it, uses a promotion, pays on the platform, the restaurant prepares it, and it is delivered. It may later be cancelled, partly refunded, or settled several days after the order was placed.

Seen from different systems, that one order can reasonably produce at least five numbers.

| Number | The question it usually answers | Common source |
| --- | --- | --- |
| **Platform GMV** | What transaction value did the platform record under its own order and adjustment rules? | Delivery-platform dashboard |
| **POS order value** | How much order value did the store receive and process? | POS / transaction hub |
| **Customer payment** | How much did the customer actually pay after discounts? | Platform or payment dashboard |
| **Merchant settlement** | How much is the platform preparing to pay the restaurant after commission, fees, refunds and adjustments? | Platform settlement statement / bank receipt |
| **Recognised revenue and channel contribution** | How much revenue does the order represent under the company's accounting policy, and what contribution remains after direct costs? | Finance system / operating analysis |

These numbers do not need to match. They should not be forced to match.

Platform GMV can show how much transaction volume a channel brings in. POS order value can help schedule kitchen and store capacity. Settlement value is used for reconciliation. Recognised revenue supports accounting and management reporting. Channel contribution answers a harder, more important question: are these orders worth continuing to take?

The real risk is not that the numbers differ. It is treating GMV as cash already received, settlement value as store performance, or accounting revenue as a measure of kitchen workload.

## Why delivery and dine-in rarely reconcile by themselves

The dine-in transaction chain is usually shorter: order, payment, ticket, shift close. Much of it happens in one system.

Delivery adds a platform and a fulfilment process. At the same moment, the same order can be at different stages in different systems. At least six sources of difference are common.

### 1. Different order states

A platform may include an order in GMV once it is placed. A POS may record it only after it is accepted or sent to the kitchen. Finance may wait for completion, the end of a refund window, or a settlement statement.

If one report closes at midnight and another follows a settlement cycle, a same-day mismatch is expected.

### 2. Not every discount is paid by the restaurant

The customer sees one discounted price. Behind it may be a restaurant-funded discount, a platform subsidy, a joint campaign, or a split based on agreed rules.

For the restaurant, the key question is not simply “how much was discounted?” It is: who ultimately bears it? Does it affect GMV, customer payment, settlement value, or channel contribution?

### 3. Platform, payment and delivery-related fees are deducted differently

Some fees are deducted per order; others are settled weekly or monthly. Some appear as commission, while others relate to payment, delivery, campaigns, advertising or technical services.

If the POS receives only order value, not fees and settlement data, head office can see money coming in without seeing how it goes out.

### 4. Refunds, cancellations and service recovery happen later

Customer cancellations, out-of-stock items, delivery delays, partial refunds and platform compensation can happen on the order date or days later.

That means **“yesterday's delivery revenue” is often not a number that can be closed immediately.** It needs room for adjustment, with a reason and an owner for every change.

### 5. Tax, service charges and tips may belong to different definitions

Across markets, channels and restaurant types, tax may or may not be included in displayed prices, while service charges and tips can be handled differently.

These items may not all be revenue the restaurant can use freely, yet they affect customer payment, platform settlement and finance records. Without definitions first, cross-market or cross-channel comparisons can lead to the wrong conclusion.

### 6. Product mapping and settlement cycles differ

A platform menu does not always map one-to-one to POS items. A promotional bundle on the platform may be split into several items in the POS. Add different settlement cycles for platforms, payment providers and banks, and the same transaction can appear on different dates in different reports.

These are not purely technical issues. They need business rules: which item maps to which master record, which status counts as complete, which date belongs to which period, and who handles exceptions.

## The same data should mean different things to different roles

The question is not whose number is “the right one”. The question is whether each role is using the right number for its decision.

| Role | What they need first | What it should not be used to judge | Common mistake |
| --- | --- | --- | --- |
| **Store manager** | Accepted orders, orders awaiting preparation, cancellations, sold-out items, customer payments during the shift | Final platform settlement or monthly channel profitability | Treating platform GMV as store performance and overlooking refunds |
| **Operations** | Channel order volume, cancellation rate, prep time, channel contribution | Whether finance received cash on time | Looking only at total volume, not cancellations and refunds |
| **Finance** | Settlement due, cash received, refunds, taxes and adjustments | Kitchen workload or real-time store pressure | Posting platform GMV as revenue received |
| **Head office** | Comparably defined revenue and contribution margin across stores | The detailed handling of each individual order | Adding figures with different definitions together |

**A store manager asks: can we fulfil today's orders, and what have customers paid?** Order volume, customer payments, exceptions and sold-outs matter. A strong GMV figure is not helpful during a shift if the kitchen cannot keep up.

**Operations asks: which channel is worth investing in?** It needs comparable performance: order volume, completion rate, cancellation rate, prep time, promotional effectiveness and channel contribution. Two platforms can each bring 10,000 orders and still lead to very different answers.

**Finance asks: has all the money arrived?** The platform statement needs to reconcile to bank receipts, and refunds, reversals and timing differences need an explanation. Its question is not whether business was good; it is whether the accounts balance.

**Head office asks: can stores be compared?** “Revenue” must mean the same thing for Store A and Store B before it can support targets or trend analysis. That definition may not be identical to the number in any one system.

The point is not to divide the data. It is to stop one role from borrowing another role's metric.

The store should not assume no sale was made simply because the platform has not settled. Finance should not assume cash has arrived simply because the store system shows an order as complete.

## Is delivery actually profitable? Do not start with GMV

This is one of the questions restaurant owners ask most often, and a strong GMV figure can hide the answer.

Many brands begin with “sales minus commission” and conclude that delivery is still worthwhile. A more complete view should at least account for:

> Revenue attributable to the restaurant  
> − platform commission, payment and delivery-related fees  
> − restaurant-funded discounts and subsidies  
> − food, packaging and incremental labour  
> − refunds, compensation and service losses  
> = channel contribution from that delivery order

This is not a full profit-and-loss statement. Rent, fixed labour and head-office costs still need to be treated under the restaurant's own financial approach.

But when deciding whether to keep investing in a platform, join a campaign, or accept orders during a particular time window, channel contribution is usually closer to the answer than GMV.

There is another cost that is easy to miss: **the store floor.**

Delivery orders arriving during peak periods can slow dine-in service. A platform campaign may bring incremental orders, but it can also create overtime, more mistakes and weaker reviews. These costs may not be allocated to every individual order immediately, but they should be visible in operating reviews.

So “does delivery make money?” is not only a formula. It is two questions:

**Does it make a direct channel contribution? And does it displace more valuable dine-in capacity during peak periods?**

Using platform GMV to judge store profitability is like using revenue to judge net profit: the direction may be right, but the number is not.

> **Delivery is not simply one more sale. It is the same sale delivered through a different cost structure.**

## What should be unified is not one number, but definitions, owners and data lineage

Making delivery and dine-in data usable does not require every platform to be replaced, nor does it require every dashboard to show one number.

Three foundations matter more.

### 1. One set of business definitions

What counts as a completed order? What counts as a cancellation? When is a discount a restaurant cost? When does a refund affect revenue?

These definitions do not need to erase local differences. But every system needs to map back to them. The most practical first step is a metric dictionary: what each number is called, what it includes and excludes, where it comes from, and how often it updates.

### 2. Clear owners and traceable data lineage

A number needs more than a definition. Someone must own that definition, and the number must be traceable back through the original order, platform adjustment, payment and settlement detail.

Platform products, POS products, promotional bundles, payments and settlement items all need clear mappings. Menus change, platform campaigns change, and providers change their fee rules. Those mappings can fail and need ongoing maintenance.

Without traceability, a metric dictionary becomes just another report that nobody trusts.

### 3. Clear responsibility for exceptions

When an order is missing, a refund has not returned, or a settlement amount is wrong, who handles it? The store, operations, finance, the platform owner or the system provider?

A “unified report” without ownership for exceptions becomes a report nobody believes.

## Connecting a new platform: ask six questions, then do three things

### Before connecting: make the platform answer six questions

Beyond whether the API works, these questions matter more:

1. At which status is an order considered confirmed, complete, cancelled or refunded?
2. How do products, bundles and modifiers map to the store's master items?
3. Who bears each discount, subsidy and campaign cost?
4. Where do commission, payment, delivery and other fees appear, and when are they deducted?
5. How are refunds, adjustments and platform compensation returned, and who reconciles them?
6. What dates govern settlement cycles, bank receipts and reporting periods?

### After connecting: do three things

**First, create a metric dictionary.** One page can be enough: what each number is called, how it is calculated, who owns it and when it is updated. Use the same one across the group.

**Second, retain data lineage for every number.** Every figure in a report should trace back to original orders, discounts, refunds, platform adjustments and settlement details. If it cannot be traced, it should not guide an important decision.

**Third, layer reports by role.** Store managers see shifts and exceptions. Operations sees channels and fulfilment. Finance sees settlements and cash. Head office sees same-definition comparisons. Each layer should answer its own questions, rather than borrow someone else's metric.

If these issues cannot be explained clearly, the system may be receiving orders, but the channel is not yet properly integrated.

This extends the point from my article on [multi-platform order integration](/en/blog/2026-08-04-multi-platform-delivery-how-en/): integration is not putting orders into the same list. It is bringing them into one executable operating workflow. The same is true at the data layer. Data does not become useful merely because it is centralised; it needs to be mapped, traceable and actionable when exceptions arise.

## Conclusion: align the questions before aligning the numbers

Delivery and dine-in data often disagree not because one system is wrong, but because each system records a different part of the transaction at a different point in time.

Platforms record what customers ordered. POS systems record what the store processed. Payment and settlement systems record how money moved. Finance records revenue and receivables. Operations decides whether a channel created real contribution.

Forcing these into one number removes the context everyone needs to make a decision.

> **One business can have many numbers. Every number should have a clear, traceable calculation.**

The better approach is to give every number a clear definition, a traceable source, a named owner and an appropriate user.

**Data begins to help restaurants make decisions when everyone knows both which number they are looking at and which question it cannot answer.**

---

The next article will ask the other side of the question: who legally owns this data—the platform, the restaurant or the system provider—and can it cross borders?

---

*Related reading: [POS Should Not Carry Everything: Why Restaurant Groups Need to Decouple Their Data](/en/blog/2026-09-07-data-decoupling-restaurant-group/)*
