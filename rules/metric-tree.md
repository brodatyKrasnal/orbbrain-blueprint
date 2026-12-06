# Metric tree

A metric tree breaks a company **output** (revenue) down into the **drivers** that produce it, until you reach **input metrics** your own projects can move. It turns "what should we work on?" into "which input moves the output most?" and gives you a reason to say no.

## Two tests for a good input metric

1. **Controllable** — your team can move it within a quarter.
2. **Predictive** — when it moves, the output above it moves too.

Fails test 1 → it belongs to someone else. Fails test 2 → vanity metric.

## How to build one (cause → effect)

1. Put the output at the top (usually revenue, or a North Star metric).
2. Split it into the standard revenue drivers: **new**, **expansion**, **retention**, plus **cost to serve**.
3. Under each driver, write the funnel steps that cause it (e.g. sign-up → activation → paid).
4. Mark which leaves *your* projects can move. Those are your KPIs.
5. For each KPI note: definition, data source, baseline, owner.
6. Every new project or request must point to a leaf it moves. If it points to none, it is a candidate to drop or defer.

## Measuring indirect value (no direct revenue)

When a feature is meant to improve adoption or retention rather than charge money, a usage counter proves nothing. Measure by **comparison**:

- **Cohort comparison:** retention/churn of adopters vs. similar non-adopters (same size, same plan, same tenure).
- **Before/after on the same account:** e.g. setup time or support tickets before vs. after adoption.

### Pitfall: selection bias

The most engaged customers adopt new features first, and they would have stayed anyway. Comparing "all adopters vs. all non-adopters" then makes any feature look like it reduces churn. Always compare like with like, or compare the same account before and after.

