# Product Analytics: Funnel, Cohort Retention and A/B Test

## Datasets
- **Cosmetics shop events** (funnel and retention): [Kaggle link](https://www.kaggle.com/datasets/mkechinov/ecommerce-events-history-in-cosmetics-shop). Five months of behaviour data, Oct 2019 to Feb 2020, from a cosmetics online store. Data credit: Kaggle and REES46.
- **Cookie Cats** (A/B test): [Kaggle link](https://www.kaggle.com/datasets/mursideyarkin/mobile-games-ab-testing-cookie-cats). Players randomly assigned to a first gate at level 30 or level 40.
- **Why two datasets:** the shop data shows what users did over time but has no randomly assigned groups, so it cannot test a change. Cookie Cats has randomly assigned groups but only one summary row per player, so it cannot support funnels or cohorts. Each covers what the other lacks. They are unrelated businesses, so findings from one do not transfer to the other.

## Questions

### Funnel
1. What share of sessions with a product view proceed to cart and then purchase? Which step has the steeper drop: view→cart or cart→purchase?
2. How does conversion change month by month?
3. Does conversion differ by price band and by brand (among rows where brand is known)?

### Cohort retention
1. What share of first-month users return in each subsequent month?
2. How does purchase retention compare with visit retention?
3. Is retention higher for first-month buyers than for first-month viewers?
4. How many days pass between a user's first and second order?
5. Which first-month cohort and price band produce the highest share of repeat buyers?

### A/B test
1. Does moving the first gate from level 30 to level 40 change the 7-day retention rate? (primary question)
2. Does it also change 1-day retention or the number of game rounds played?
3. Based on retention and engagement, should the gate move ship?

## Definitions and decisions

**Shop data**
- **Funnel unit:** session. Conversion is measured per session because it describes what happens in a single visit.
- **Retention unit:** user. Retention is measured per `user_id` because only users persist across months.
- **Cohort month:** the first calendar month in which a `user_id` has any event.
- **Retained in month N:** a user with at least one event in the Nth calendar month after their cohort month. **Purchase retention** uses purchase events instead of any event.
- **Viewer / buyer:** in the first month, a buyer has at least one purchase and a viewer has none.
- **Order:** all purchase events within one session (the data has no order ID).
- **Repeat buyer:** a user with 2 or more orders.
- **Price band:** all purchase events are split into three bands (low, mid, high) at the 33rd and 67th percentile of purchase price. A user's band is the band that contains the most of their purchases. Ties go to the higher band.
- **Price band in the funnel:** for funnel Q3, a session's band is based on the price of the products viewed in it, using the same three cut-offs. The user-level band above is used only for repeat-buyer analysis.
- **Missing fields:** `category_code` is 98% blank and is not used. `brand` is 43% blank, so brand analysis covers known brands only.

**A/B test (Cookie Cats)**
- **H0:** moving the gate from level 30 to level 40 makes no difference to 7-day retention.
- **H1:** 7-day retention differs between the two groups (two-sided).
- **Significance level:** 5%.
- **Smallest difference worth acting on:** 1 percentage point in 7-day retention (about 5.4% relative to an overall baseline of 18.61%). Chosen because a one-point change in week-one retention is meaningful at game scale. Revenue is not in the data, so this is a judgement, not a measured value.
- **Group-size check:** gate_30 has 44,700 players (49.6%) and gate_40 has 45,489 (50.4%). The split is close to even but not exact; a formal sample-ratio check is done in M5.

## Limitations
1. Anyone first seen in October 2019 may be an existing customer, so the October cohort may not be fully new.
2. Later cohorts have fewer months of follow-up, and the February cohort has none, so late-cohort retention cannot be compared fairly with early cohorts.
3. The period includes several holiday peaks, so month-to-month conversion changes may reflect seasonality as well as shop performance.
4. Buyers may retain better because they were already loyal, so retention differences show an association, not that buying causes loyalty.
5. `user_id` is assumed to represent one person, but this does not always hold. In a check on December 2019 only, most users had 1 to 4 sessions, but a small number of IDs had dozens to thousands of sessions (the highest had 5,366), which may be bots, shared devices or tracking artefacts. Other months were not checked yet. Analyses will be re-run excluding unusually active IDs to see whether conclusions change.
6. `category_code` is 98% blank and `brand` is 43% blank, which limits product-level analysis.
7. Cookie Cats counts game rounds only for the first 14 days after install and has no revenue data, so the ship decision rests on retention and engagement alone.
8. The two datasets come from unrelated businesses, so findings do not transfer between them.
