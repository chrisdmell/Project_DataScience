# eBay Analytics Manager interview preparation
 
**You:** ebay JD is this - help me prepare -
 
**Location:** Bangalore
**Experience:** 6–9 years
 
**About the Role**
We are looking for an Analytics Manager to drive data-driven decision-making for eBay's Incentives Strategy, focusing on Promotions and Special Pricing. This role sits at the intersection of analytics, product, and business strategy, and is critical in optimizing how incentives are designed, targeted, and evaluated at scale.
 
**Key Responsibilities**
- Drive analytics for promotion sizing, targeting, and overall incentives strategy.
- Build scalable frameworks to measure and automate promo ROI and performance tracking.
- Analyze seller behavior and inventory patterns, including cross-platform overlap, to inform pricing and incentive decisions.
- Apply advanced analytics and machine learning techniques for segmentation, targeting, and impact measurement.
- Partner with cross-functional teams to translate insights into actionable business strategies.
 
**Basic Qualifications**
- 6–9 years of experience in analytics, data science, or related roles.
- Strong problem-solving and analytical skills with a business-first mindset.
- Proficiency in SQL and Python/R for data analysis.
- Experience with experimentation (A/B testing) and statistical methods.
- Strong data visualization and storytelling skills.
 
**Preferred Qualifications**
- Exposure to applied machine learning (segmentation, prediction models, causal inference).
- Experience working on pricing, promotions, or marketplace/e-commerce problems.
- Familiarity with large-scale data environments (e.g., Spark, Hive, BigQuery).
- Exposure to AI tools, automation frameworks, or agentic AI workflows.
- Experience working with cross-functional global teams.
 
**What We're Looking For**
- Ability to translate ambiguous business problems into structured analytical frameworks.
- Strong ownership mindset and ability to drive end-to-end impact.
- Curiosity to explore new techniques, especially in AI and automation.
- Balance of technical depth and business acumen.
 
**Why Join Us**
- Opportunity to work on high-impact, revenue-driving problems.
- Exposure to cutting-edge analytics and AI applications in e-commerce.
- Collaborative environment with strong cross-functional learning.
 
**Claude:** To give you the best prep plan, let me know a bit about where you're starting from.
 
*[Claude asked: current background; weakest area relative to the JD; time to prep]*
 
**You:**
- Background: Analytics / data science
- Weakest area: Promotions / pricing domain
- Time: 1–2 days
 
**Claude:** *[Claude generated an interactive prep plan, "ebay_analytics_manager_prep", reproduced below as text.]*
 
## Interactive plan: eBay analytics manager prep
 
### Priority focus — what to spend your 1–2 days on
 
- **Day 1 morning — Promotions & incentives domain.** Your weakest area — go here first. Learn: promo ROI framework, buyer vs seller incentives, GMV vs margin tradeoffs, incrementality (would the buyer have bought anyway?). eBay-specific: seller promotions, Promoted Listings, price floor mechanics.
- **Day 1 afternoon — Measurement framework: promo lift & incrementality.** Must know: A/B testing for promos, holdout groups, difference-in-differences, synthetic control. eBay interviewers will probe whether you can design a test where randomization is hard (e.g. a seller-level promo affecting buyer feed).
- **Day 2 morning — Segmentation & targeting ML angle.** They want applied ML, not research. Focus on: RFM segmentation, propensity to redeem, uplift modeling (treated vs control response), budget allocation across segments. Frame past work in these terms.
- **Day 2 afternoon — Story bank + eBay research.** Lock in 4–5 STAR stories. Research: eBay's Seller Hub, Promoted Listings, eBay's Q1/Q2 2025 earnings commentary on seller incentives, any recent eBay Ads news.
 
### Domain crash course — promotions & pricing
 
- **Promo ROI anatomy.** Gross ROI = (incremental GMV × take rate) − promo cost. Incremental GMV = total GMV from promo cohort − what they would have spent anyway (the counterfactual). Key risk: *subsidizing existing intent* — giving a coupon to someone who'd buy regardless. This is the core incrementality problem.
- **Types of incentives on a marketplace.**
  - Buyer-side: coupons, cashback, free shipping thresholds, loyalty points
  - Seller-side: fee discounts, promoted listing credits, special pricing for top sellers, volume bonuses
  - Two-sided: events like Flash Deals — platform funds discount split between buyer experience and seller acquisition
- **Cross-platform overlap (eBay-specific signal).** JD explicitly mentions this. eBay competes with Amazon, Walmart, Poshmark etc. Key questions: Are sellers listing the same SKUs cheaper elsewhere? How does cross-platform pricing affect conversion? How do you build a data product to detect and act on this?
- **Promo targeting logic.** Best practice: target buyers/sellers with high *uplift probability*, not just high spend. Uplift model outputs: always-buyers (waste), never-buyers (waste), persuadables (target), sleeping dogs (avoid — promo may backfire). Mention Qini curves / uplift modeling if ML angle comes up.
 
### Likely questions
 
**Domain — expect this**
- *Problem framing:* "How would you build a framework to decide which sellers to give a promotional discount to, and how much?" — Hit: segmentation → uplift modeling → budget optimization → measurement. Mention ROI guardrails.
- *Measurement design:* "A promo ran last quarter. How do you measure whether it actually drove incremental GMV?" — Structure: define incrementality, identify counterfactual, discuss A/B vs holdout vs DiD depending on how promo was rolled out.
 
**Technical**
- *Experimentation:* "How do you A/B test a seller promotion where both test and control sellers compete for the same buyers?" — Network effects / SUTVA violation. Solutions: geo-based holdout, time-based switching, switchback experiments.
- *ML application:* "How would you build a model to predict which buyers are most likely to redeem a coupon and make an additional purchase they wouldn't have otherwise?" — Uplift model vs response model — know the difference. Features: recency, frequency, category affinity, past promo behavior.
 
**Behavioral**
- *Ambiguity handling:* "Tell me about a time you had to define your own problem and build an analytical framework from scratch."
- *Cross-functional:* "Give an example of influencing a product or business decision with data when there was resistance."
 
### Story prep — 4 slots to fill
 
- **Must have — Ambiguous → structured:** A time you turned a vague business question into a rigorous analytical framework. Show: how you scoped it, what you measured, what decision it drove.
- **Must have — Experiment design:** A/B test or quasi-experiment you designed or improved. Emphasize: why the design matters, what bias you avoided, how you communicated results.
- **Strong signal — ML / segmentation impact:** A model or segmentation that drove a business outcome. Tie to revenue, cost savings, or targeting efficiency — not just model accuracy.
- **Strong signal — Cross-functional influence:** When your insight changed a product/business decision. Show: how you communicated uncertainty, handled pushback, and tracked downstream impact.
 
---
 
**Claude:** **The core insight for this role:** eBay wants someone who can close the loop between *designing* a promo, *targeting* it intelligently, and *proving* it worked — not just running SQL dashboards. The incrementality measurement angle is the highest-leverage thing to sharpen given your weak spot.
 
**Biggest risk in the interview:** Sounding like a reporting analyst. Every answer should connect to a decision made or revenue/cost outcome, not just "I built a dashboard" or "I ran a model."
 
**One thing to know cold before walking in:** The difference between a *response model* (predicts who will buy) and an *uplift model* (predicts who will buy *because of* the promo). If they ask any targeting question, leading with that distinction signals you understand incentives analytics specifically, not just generic ML.
 
**You:** Explain eBay promotions and incentives strategy — how promo ROI is measured, incrementality, and seller vs buyer incentive tradeoffs
 
**Claude:** *[Claude ran two web searches: "eBay promotions incentives strategy seller buyer 2024 2025" and "eBay incentives strategy GMV enthusiast buyers incrementality 2025 earnings".]*
 
Good context from the real earnings data — this makes the answer much more grounded. Here's the full picture:
 
---
 
## eBay promotions & incentives — what you need to know
 
### The business context (know this cold)
 
eBay's core incentives problem is a **two-sided marketplace tension**: they need enough good inventory (sellers) and enough engaged buyers, but the levers that attract one side can hurt the other.
 
The key metric eBay obsesses over is **Enthusiast Buyers** — buyers with at least 6 purchase days and $800+ annual spend, measured on a trailing 12-month basis. The top ~20% of "enthusiast" buyers generate roughly 75% of GMV. Incentives strategy is essentially: how do you grow and retain this cohort cost-efficiently?
 
---
 
### eBay's actual promo toolkit
 
**Seller-side tools:**
 
Promoted Listings Standard is commission-based — the seller only pays if a promoted listing results in a sale. Promoted Listings Advanced works on a CPC model, placing listings at the top of search results with the seller paying per click.
 
Seller Hub Promotions let sellers run bulk discounts, custom coupon codes, and category-wide price drops.
 
eBay also runs **platform-funded seller incentives** — fee-free selling in the UK across most categories and 0% fee promotions in some categories for business sellers — to attract or retain sellers, especially against competitors like Vinted.
 
**Buyer-side tools:**
 
Tiered discount offers designed to incentivize buyers to use BNPL on higher-ticket items (e.g. Klarna partnership coupons). Platform-funded coupons with spend thresholds (e.g. $50 off $125+). Shipping investments using tiered buyer-facing incentives to reduce all-in purchase costs, particularly important for lower-ASP fashion items, driving increased conversion and customer acquisition.
 
---
 
### How promo ROI is measured — the framework
 
This is the core of what you'll be tested on. Think in three layers:
 
**Layer 1: Gross metrics** (what leadership sees)
- GMV uplift from promo cohort
- Conversion rate lift
- New buyer acquisition count
 
**Layer 2: Net metrics** (what the analytics team argues about)
- Incremental GMV = GMV from promo cohort − counterfactual GMV (what they'd have spent without the promo)
- Net margin impact = incremental GMV × take rate − promo cost
- CAC (customer acquisition cost) for new buyers sourced via promo
 
**Layer 3: Long-term metrics** (what makes or breaks the strategy)
- Retention curve post-promo: do buyers return at higher rates?
- LTV of promo-acquired vs. organic buyers
- Repeat purchase rate — did the promo change behavior or just timing?
 
**The eBay-specific trap to know:** eBay defines GMV as the total value of all paid transactions inclusive of shipping fees and taxes — meaning when shipping prices rise, eBay gets an automatic GMV bump without actually increasing sales. An analyst who conflates GMV lift with promo ROI without stripping out these effects looks naive. Always ask: *what's driving the numerator?*
 
---
 
### Incrementality — the hardest and most important concept
 
**The core problem:** If you give a coupon to someone who was going to buy anyway, you've wasted money. Incrementality measures how much of the observed outcome *wouldn't have happened* without the promo.
 
**The eBay-specific complication:** Once buyers get used to receiving discounts, they'll often wait for a sale before making a purchase, creating "one and done" or only occasional buying patterns. This is a real risk eBay has lived through — their previous CEO used heavy discounting, the current CEO criticized it, then ended up doing the same thing. You can reference this as a concrete example of *negative incrementality at the cohort level*.
 
**How to measure it:**
 
| Method | When to use | eBay application |
|---|---|---|
| A/B holdout | Best — randomize who gets the promo | Buyer-level coupons where spillover is low |
| Geo holdout | When buyer/seller markets overlap | Seller fee promotions that affect entire category |
| Diff-in-differences | Pre/post with matched control group | Policy changes (e.g. fee-free UK rollout) |
| Synthetic control | No clean control exists | Platform-wide events or seasonal promos |
 
The reason A/B is hard at eBay: a seller-side promo (e.g. fee discount) changes what a seller lists, which changes what buyers see in search — so control group buyers are *contaminated* by the treatment. This is the SUTVA violation (Stable Unit Treatment Value Assumption). Know this term.
 
---
 
### Seller vs. buyer incentive tradeoffs
 
This is the strategic tension the role sits at. Map it clearly:
 
**Buyer incentives (coupons, cashback, free shipping):**
- Pros: direct conversion lift, measurable short-term GMV, can be targeted precisely
- Cons: platform-funded cost, trains price sensitivity, subsidizes existing intent, low LTV if buyer doesn't return
- eBay's version: eBay offered a $50 coupon requiring a $125+ purchase to drive AOV and activate lapsed buyers
 
**Seller incentives (fee discounts, promoted listing credits):**
- Pros: improves supply quality and quantity, better listings → better buyer experience → flywheel
- Cons: hard to attribute GMV lift (is it the fee discount or the better listings?), sellers may pocket the margin not pass it to buyers
- eBay's version: ad fee discounts for Promoted Listings to get more sellers onto the ad platform — first-party advertising revenue grew nearly 23% to $496 million in Q3 2025, suggesting the strategy of subsidizing sellers to adopt ads is working
 
**The right answer in an interview when asked to choose:** *It depends on the bottleneck.* If conversion is fine but inventory is thin, invest seller-side. If supply is healthy but buyers aren't finding or trusting listings, invest buyer-side. eBay's actual problem (stalled Enthusiast Buyers at 16M for ~3 years) suggests the bottleneck is buyer engagement, not seller supply.
 
---
 
### One sharp observation to use in the interview
 
eBay Live buyers spend 70% more than comparable non-live buyers, with roughly half of that incremental spend occurring outside of live events — creating a strong halo effect for the core marketplace. This is a live example of *durable incrementality* — the promo or activation (live shopping) changes downstream behavior, not just the immediate transaction. If asked about what good incentive design looks like, use this: incentives that change the buyer's relationship with the platform, not just their next purchase.
 
**You:** What are the latest developments in eBay seller promotions and incentives strategy in 2025?
 
**Claude:** I already pulled the freshest eBay earnings data in my last search — let me synthesize what's relevant from those results rather than re-searching.
 
---
 
## eBay incentives strategy: what actually happened in 2025
 
### The arc of the year
 
eBay entered 2025 still struggling with stalled Enthusiast Buyer growth — the metric had been stuck at 16M since Q4 2022, despite significant discounting aimed specifically at trying to move it. The strategy for most of the year was essentially: spend more on incentives, hope the cohort grows.
 
By year-end, it worked — partially. Enthusiast buyers reached 16 million at end of 2025 with spend per enthusiast exceeding $3,300, and US active buyers grew 6% and enthusiast buyers grew 9% year-over-year by Q2 2026 — suggesting the 2025 investments finally compounded.
 
---
 
### Key moves on the seller side
 
**Fee discounts as adoption lever for ads:**
eBay offered ad fee discounts to entice sellers to try Promoted Listings, and it worked at scale. First-party advertising revenue reached $517 million in Q4 2025, with nearly 1.2 billion of 2.5 billion listings using Promoted Listings.
 
**Fee-free selling to hold supply:**
eBay introduced fee-free selling in the UK across most categories and 0% fee promotions through year-end in some categories for business sellers, to quell backlash from C2C initiatives and keep sellers from defecting to Vinted Pro.
 
---
 
### Key moves on the buyer side
 
**Coupon escalation:**
eBay upped the ante on buyer coupons — moving from a $15 discount to a $50 coupon requiring a $125+ purchase, targeted at boosting average order value.
 
**BNPL-linked incentives:**
Tiered discount offers were designed to incentivize buyers to use BNPL on higher-ticket items via the Klarna partnership.
 
**Shipping as an incentive lever:**
Shipping investments used tiered buyer-facing incentives to reduce all-in purchase costs, particularly important for lower-ASP fashion items, driving increased conversion and customer acquisition.
 
**eBay Live:**
eBay Live buyers spent 70% more than comparable non-live buyers, with roughly half of that incremental spend occurring outside of live events — creating a strong halo effect for the core marketplace. This became one of their most cited examples of durable incrementality.
 
---
 
### The underlying tension — useful for your interview
 
The return to heavy discounting was notable because CEO Jamie Iannone had been highly critical of previous CEO Devin Wenig's frequent platform-funded discounts in 2018–2019. Those 15–20% off flash sales proved to be a double-edged sword — once buyers get used to receiving discounts, they'll often wait for a sale before making a purchase, creating occasional buying patterns.
 
This is live evidence of the **discount dependency trap** — exactly the incrementality problem you'd be hired to solve. A sharp interview answer: *"eBay's own history shows why measuring true incrementality matters — the 2018 discount cycle showed that GMV lift during a promo can mask deteriorating baseline behavior. The analytics challenge is separating genuine behavior change from pull-forward."*
 
---
 
**Bottom line for your prep:** eBay's 2025 incentives story is one of escalating spend to move a single stubborn metric (Enthusiast Buyers), with mixed efficiency. The role you're interviewing for exists precisely because they need rigorous ROI measurement and smarter targeting — not just more discount volume.
 
**You:** To give you the best prep plan, let me know a bit about where you're starting from.
 
**Claude:** It looks like that was the onboarding question from the start of our session — you've already answered it and we're deep into prep mode.
 
What would you like to work on next? Some options:
 
- **Mock interview** — I ask you a question, you answer, I give feedback
- **Story structuring** — pick one of your real experiences and we tighten it for this role
- **Technical deep dive** — uplift modeling, experiment design under network effects, causal inference
- **eBay-specific Q&A** — anything else about their business, competitors, or strategy
 
**You:** ask that Q to me again
 
**Claude:** Here it is:
 
---
 
**"How would you build a framework to decide which sellers to give a promotional discount to, and how much?"**
 
Take your time — answer as you would in the interview. I'll give feedback after.
 
**You:** no the initial Q.
 
**Claude:** Got it — you want to restart the prep flow from scratch?
 
*[Claude asked again: current background; weakest area; time to prep]*
 
**You:**
- Background: Analytics / data science
- Weakest area: ML / causal inference
- Time: 1 day
 
**Claude:** *[Claude generated a second interactive plan, "ebay_ml_causal_prep_1day", reproduced below as text.]*
 
## Interactive plan: eBay ML & causal inference — 1 day
 
### 1-day schedule
 
- **Morning (2–3 hrs) — Uplift modeling vs response modeling.** The single most important ML concept for this role. Know the four quadrant model cold: always-buyers, never-buyers, persuadables, sleeping dogs. Be able to explain why response models waste budget.
- **Late morning (1–2 hrs) — Causal inference methods.** DiD, synthetic control, propensity score matching. Know when to use each. eBay will ask about measuring seller fee discount impact — a classic quasi-experiment setup.
- **Afternoon (1–2 hrs) — Experimentation under network effects.** SUTVA violations, geo holdouts, switchback experiments. eBay's two-sided marketplace makes clean A/B hard — this is a high-signal topic to know.
- **Evening (1 hr) — Story mapping + eBay context.** Map your actual ML/analytics work to these concepts. You don't need to have done uplift modeling — you need to be able to discuss how you'd approach it.
 
### ML concepts
 
- **Uplift modeling (most important).** Response model asks "who will buy?" — wrong for promos. Uplift model asks "who will buy *because of* the promo?" — right. Four segments: Persuadables → target; Always-buyers → waste to target; Never-buyers → waste to target; Sleeping dogs → avoid (promo backfires). Model output: individual treatment effect estimate. Rank by uplift, allocate budget top-down.
- **Segmentation for incentives (important).** RFM is the baseline — know it but don't lead with it. More sophisticated: behavioral clustering (categories, price bands, time-of-day), propensity-based tiers, LTV-based segments. For eBay: seller segmentation by listing volume, category mix, cross-platform presence, fee sensitivity.
- **Budget allocation across segments (important).** Once you have uplift scores, allocate budget to maximize expected incremental GMV subject to a cost constraint. Constrained optimization — sort by ROI, fund top cohorts until budget exhausted. Marginal ROI framework: keep allocating until marginal return = marginal cost.
- **Causal ML: double ML / DML (good to know).** When you can't randomize but have rich observational data. Residualizes both treatment and outcome on controls, then regresses residuals. More robust than naive OLS for estimating treatment effects. Mention this if asked about "going beyond A/B testing" — signals ML depth.
 
### Causal inference
 
- **Difference-in-differences (must know).** Treated vs control, before vs after. Estimate = (treated post − treated pre) − (control post − control pre). Key assumption: parallel trends. eBay application: UK fee-free selling rollout — compare UK seller behavior vs comparable non-UK sellers before/after.
  ```
  ATT = (Y_treated_post - Y_treated_pre)
      - (Y_control_post - Y_control_pre)
  ```
- **Synthetic control (must know).** When no clean control group exists. Build a weighted combination of control units that mimics the treated unit pre-intervention, then extrapolate. Gap post-intervention = causal effect. eBay application: platform-wide promo events where every user is treated.
- **Propensity score matching (important).** Estimate P(treatment | covariates) with logistic regression. Match treated units to similar untreated units on propensity score. eBay application: sellers who opted into a fee discount vs those who didn't — match on seller size, category, listing volume.
- **SUTVA & network effects (important).** Violated when treatment of one unit affects outcomes of another — common in marketplaces. Example: give seller A a fee discount → they list more → buyers in control group now see better inventory → control group is contaminated. Solutions: geo-based randomization, time-based switchback experiments, cluster randomization by seller category.
 
### Likely ML/causal questions
 
- **Very likely —** "How would you decide which sellers to target with a fee discount?" Lead with: response model vs uplift model distinction → build uplift model → features (listing velocity, cross-platform overlap, price elasticity signals) → evaluate with Qini/AUUC curve → allocate budget by expected incremental GMV per dollar spent.
- **Very likely —** "eBay ran a platform-wide promo. How do you measure if it worked?" No holdout possible (everyone got it). Options: synthetic control using pre-period, comparable time windows, or similar markets. Walk through parallel trends assumption. Flag: eBay GMV includes shipping — strip that out before attributing promo lift.
- **Likely —** "You want to A/B test a seller incentive but sellers and buyers overlap. How do you design it?" Name the SUTVA violation. Propose: geo holdout (randomize by city/region), cluster randomization by category, or switchback (time-based). Tradeoffs: geo holdout loses power, switchback assumes no carryover effects.
- **Likely —** "Walk me through a model you'd build for promo targeting." Structure: problem framing → data (recency, frequency, category affinity, past promo behavior, price sensitivity) → model choice (uplift/two-model approach) → evaluation (Qini curve, incremental revenue per dollar) → deployment (scoring, threshold, budget allocation) → monitoring (post-promo lift vs predicted).
- **Possible —** "How would you measure long-term LTV impact of giving a new buyer a coupon?" Short-term: immediate redemption and purchase. Long-term: retention curve at 30/60/90 days, repeat purchase rate, category expansion. Challenge: attribution — use matched cohort or instrument. Flag discount dependency risk.
 
---
 
**Claude:** With only 1 day, the single highest-leverage thing is getting the **uplift model vs response model** distinction fully internalized — it's the concept that separates someone who's "done ML" from someone who understands ML *for incentives specifically*. That one distinction will land well in almost every technical question they ask.
 
The "likely questions" tab gives you the 5 most probable ML/causal questions to rehearse out loud. Use the ↗ buttons to go deeper on anything that feels shaky.
 
**You:** lets do both
Uplift modeling vs response modeling
 
Causal inference methods
 
**Claude:** Let's go one at a time so you can actually absorb it. Starting with the more important one:
 
---
 
## Uplift modeling vs response modeling
 
### The core problem with response models for promos
 
A response model predicts: *"Will this person buy?"*
 
That sounds useful, but it's the wrong question for promotions. The people most likely to buy are often people who were going to buy anyway. If you give them a coupon, you've just subsidized a purchase that would have happened regardless — pure cost, zero incremental revenue.
 
### The right question
 
An uplift model predicts: *"Will this person buy **because of** the promo?"*
 
The difference is a counterfactual: what would have happened without the intervention?
 
### The four segments — know these cold
 
Every person in your target population falls into one of four buckets:
 
| Segment | Without promo | With promo | Action |
|---|---|---|---|
| Persuadables | Won't buy | Will buy | **Target these** |
| Always-buyers | Will buy | Will buy | Waste — skip |
| Never-buyers | Won't buy | Won't buy | Waste — skip |
| Sleeping dogs | Will buy | Won't buy | Actively avoid |
 
Sleeping dogs are real — some buyers resent being marketed to, or a promo signals low quality and pushes them away. A response model would happily target always-buyers (high predicted P(buy)) while missing persuadables entirely.
 
### How uplift models are built — the two-model approach
 
The most common practical method:
 
1. Train a model on the **treated group** (got promo) → predicts P(buy | treated)
2. Train a model on the **control group** (no promo) → predicts P(buy | not treated)
3. Uplift score = P(buy | treated) − P(buy | not treated)
4. Rank everyone by uplift score, allocate budget top-down
 
You need a randomized experiment (past A/B test) to generate the training data — one group got the promo, one didn't, you have outcomes for both.
 
### Features for eBay promo uplift model
 
- Recency of last purchase, purchase frequency
- Past promo redemption rate (high redeemer → might be always-buyer)
- Category affinity and price band (are they price-sensitive in this category?)
- Time since last visit vs last purchase (browsing without buying = persuadable signal)
- Cross-platform behavior if available (shopping elsewhere = competitive pressure = higher uplift potential)
 
### How to evaluate it — the Qini curve
 
You can't use standard accuracy metrics because you never observe both outcomes for the same person (the fundamental problem of causal inference). Instead:
 
Plot cumulative incremental gains as you target more people in order of their uplift score. A good model curves up steeply early (highest-uplift people targeted first), then flattens. The area under this curve (AUUC) is your metric. A random targeting policy is the baseline — your model should beat it substantially.
 
### The interview answer structure
 
If asked *"how would you target sellers/buyers for a promo"*, your opening line should be:
 
*"The key distinction I'd start with is response modeling vs uplift modeling — a response model predicts who's likely to convert, but for promotions we want to predict who converts **because of** the promo. Those are different populations, and optimizing for the wrong one wastes budget on always-buyers."*
 
That one sentence signals you understand incentives analytics specifically, not just generic ML.
 
---
 
Ready to move to causal inference methods? Or want to drill this with a practice question first?
 
**You:**
1. Train a model on the treated group (got promo) → predicts P(buy | treated)
2. Train a model on the control group (no promo) → predicts P(buy | not treated)
3. Uplift score = P(buy | treated) − P(buy | not treated)
4. Rank everyone by uplift score, allocate budget top-down
 
**Claude:** Good to pause here — this is worth understanding deeply because interviewers often probe exactly this.
 
### What you're actually doing in steps 1 & 2
 
You train **two separate models** on the same features (recency, frequency, category affinity, etc.), but on different subsets of your historical data:
 
- Model T: trained only on rows where `treatment = 1` → learns "given someone got the promo, what predicts purchase?"
- Model C: trained only on rows where `treatment = 0` → learns "given someone didn't get the promo, what predicts purchase?"
 
Then for a **new person** (not in training data), you run their features through **both** models and subtract:
 
```
uplift = Model_T.predict(features) - Model_C.predict(features)
```
 
This is their estimated individual treatment effect — how much the promo moves the needle for them specifically.
 
### Why you need a past A/B test
 
This only works if treatment was **randomly assigned** historically. If sellers who got the fee discount were specifically chosen (e.g. top sellers), then Model T learns "top seller behavior" not "promo effect." The two models become incomparable and the subtraction is meaningless.
 
If you don't have a clean past experiment, you need causal inference methods instead — which is exactly what we'll cover next.
 
### The practical limitation to mention in interviews
 
The two-model approach has high variance — you're subtracting two noisy estimates, so errors compound. More sophisticated alternatives:
 
- **X-learner**: better when treatment/control group sizes are very unequal
- **R-learner**: directly minimizes a causal loss function, generally more stable
- **Causal forests**: non-parametric, handles heterogeneous effects well
 
You don't need to implement these — just knowing they exist and why (variance reduction) signals depth.
 
### The one thing interviewers check
 
They'll ask: *"How do you evaluate whether your uplift model is good?"*
 
Wrong answer: accuracy, AUC, precision/recall.
 
Right answer: **Qini curve / AUUC** — because you never observe both outcomes for the same person, standard metrics don't apply. You evaluate by sorting people by predicted uplift, targeting them top-down, and measuring *actual* incremental lift in each decile. If your model is good, the top decile should show large positive lift and the bottom decile near-zero or negative.
 
---
 
Ready for causal inference methods now?
 
**You:** wait, we had made a model to predict probability of users to churn out (and not return) in the festive window - so that using highest probable churners we spend some marketing budget on those. we used a lightGBM model. help me see this in the interview
 
**Claude:** This is a great story — but as stated, it's a **response model**, not an uplift model. That's actually fine, but you need to frame it correctly and show you understand the limitation, because that's what separates a good answer from a great one.
 
---
 
### What you actually built
 
A churn propensity model: P(churn) for each user → rank by churn probability → target top churners with marketing spend.
 
The implicit assumption: *high churn probability = high uplift from intervention.* That may or may not be true.
 
---
 
### The limitation an interviewer will probe
 
Some of those high-churn-probability users were going to churn regardless of what you did (never-buyers equivalent). Others would have come back on their own. You were targeting *predicted churners*, not *persuadable churners*.
 
**The right answer isn't to apologize for this — it's to show you see it.**
 
---
 
### How to tell this story in the interview
 
Structure it as: what we did → what it achieved → what I'd do differently now.
 
> *"We built a LightGBM churn propensity model ahead of the festive window to prioritize marketing spend. Features included recency, purchase frequency, category engagement drop-off, and session activity signals. We scored the user base, targeted the top decile of predicted churners with re-engagement offers, and saw [X]% improvement in festive retention for that cohort.*
>
> *In retrospect, the model identified likely churners well, but it was a response model — it didn't separate persuadable churners from those who'd either return anyway or were genuinely lost regardless of spend. If I were doing this now, I'd layer in an uplift model on top: use the churn score to filter the at-risk population, then within that population estimate who actually responds to the marketing intervention. That would tighten budget allocation significantly."*
 
---
 
### Why this framing works
 
It shows three things at once:
 
- You shipped a real ML model with business impact (credibility)
- You understand the conceptual gap between response and uplift (depth)
- You know what better looks like and can articulate the path (growth mindset)
 
That's a stronger answer than someone who claims they built a perfect uplift model — because it's honest, grounded, and shows genuine understanding of the tradeoff.
 
---
 
What was the actual outcome / lift you saw? I can help you sharpen the numbers into the story.
 
**You:** dont even remember now. but we were measuring how many of them came back, how many made txns , and worth how much
 
**Claude:** Perfect — those are exactly the right metrics. You don't need exact numbers, you can frame it as directional impact.
 
---
 
### How to handle "what was the result?" without exact numbers
 
Two honest options:
 
**Option 1 — directional framing:**
> *"We tracked three things: re-activation rate (did they return to the platform), transaction rate (did they transact), and GMV contribution from the reactivated cohort. The targeted group outperformed the untargeted baseline on all three — I don't have the exact figures in front of me but the directional result justified continuing the program into the next festive cycle."*
 
**Option 2 — flip to methodology:**
> *"The more interesting measurement challenge was defining the counterfactual — we had to establish what 'would have happened anyway' to isolate true reactivation lift. We used [holdout group / matched cohort / prior festive window as baseline] for that."*
 
Option 2 is stronger if they press — it pivots from "I don't remember the number" to "here's the harder analytical question I was thinking about."
 
---
 
### One thing to nail down before the interview
 
Do you remember roughly: did you have a holdout group (users you didn't market to, to compare against)? Or did you measure lift some other way?
 
That detail matters — it's the difference between "we measured outcomes" and "we measured incremental outcomes." The latter is what eBay cares about.
 
**You:** we kept a holdout by randomly assigning our at-risk users into test and control
 
**Claude:** That's the detail that elevates the whole story. You didn't just build a model — you ran a proper experiment. That's exactly what eBay wants.
 
---
 
### Your story, fully assembled
 
> *"Ahead of the festive window, we identified at-risk users likely to churn using a LightGBM propensity model — features included recency, purchase frequency, category engagement drop-off, and session activity. We randomly split the at-risk cohort into test and control, marketed only to the test group, and measured three things: re-activation rate, transaction rate, and GMV from the reactivated cohort. The holdout let us isolate true incremental lift rather than just observed recovery.*
>
> *In retrospect, the model was a response model — it identified likely churners but didn't distinguish persuadable churners from those who'd return anyway or were genuinely lost. If I were building this today, I'd layer uplift modeling within the at-risk population to tighten budget allocation — targeting the persuadables, not just the highest churn-probability users."*
 
---
 
That's a complete, honest, technically sophisticated answer. The holdout group is what makes it — without it you'd just have "we sent offers and people came back." With it, you have an experiment with a counterfactual.
 
One line to memorize: **"the holdout let us isolate true incremental lift."** That phrase alone signals you think causally, not just descriptively.
 
Ready to move to causal inference methods?
 
**You:** how do i even do an uplift model in this case??
suppose i have identifies at-risk users and kept them in deciles. if i pick say top 3 deciles and want to do further uplift modeling on them - how will it work? wont it require certain pre-requsites
 
**Claude:** Great question — and yes, there are prerequisites. Let me be direct about what's actually feasible here.
 
---
 
### What uplift modeling requires
 
To train an uplift model you need **historical data where treatment was randomized** — meaning a past experiment where some at-risk users got the intervention and some didn't, and you recorded outcomes for both.
 
Specifically you need rows that look like:
 
```
user_id | features | treatment (0/1) | outcome (returned? transacted?)
```
 
With random assignment across both 0 and 1.
 
---
 
### In your case — you already have this
 
Your holdout experiment generated exactly this dataset:
 
- `treatment = 1` → got the marketing offer
- `treatment = 0` → holdout, got nothing
- Outcome → returned, transacted, GMV
 
So you *can* train an uplift model retrospectively on that data, then use it to score future at-risk cohorts.
 
---
 
### How it would work, step by step
 
**Step 1 — Filter to your at-risk population**
Churn model scores everyone → take top 3 deciles. This is your universe. Uplift modeling happens entirely within this group.
 
**Step 2 — Use your past experiment data to train the uplift model**
Two-model approach:
```
Model_T: train on (top 3 deciles ∩ treatment=1), predict P(return)
Model_C: train on (top 3 deciles ∩ control=0), predict P(return)
 
uplift_score = Model_T.predict(user) - Model_C.predict(user)
```
 
**Step 3 — Score next festive cycle's at-risk users**
Run this festive season's top-3-decile users through both models, compute uplift score, rank them.
 
**Step 4 — Allocate budget by uplift score**
Top uplift → spend here. Low or negative uplift → skip even if churn probability is high.
 
---
 
### The prerequisites honestly
 
| Prerequisite | Do you have it? |
|---|---|
| Past randomized experiment | Yes — your holdout |
| Sufficient sample size in both arms | Depends — need enough users in test & control within top 3 deciles |
| Outcome recorded at user level | Yes — return, transaction, GMV |
| Features available at prediction time | Likely yes — same signals as churn model |
 
The one real risk: **sample size**. If your top-3-decile holdout group is small (say a few thousand), the two-model subtraction gets noisy. That's when you'd consider X-learner or causal forests which handle small samples better.
 
---
 
### The interview punchline
 
> *"Our holdout experiment actually generated the labeled data needed to train an uplift model. The churn model is a first-stage filter — narrows to at-risk users. The uplift model is a second-stage ranker — within that population, who actually responds to the intervention? The two work together: churn model for eligibility, uplift model for prioritization."*
 
That two-stage framing is clean, practical, and directly applicable to eBay's incentives targeting problem.
 



# eBay manager data science interview prep
 
**You:** i have an interview with ebay for manager data science (analytics). please find the JD and help me prepare.
 
**Claude:** *[Claude searched the web for "eBay Manager Data Science Analytics job description 2026" and fetched a job-listing page.]*
 
Good, I have a solid picture of the JD. Before I build your prep guide, let me ask a couple of things to make it actually useful:
 
*[Claude asked: which role/domain (Shipping Analytics, C2C / Seller Analytics, Promotions / Incentives Analytics, Not sure); biggest prep concern]*
 
**You:**
- Role/domain: Not sure / different role
- Biggest concern: Technical depth (stats, experimentation, SQL/Python)
 
**Claude:** Can you share the JD or job link? That'll let me tailor the technical prep precisely to what they're testing for.
 
In the meantime, here's what's consistent across all eBay Manager, Data Science – Analytics roles on the technical side:
 
---
 
## Core Technical Areas to Prep
 
### 1. Experimentation / A/B Testing (highest weight)
This is eBay's biggest differentiator in interviews for this level.
 
**Expect questions like:**
- "How would you design an experiment to measure the impact of a new shipping label UI?"
- "Your A/B test shows a 2% lift in conversion but p=0.06. What do you do?"
- "How do you handle network effects / interference in a marketplace experiment?"
 
**Key concepts to be sharp on:**
- Power analysis — how to calculate sample size, how effect size and variance affect it
- CUPED / variance reduction techniques
- Switchback tests, cluster-level randomization (for marketplace/two-sided platforms)
- Multiple testing correction (Bonferroni, BH)
- Novelty effects and when to run holdout groups
- Metric selection: guardrail vs. primary metrics, OEC
 
---
 
### 2. Statistics Fundamentals
- When to use t-test vs. Mann-Whitney; parametric assumptions
- Confidence intervals vs. p-values — explain to a PM who wants "just tell me if it worked"
- Bayesian vs. frequentist experimentation (Thompson sampling, etc.)
- Simpson's paradox — they love this for marketplace data
- Handling skewed distributions (revenue, GMV) — log transforms, trimming
 
---
 
### 3. SQL
Expect a live or take-home problem. Common patterns:
- Window functions: `ROW_NUMBER`, `LAG/LEAD`, running totals
- Funnel analysis (multi-step CTEs)
- Cohort retention queries
- Finding anomalies / outliers in time-series data
- Self-joins for session/event data
 
**Sample question:** *"Given a table of buyer events (buyer_id, event_type, timestamp), write a query to find buyers who viewed an item but did not purchase within 24 hours."*
 
---
 
### 4. Python / ML (lighter for analytics manager, but relevant)
- Pandas for data manipulation
- Statsmodels / scipy for hypothesis testing
- When they say "AI-enabled analytics" and "LLMs" in the JD — expect at least one question on how you'd use LLMs to automate insight generation or summarize experiment results. Have a concrete example or design ready.
- For shipping specifically: know basic time-series concepts (seasonality, trend decomposition) if asked about delivery time prediction.
 
---
 
### 5. Metrics & Measurement Design
At manager level they care as much about *how you define success* as the math.
 
- How do you pick the North Star metric for shipping?
- How do you balance buyer experience (speed, reliability) vs. seller economics (cost)?
- How do you detect metric degradation quickly — alerting, anomaly detection thresholds?
 
---
 
## Quick Interview Framework for Technical Q's
 
For any "how would you approach X" question, structure as:
1. **Clarify** — what's the business decision this informs?
2. **Define metrics** — what does success look like?
3. **Design** — methodology, data needed, caveats
4. **Communicate** — how do you present uncertainty to stakeholders?
 
---
 
Share the JD or tell me the domain and I'll sharpen this further — especially with domain-specific SQL problems and scenario questions.
 
**You:** this is a hirining manager screen round - don't think we will go into #3 & #4 (sql and python) in tbis.
lets prepare for the rest. experimentation and stats based questions., defining northstar etc.
 
**Claude:** Good call. HM screen for this level will be mostly:
- **Your judgment** on experimentation design
- **How you think** about metrics / measurement
- **Whether you can lead** a team that does rigorous analytics
 
Let me build focused prep across these three areas.
 
---
 
## 1. Experimentation — What the HM Will Probe
 
### The core question they're testing: *"Does this person know what can go wrong, and do they default to rigor?"*
 
**High-probability questions + how to answer:**
 
---
 
**"Walk me through how you'd design an experiment for [shipping feature]."**
 
Use this structure every time:
1. **What decision does this serve?** (Don't jump to randomization)
2. **Unit of randomization** — buyer, seller, item, or session? For a marketplace, this is the trap. Randomizing at buyer level when sellers see both variants = interference.
3. **Primary metric + guardrails** — one OEC, 2–3 guardrails (e.g. seller defect rate, support contacts)
4. **Power analysis** — effect size you care about, baseline variance, duration. Mention that GMV/revenue are high-variance and require longer runs or variance reduction.
5. **Risks** — novelty effect, cannibalization, seasonality (holiday shipping = don't launch experiments in Nov/Dec without holdout)
 
---
 
**"Your experiment shows p=0.06 with a positive trend. PM wants to ship. What do you do?"**
 
Don't say "extend the run" reflexively. Say:
- Check if you were underpowered at design — if so, this was predictable
- Look at the guardrail metrics — if they're clean, risk of shipping is lower
- Check for peeking / early stopping bias — was this read mid-run?
- Your recommendation: **don't ship based on a single underpowered test**. Propose a follow-up with pre-registered power and a fixed horizon. Offer a partial rollout with monitoring.
 
Key signal you want to send: *you protect the team from shipping false positives.*
 
---
 
**"How do you handle network effects / spillover in a two-sided marketplace?"**
 
eBay is two-sided — a seller sees both variant and control buyers. Standard A/B breaks.
 
Options to know:
- **Cluster randomization** — randomize at seller level, not buyer
- **Switchback / time-based** — alternate treatment periods (good for supply-constrained features)
- **Holdout markets** — geographic isolation
- Trade-off: all of these reduce statistical power, so you need larger samples or longer runs
 
---
 
**"How do you know when NOT to run an A/B test?"**
 
Good answer shows judgment:
- When the effect is so obvious it doesn't need a test (fixing a broken checkout)
- When you can't randomize cleanly (infrastructure changes)
- When the base rate is too low to ever reach power (rare events)
- When speed > precision — use observational methods + causal inference instead (DiD, synthetic control)
 
---
 
**"What's CUPED and when do you use it?"**
 
CUPED = Controlled-experiment Using Pre-Experiment Data. Use pre-experiment values of the metric as a covariate to reduce variance → same power with less data / shorter runtime.
 
When: when you have stable pre-experiment baselines (buyer purchase history, seller ship rate). Not useful when the metric has no pre-experiment analog.
 
---
 
## 2. Metrics & North Star
 
**"How would you define the North Star metric for Shipping?"**
 
This is a judgment question, not a math question. Your answer should show you think in terms of *what behavior we're trying to drive*, not just what's easy to measure.
 
A strong answer:
- Shipping's job is to make the transaction frictionless — for buyers (arrives on time, trackable, cheap) and sellers (easy to create label, low cost, no defects)
- Candidate North Star: **On-Time Delivery Rate** (buyer-facing, directly tied to trust and repeat purchase)
- Why not GMV? — lagging, confounded by many factors
- Why not shipping cost? — optimizing cost alone can hurt experience
- Guardrails: Seller defect rate, buyer contact rate for shipping issues, label creation completion rate
 
Then show you can decompose it: OTD = f(carrier SLA adherence, label creation time, pickup time, last-mile performance) — this is how you find where to intervene.
 
---
 
**"How do you handle metric conflicts — e.g., a feature improves buyer experience but hurts seller economics?"**
 
This is the senior-level test. They want to see you:
1. **Quantify both sides** — don't resolve it qualitatively
2. **Have a framework** — eBay's marketplace health depends on both sides; a metric that cannibalizes sellers is a long-run buyer problem
3. **Escalate with a recommendation**, not just "it depends"
 
Say: *"I'd model the LTV impact on both sides, stress-test whether the seller harm is temporary (adjustment) or structural, and bring a recommendation to leadership rather than letting the team get stuck."*
 
---
 
**"How do you prevent metric gaming?"**
 
- Measure outcomes, not outputs (NPS over # features shipped)
- Use counter-metrics / guardrails
- Make the metrics team-independent (you own the definition, product owns the execution)
- Audit for Goodhart's Law explicitly when a metric starts moving suspiciously fast
 
---
 
## 3. How to Frame Your Leadership Answers (Since It's an HM Screen)
 
Even on technical questions, they'll be evaluating *how you run a team that does this work*. Weave in:
 
- **"I set the bar for how we design experiments before we start — we pre-register the hypothesis, sample size, and decision rule."**
- **"I've pushed back on shipping features with weak evidence — that's part of the job."**
- **"I invest in tooling so my team doesn't redo power calculations from scratch every time."**
 
---
 
Want me to do a mock Q&A on any of these — ask the question like an interviewer, you answer, I critique?
 
**You:** what is OEC , what is guardrail metric. explain with example
 
**Claude:** ## OEC — Overall Evaluation Criterion
 
The **single metric** that decides whether the experiment succeeded or failed. You pick it *before* the experiment, and it's the one you're willing to move the product decision on.
 
**Why one?** Because if you have 10 primary metrics, you'll always find one that's positive and cherry-pick. Pre-committing forces honesty.
 
**For eBay Shipping example:**
> OEC = **On-Time Delivery Rate (OTD)**
 
You ship the feature if OTD improves significantly. That's it.
 
---
 
## Guardrail Metrics
 
Metrics you're **not trying to move, but must not break.** They protect against winning on the OEC by destroying something else.
 
Think of them as: *"Even if OTD goes up, we won't ship if any of these degrade."*
 
**For the same experiment:**
 
| Guardrail | Why it matters |
|---|---|
| Seller defect rate | A shipping change might improve buyer OTD but push cost/complexity to sellers, causing more defects |
| Buyer contact rate for shipping issues | If contacts go up, something's broken even if delivery was on time |
| Label creation completion rate | Did the feature make label creation harder for sellers? |
 
---
 
## Concrete Example
 
Say you're testing a **new carrier recommendation algorithm** — it suggests the cheapest carrier to sellers at checkout.
 
- **OEC:** On-Time Delivery Rate → you want this to go up (cheaper carrier should still be reliable)
- **Guardrail 1:** Seller label creation rate → if sellers are confused and abandoning, you're losing GMV
- **Guardrail 2:** Shipping cost per transaction → you want this flat or down, not up
- **Guardrail 3:** Buyer CSAT on shipping → don't degrade trust even if OTD is technically met
 
**Result scenarios:**
- OTD ↑, all guardrails clean → **Ship**
- OTD ↑, but seller label completion ↓ → **Don't ship** — you're winning on delivery but breaking the seller funnel
- OTD flat, guardrails clean → **No win, don't ship**
 
---
 
The key interview signal: knowing that guardrails are **non-negotiable kill switches**, not just things you "keep an eye on."
 
**You:** explain
 
**Claude:** ## Unit of Randomization — The Marketplace Trap
 
### What it means
 
The "unit" is **who/what you split into control vs. treatment.** The trap is picking a unit that seems natural but causes the two groups to **contaminate each other.**
 
---
 
### The Classic Mistake
 
Say you're testing a **new shipping label UI** for sellers.
 
You randomize at the **buyer level** — 50% of buyers see "fast shipping" badge, 50% don't.
 
Sounds fine. But here's what actually happens:
 
> Seller A lists an item. Buyer 1 (treatment) sees the badge and buys. Buyer 2 (control) looks at the **same listing** — but the listing itself was influenced by the fact that Seller A got more sales from treatment buyers and maybe repriced or restocked.
 
The control group is now **contaminated by treatment activity.** Your measured effect is wrong.
 
---
 
### The Two-Sided Marketplace Problem Specifically
 
eBay has buyers AND sellers interacting on the same listings. Any feature that touches **supply** (seller behavior, pricing, inventory) or **shared infrastructure** (search ranking, shipping rates) will cause spillover if you randomize on the demand side only.
 
**Example — testing a discounted shipping rate for sellers:**
 
| Randomization unit | Problem |
|---|---|
| Buyer | Seller sees mixed signals — some buyers got discount, some didn't. Seller behavior changes for all buyers. Contamination. |
| Session | Same buyer can be in control in the morning, treatment in the afternoon. They notice inconsistency. Carryover effect. |
| **Seller** ✓ | Treatment sellers get the discount for all their buyers. No cross-contamination. Clean comparison. |
 
---
 
### What You Say in the Interview
 
*"For any feature that touches seller behavior, pricing, or inventory — I'd randomize at the seller level, not buyer. The risk with buyer-level randomization in a two-sided marketplace is interference: a seller adjusts their behavior based on the mix of buyers they're seeing, and that bleeds into the control group. You end up measuring noise."*
 
Then show you know the trade-off:
 
> **Seller-level randomization = less statistical power.** You have ~10M buyers but far fewer sellers. Smaller N means wider confidence intervals, longer experiment duration. That's the cost of doing it right.
 
---
 
### The Spectrum of Solutions
 
| Situation | Right unit |
|---|---|
| Buyer-facing UI, no seller interaction | Buyer |
| Seller tool / seller economics | Seller |
| Search ranking (affects both sides) | Geographic cluster or switchback |
| Pricing / promotions platform-wide | Market-level holdout |
 
The interviewer wants to see that you **ask this question first**, before thinking about sample size or metrics. Getting the unit wrong makes everything else meaningless.
 
**You:** what is switchback?
what is market level holdout?
i do get geo level cluster
 
**Claude:** ## Switchback Tests
 
### The idea
Instead of splitting *who* gets treatment, you split *time.* You alternate the feature on and off in fixed time windows and compare periods.
 
```
Hour 1: Treatment (feature ON)
Hour 2: Control (feature OFF)
Hour 3: Treatment
Hour 4: Control
...
```
 
Everyone experiences both — but at different times.
 
---
 
### When to use it
When you **can't split users cleanly** because they all share the same system.
 
Classic eBay shipping example: **testing a new carrier routing algorithm.**
 
The algorithm decides which carrier to assign for *all* shipments — you can't give half the sellers "algorithm A" and half "algorithm B" simultaneously because they're competing for the same carrier capacity. Giving treatment sellers access to cheaper carrier slots affects what's left for control sellers. The supply is shared.
 
Switchback solves this — run algorithm A for 2 hours, algorithm B for 2 hours, repeat.
 
---
 
### The catch
**Carryover effects.** What happened in hour 1 bleeds into hour 2 — a shipment created in the treatment window is still in-flight during the control window. You need a **washout period** between switches (a gap where you collect no data) to let the system settle.
 
Also: you need enough switches to get statistical power. Too few switches = too few "observations."
 
---
 
## Market-Level Holdout
 
### The idea
Pick **entire geographic markets** (cities, states, countries) and assign them wholesale to treatment or control. No user-level split at all.
 
```
Treatment markets: Mumbai, Bengaluru, Hyderabad
Control markets:   Delhi, Pune, Chennai
```
 
---
 
### When to use it
When the feature is so **platform-wide** that any user-level or seller-level split will contaminate.
 
Example: **eBay changes its base shipping rate structure** — a blanket discount on all labels.
 
- You can't give some sellers the discount and not others — they talk to each other, they'll notice, and search ranking effects will spill across
- You can't do switchback — the rate change needs time to affect behavior (sellers reprice, relist, change volume), so short windows won't capture the real effect
- Solution: roll it out in select markets, keep others as holdout, measure GMV / OTD / seller activity difference between market groups
 
---
 
### The catch
**Markets aren't identical.** Mumbai and Delhi have different buyer demographics, seller density, seasonal patterns. You need to:
- Match markets carefully before assignment (on pre-experiment baselines)
- Use **Difference-in-Differences (DiD)** to control for the fact that markets were already trending differently
 
This is also why it's expensive — you're sacrificing entire markets from the feature, which has real revenue cost.
 
---
 
## How These Three Relate
 
| Method | You split... | Use when... | Main risk |
|---|---|---|---|
| Geo cluster | Geography | Search/ranking, network effects, regional features | Markets aren't comparable |
| Switchback | Time windows | Shared supply/infrastructure, can't split users | Carryover between periods |
| Market holdout | Entire markets | Platform-wide pricing/policy changes | Small N of markets, high cost |
 
---
 
The interviewer signal from knowing all three: *"This person understands that the unit of randomization isn't always a person — sometimes it's a place or a time window, and they know why."*
 
**You:** explain these two in detail
 
* Power analysis — effect size you care about, baseline variance, duration. Mention that GMV/revenue are high-variance and require longer runs or variance reduction.
* Risks — novelty effect, cannibalization, seasonality (holiday shipping = don't launch experiments in Nov/Dec without holdout
 
**Claude:** ## Power Analysis
 
### What it is
Before you run an experiment, you calculate: **"How long do I need to run this, and how many users do I need, to reliably detect the effect I care about?"**
 
Running without this is the #1 mistake junior teams make — they run for 2 weeks, see nothing, and conclude the feature doesn't work. Maybe it doesn't. Or maybe they were never going to detect it with that sample size.
 
---
 
### The 4 inputs
 
**1. Effect size — "What lift do I actually care about?"**
 
Not "what would be nice to see" — what's the **minimum business-meaningful improvement.**
 
> Example: Shipping OTD is at 85%. Would a move to 85.1% matter? Probably not operationally. Would 87% matter? Yes — that's a measurable trust improvement.
 
So you set MDE (Minimum Detectable Effect) = 2 percentage points. Anything smaller than that, you don't care about detecting.
 
Key interview point: **MDE is a business decision, not a statistics decision.** You set it by asking "what improvement would actually change our roadmap priority?" — not by asking what's statistically convenient.
 
---
 
**2. Baseline variance — "How noisy is my metric?"**
 
High variance = you need more data to see the signal through the noise.
 
This is where **GMV and revenue are brutal.**
 
> A seller's weekly GMV might swing from ₹5,000 to ₹50,000 based on what they listed, whether a listing went viral, the day of week, etc. That variance is enormous. A 2% treatment effect is completely buried in that noise.
 
Compare to a binary metric like *"did the buyer complete the shipping flow? yes/no"* — much lower variance, much easier to detect effects on.
 
So for GMV-based experiments you either:
- Need **far more users / longer runtime** to average out the noise
- Or use **variance reduction techniques** (CUPED — use the seller's pre-experiment GMV as a covariate to explain away baseline noise)
 
---
 
**3. Significance level (α) and Power (1-β)**
 
Two thresholds you set upfront:
 
| Parameter | What it controls | Typical value |
|---|---|---|
| α (significance) | False positive rate — how often you ship something that doesn't work | 0.05 |
| Power (1-β) | True positive rate — how often you detect something that does work | 0.80 |
 
In plain English:
- α = 0.05 means you're okay being wrong 1 in 20 times when you say "this works"
- Power = 0.80 means if the effect is real, you'll detect it 80% of the time
 
For high-stakes shipping changes (carrier switches, cost changes), you'd tighten both — α=0.01, power=0.90. You want fewer false positives when the cost of being wrong is high.
 
---
 
**4. Duration — "How long do I run?"**
 
Sample size from the formula above ÷ daily traffic = days needed.
 
But duration has **its own constraints** beyond sample size:
 
- **Minimum 1–2 full weeks** regardless of sample size — you need to capture weekday vs. weekend behavior (shipping patterns differ hugely)
- **Cap at ~4 weeks** — beyond that, the world changes (competitor actions, seasonality) and your control group is no longer a valid counterfactual
- For seller-level randomization, you need **more weeks** because you have fewer units
 
---
 
### The formula (you don't need to derive it, just know the intuition)
 
```
Sample size ∝ (variance) / (effect size)²
```
 
This means:
- **Double the effect size you care about** → you need 4x fewer users ✓
- **Double the variance of your metric** → you need 2x more users ✗
 
This is why high-variance metrics (GMV) are so expensive to run experiments on. And why smart teams invest in variance reduction upfront.
 
---
 
## Risks: Novelty, Cannibalization, Seasonality
 
---
 
### Novelty Effect
 
**What it is:** Users behave differently just because something is *new* — not because it's actually better.
 
> You launch a new shipping tracker UI. Engagement spikes — buyers are clicking on it, checking status more. Looks like a big win. 3 weeks later, engagement drops back to baseline. The "lift" was curiosity, not genuine value.
 
**Why it's dangerous:** If you read the experiment in week 1, you'll ship something that doesn't actually improve steady-state behavior. Your metrics will look great and then regress after launch.
 
**How to handle it:**
- Run long enough that the novelty wears off — usually **2–3 weeks minimum** for UX changes
- Look at the **trend within the experiment** — is the treatment effect stable or decaying over time? Decaying = novelty
- For features with high novelty risk, use a **pre-registered fixed horizon** (don't peek at results early)
 
**Interview signal:** *"For any new UI or workflow change, I explicitly check whether the treatment effect is stable across the experiment window. A decaying effect is a red flag I won't ignore."*
 
---
 
### Cannibalization
 
**What it is:** Your treatment wins by **stealing from elsewhere in your own system**, not by creating new value.
 
> You test a "Guaranteed 2-day delivery" badge on certain listings. Treatment listings see a conversion lift. Looks great. But buyers who would have bought a different listing on eBay are now buying these specific listings instead. Total eBay GMV is flat or down. You cannibalized your own platform.
 
This is extremely common in marketplace experiments because users have a fixed budget/intent — you're often just reshuffling demand, not growing it.
 
**How to detect it:**
- Always measure at the **platform level**, not just the feature level. If you're running a seller-level experiment, check whether control sellers' metrics degraded (they lost buyers to treatment sellers)
- Use a **holdout group** — a set of users completely outside the experiment — and compare total platform metrics against them
 
**Why it matters for shipping specifically:** A shipping cost reduction might drive more purchases on eBay but cannibalize from higher-margin categories. Or faster shipping options might cannibalize standard shipping GMV without growing total.
 
**Interview signal:** *"I always ask — is this net new value or are we moving demand around? I check platform-level metrics, not just in-experiment metrics."*
 
---
 
### Seasonality
 
**What it is:** External time-based patterns that **corrupt your control vs. treatment comparison** if you're not careful.
 
The eBay shipping version is acute — shipping behavior is **massively seasonal:**
 
- **Nov–Dec (holiday):** Volume spikes 3–5x, carrier capacity tightens, OTD degrades industry-wide, buyer tolerance changes
- **Post-holiday (Jan):** Returns spike, reshaping shipping patterns
- **Sale events (eBay's own promotions):** Spike in certain seller categories
 
**Why it breaks experiments:**
 
If you launch a treatment on Nov 15 and the control period was Oct 15, you're not comparing apples to apples — you're comparing pre-holiday to peak-holiday. Any difference you see is seasonality, not your feature.
 
Even within a single experiment, if treatment ramps up over 2 weeks straddling a sale event, treatment users experience the sale differently than control.
 
**How to handle it:**
- **Never launch new experiments during peak seasons** — results are uninterpretable
- If you must measure something during peak, use a **pre-registered holdout** that ran continuously before, during, and after the peak
- Use **year-over-year comparisons** as a sanity check — did the control group behave consistently with the same period last year?
- For annual patterns, **DiD (difference-in-differences)** with historical data as the counterfactual
 
**Interview signal:** *"At eBay, shipping experiments during November would be on hold by default. The carrier network behavior alone makes OTD uninterpretable as an experiment metric during peak."*
 
---
 
## How These Three Connect in One Answer
 
If an interviewer asks *"What risks do you watch for in your experiments?"* — tie them together:
 
> "Three things I always check. First, novelty — I look at whether the treatment effect is stable or decaying within the window, because a decaying curve tells me users are just reacting to change, not genuinely benefiting. Second, cannibalization — I measure platform-level impact alongside feature-level impact, because in a marketplace you can win locally and lose globally. Third, seasonality — I maintain a shipping experiment calendar and treat November-December as a blackout period by default. All three can give you a false positive that you ship and later regret."
 
That answer at manager level will land very well.
 
**You:** got to know that the team i am interviewing for is pricing/promotions. works on seller take rate, elasticity modeling, rate card changes.
help me with cases related to problem statements for this team -
 
**Claude:** Great context. This changes the prep significantly — pricing and promotions analytics is much more **causal inference + elasticity heavy** than pure experimentation. Let me build the key problem statements you'll likely face.
 
---
 
## The Domain in Plain Terms
 
**Seller take rate** = the fee eBay charges sellers (% of GMV). eBay's core revenue lever.
 
**Rate card** = the fee structure — category-specific rates, volume tiers, promotional discounts.
 
**Elasticity** = if eBay raises/lowers fees, how does seller behavior change? Do they list more, list less, move to a competitor?
 
The team's job: **optimize fee structures to maximize platform GMV and revenue without killing seller supply.**
 
This is a classic two-sided marketplace pricing problem.
 
---
 
## Case 1: "How would you measure the impact of a take rate change?"
 
This is the #1 question for this team. The trap: **you cannot A/B test a price change easily.**
 
Why? Sellers talk to each other. If seller A is paying 8% and seller B is paying 10% for the same category, seller B finds out and churns. Price discrimination at seller level is operationally and legally messy.
 
**So how do you measure it?**
 
**Option 1: Geographic holdout (market-level)**
- Roll out the new rate card in select markets (e.g., 3 cities or countries)
- Keep other comparable markets at old rates
- Measure using **DiD** — compare treatment vs. control markets before and after the change
- Control for market-level trends using pre-period baseline
 
**Option 2: Category-level rollout**
- Change rates in select categories (e.g., Electronics) while keeping others flat
- Categories are more separable than geographies — less spillover
- Use other categories as synthetic control
 
**Option 3: Time-based (pre/post with synthetic control)**
- If you have to change rates globally, construct a **synthetic control** from historical patterns
- "What would GMV have been without the change?" — built from weighted combination of pre-period trends
 
**What you say:**
> *"A/B at seller level is off the table for price changes — the interference and fairness risks are too high. My default would be a category or geo rollout with DiD. The key is ensuring pre-period parallel trends hold between treatment and control before I trust the estimate."*
 
---
 
## Case 2: "How do you model seller fee elasticity?"
 
**What they're asking:** If we change take rate by 1%, how much does seller GMV / listing volume / seller count change?
 
**The core challenge:** Endogeneity. eBay doesn't change rates randomly — it changes them in response to competitive pressure, seller churn signals, category performance. So naive regression of "GMV vs. fee rate" is confounded.
 
**The right approach:**
 
**Step 1: Define what you're measuring elasticity of**
- Listing volume elasticity (do sellers list less if fees go up?)
- GMV elasticity (do sellers sell less, or just list less?)
- Seller retention elasticity (do sellers churn?)
- These can diverge — a seller might stay but downgrade listing quality
 
**Step 2: Use quasi-experimental variation**
- Historical rate card changes are your natural experiments
- Find instances where eBay changed rates in one category but not another → use as instrument
- Or use **regression discontinuity** if rate changes happened at a threshold (e.g., sellers above $X GMV/month got a new rate)
 
**Step 3: Segment the elasticity**
- Elasticity is not uniform. Small/casual sellers are more elastic (they'll leave). Power sellers with established buyer bases are inelastic (they're stuck on eBay).
- Model elasticity by seller segment — this is what makes the rate card optimization non-trivial
 
**What you say:**
> *"I'd start by segmenting sellers — casual, growing, and power sellers will have very different elasticities. For estimation, I'd look for natural experiments in historical rate changes and use DiD or RD design rather than naive regression, because eBay's rate decisions are endogenous to platform conditions."*
 
---
 
## Case 3: "A rate card change went live. How do you evaluate whether it worked?"
 
**The "worked" question is a trap** — worked by what definition?
 
Push back and clarify:
1. Revenue up? (eBay take)
2. Seller GMV up? (platform health)
3. Seller count stable? (supply health)
4. Net revenue = take rate × GMV — these can move in opposite directions
 
**Framework to evaluate:**
 
```
Short term (0-4 weeks):   Listing volume, seller activity rate
Medium term (1-3 months): GMV per seller, take rate revenue
Long term (3-12 months):  Seller retention, new seller acquisition, competitive positioning
```
 
**Red flags to watch:**
- GMV goes up but seller count drops → you're extracting from remaining sellers, not growing
- Revenue goes up but listing quality drops → sellers are gaming (listing at higher prices to offset fees)
- Competitor listing volume spikes → sellers are migrating supply
 
**What you say:**
> *"I'd resist a single 'success' metric here. A rate change that boosts short-term revenue but accelerates seller churn is a bad decision that looks good for one quarter. I'd want a dashboard that shows revenue, GMV, seller health, and competitive signals simultaneously — with pre-agreed thresholds for what triggers a rollback."*
 
---
 
## Case 4: "How would you design a promotional discount for sellers?"
 
e.g., "Sellers who list 50+ items this month get 2% fee reduction."
 
**The measurement problem:** Sellers who hit the threshold are systematically different from those who don't. You can't just compare them.
 
**The right design:**
 
**Before launch — use RD (Regression Discontinuity):**
- If the threshold is 50 listings, sellers just above and just below 50 are similar in all ways except treatment
- Compare sellers at 48–50 listings (control) vs. 50–52 listings (treatment)
- The discontinuity in outcomes at the threshold = causal effect of the promotion
 
**During design — watch for threshold gaming:**
- Sellers will bunch just above 50 to get the discount
- This is both a measurement problem (the RD assumption breaks) and a business problem (you're rewarding artificial listing inflation)
- Solution: use a range-based promotion instead of a hard threshold, or audit listing quality in the treatment group
 
**ROI framework:**
```
Promo ROI = (Incremental GMV × baseline take rate) - Cost of discount
```
- "Incremental" is the hard part — you need the counterfactual (what would seller have done without promo?)
- Additionality rate: what % of treatment sellers were going to hit 50 listings anyway? Those are wasted discount dollars.
 
**What you say:**
> *"The biggest risk in promo design is paying for behavior that would have happened anyway. I'd want to estimate additionality — the share of sellers who genuinely changed behavior because of the promo — using RD or a holdout group. Without that, your ROI calculation is inflated."*
 
---
 
## Case 5: "Seller GMV dropped 8% after a rate card change. What do you do?"
 
This is a **root cause analysis** case dressed as a pricing question.
 
**Step 1: Is this real or measurement artifact?**
- Did the rate card change affect how GMV is reported? (definitional change)
- Is this seasonally adjusted? (8% drop in January post-holiday is normal)
- Is it category-specific or platform-wide?
 
**Step 2: Decompose the drop**
```
GMV = Active sellers × Listings per seller × Conversion rate × ASP
```
Which of these moved?
- Active sellers ↓ → churn problem, rate was too high
- Listings per seller ↓ → sellers are reducing supply but staying
- Conversion ↓ → sellers raised prices to offset fees, buyers aren't converting
- ASP ↓ → sellers are discounting to move volume despite higher fees
 
Each diagnosis leads to a different intervention.
 
**Step 3: Check competitive signal**
- Did competitor platforms see a spike in new seller registrations in the same period?
- This is the smoking gun for rate-driven migration
 
**What you say:**
> *"My first move is decomposition — I want to know whether we lost sellers or whether existing sellers changed behavior. Those are very different problems. Losing sellers means the rate change crossed an elasticity threshold. Sellers staying but listing less means they're hedging. I'd pull the competitor signal in parallel as an external validity check."*
 
---
 
## The Meta-Skill They're Testing
 
Across all these cases, the HM is checking one thing:
 
> **"Does this person think about second-order effects, or do they optimize the obvious metric?"**
 
Always show:
- Short-term vs. long-term tension (revenue vs. seller health)
- Supply-side effects of demand-side decisions
- You won't declare success without a valid counterfactual
 
Want me to do a mock run on any of these — I play HM, you answer?
 
**You:** in case 2 - how do we measure elasticity? say listing vol elasticity or gmv elasticity
 
**Claude:** ## Measuring Elasticity — Concretely
 
### The Definition First
 
**Listing volume elasticity of fee rate =**
```
% change in listing volume / % change in take rate
```
 
e.g., elasticity = -0.6 means a 10% increase in fees → 6% drop in listings.
 
Negative is expected. The question is **how negative**, and **for which sellers.**
 
---
 
## The Core Problem: You Can't Just Run a Regression
 
The naive approach:
 
```python
listing_volume ~ take_rate + controls
```
 
**Why this is wrong:** eBay doesn't change rates randomly. It cuts rates when sellers are churning, raises them when a category is hot. So take_rate and listing_volume are **simultaneously determined** — the fee is reacting to the same forces that drive listings. Your regression coefficient is garbage.
 
This is **endogeneity.** You need a source of fee variation that is **external to seller behavior.**
 
---
 
## Method 1: Use Historical Rate Card Changes as Natural Experiments
 
Every time eBay changed rates in a specific category, that's a quasi-experiment.
 
**Setup:**
- Find a historical moment: "eBay raised Electronics take rate from 8% → 10% in March 2023"
- Find a comparable category that didn't change: "Collectibles stayed at 8%"
- Run DiD:
 
```
Elasticity estimate =
  (ΔListing volume in Electronics) - (ΔListing volume in Collectibles)
  ÷ % change in Electronics take rate
```
 
The Collectibles trend is your counterfactual — it controls for anything else that happened in March 2023 (macro, seasonality, platform changes).
 
**What you need for this to be valid:**
- **Parallel trends pre-change** — Electronics and Collectibles were trending similarly before March. If they weren't, the counterfactual is wrong.
- **No spillover** — Electronics sellers aren't also Collectibles sellers (check this — cross-category sellers are a real issue on eBay)
- **Multiple events** — one rate change gives you one data point. You want 5–10 historical changes across categories to get a stable elasticity estimate.
 
---
 
## Method 2: Regression Discontinuity on Volume Tiers
 
eBay's rate cards often have **volume-based tiers** — sellers above a GMV threshold get a lower rate.
 
e.g.:
```
< $1,000 GMV/month  → 10% take rate
≥ $1,000 GMV/month  → 8% take rate
```
 
Sellers just below $1,000 and just above $1,000 are nearly identical in every way — **except their fee rate.**
 
**RD setup:**
- Running variable: seller GMV last month
- Cutoff: $1,000
- Treatment: 2% lower rate for sellers just above
- Outcome: listing volume this month
 
The jump in listing volume at the $1,000 threshold = **causal effect of the 2% rate reduction.**
 
Convert to elasticity:
```
Elasticity = (% jump in listings at threshold) / (% change in fee rate at threshold)
           = (jump in listings / avg listings) / (2% / 10%)
```
 
**Validity check:** Plot seller density around $1,000. If there's a suspicious spike just above $1,000, sellers are gaming the threshold — the RD assumption breaks because assignment is no longer as-good-as-random near the cutoff.
 
---
 
## Method 3: Instrumental Variables (IV)
 
If you don't have clean natural experiments, find an **instrument** — something that:
1. Affects take rate (relevance)
2. Has no direct effect on listing volume except through take rate (exclusion restriction)
 
**Candidate instruments for eBay:**
- **Competitor fee changes** — if Amazon or Etsy raised fees in a category, eBay may have responded. Amazon's fee change is exogenous to eBay seller behavior.
- **Regulatory changes** — VAT/tax rule changes in certain markets forced rate card adjustments
- **Cost shocks** — payment processing cost increases that eBay passed through
 
**How it works:**
```
Stage 1: take_rate ~ instrument + controls  (predict fee from instrument)
Stage 2: listing_volume ~ predicted_take_rate + controls  (use only the exogenous variation)
```
 
The elasticity comes from stage 2. You've isolated only the fee variation that was driven by an external shock — not by eBay's endogenous pricing decisions.
 
**This is the most rigorous method but hardest to defend** — the exclusion restriction (instrument affects listings ONLY through fees) is always an assumption you have to argue for, not prove.
 
---
 
## Putting It Together — What You'd Actually Do
 
In practice you'd do all three and triangulate:
 
| Method | What it gives you | Limitation |
|---|---|---|
| DiD on historical changes | Category-level elasticity over time | Need parallel trends, limited events |
| RD on tier thresholds | Clean local estimate near threshold | Only valid for sellers near the cutoff — may not generalize |
| IV | Addresses endogeneity most rigorously | Instrument validity is always debatable |
 
If DiD gives you -0.5, RD gives you -0.6, IV gives you -0.55 — you're confident the true elasticity is in that range. If they diverge wildly, you dig into why.
 
---
 
## Segmenting the Elasticity (This Is the Insight That Matters)
 
A single platform-wide elasticity number is almost useless for rate card design. You need it **by seller segment:**
 
```
Casual sellers (< $500 GMV/month):   elasticity = -1.2  (very sensitive, will leave)
Growing sellers ($500–$5K/month):    elasticity = -0.7  (moderately sensitive)
Power sellers (> $5K/month):         elasticity = -0.2  (sticky, captive audience)
```
 
This tells you: **you can raise rates on power sellers with minimal volume loss. Raising rates on casual sellers risks collapsing the long tail of supply.**
 
The rate card optimization is then:
> Maximize (take rate × GMV) subject to seller retention constraints — solved separately for each segment using their elasticity curves.
 
---
 
## What to Say in the Interview
 
> *"I'd triangulate across three methods — DiD using historical category-level rate changes, RD at volume tier thresholds, and IV if I can find a clean instrument like a competitor fee shock. Each has limitations so I wouldn't rely on any one alone. More importantly, I'd run this by seller segment — a single elasticity number hides the fact that casual sellers are far more price-sensitive than power sellers, and that segmentation is what actually drives rate card design decisions."*
 
That answer shows technical depth + business judgment. The segmentation point at the end is what separates a manager-level answer from an analyst-level one.
 
