# Business Idea Evaluation Rubric

## Scoring Categories (1–5 scale)

For each category, provide:
- **Score** (1–5): 1 = fatal flaw, 2 = serious concern, 3 = acceptable with evidence, 4 = strong with evidence, 5 = exceptional (rare)
- **Confidence** (Low / Medium / High): based on how much evidence you actually have
- **Reasoning** (2–4 sentences): do not restate the user's pitch — add your own analysis
- **Assumptions & missing info** (bullet list)

**Scoring calibration — this matters:**
- **5 (exceptional):** Almost never given. Requires concrete, verified evidence that this dimension is a clear competitive advantage. Maybe 0-1 scores of 5 per evaluation.
- **4 (strong):** Requires specific evidence — named competitors that are weaker, verified market data, demonstrated buyer behavior. "The PRD says so" is not evidence.
- **3 (acceptable):** The idea is okay on this dimension, but "okay" means you have a reason to believe it works, not just an absence of red flags. If you're unsure, that's a 2.
- **2 (serious concern):** Something is materially wrong or unproven. This is your default score when the founder hasn't addressed the dimension or their answer is hand-wavy.
- **1 (fatal flaw):** This dimension alone could kill the business. Use it when warranted — it's not reserved for extreme cases only.

**Confidence cap rule:** If confidence is "Low", the effective score is capped at 2 (not 3). Unverified optimism gets penalized, not rewarded. If confidence is "Medium", the effective score is capped at 4.

### Categories and Weights

| # | Category | Weight | What to evaluate |
|---|----------|--------|------------------|
| 1 | Pain Severity | 15 | Is this a burning problem or a mild annoyance? Would the buyer independently describe this pain without prompting? Is there urgency — do they need this fixed now, or is it a "someday" problem? |
| 2 | Budget / Willingness to Pay | 10 | Does this buyer segment actually have budget for software? Have they paid for similar tools before? Is the proposed price point realistic given what this audience typically spends? |
| 3 | Behavior Change / Adoption Friction | 12 | How much does the buyer need to change their current workflow? What habits must break? How many people in the org need to adopt simultaneously? Is there a champion or does it need org-wide buy-in? |
| 4 | Workflow Fit / Product Simplicity | 10 | Can this integrate into existing tools and routines, or does it require a parallel workflow? Is the UX simple enough for a non-technical SMB owner? How many setup steps before first value? |
| 5 | Competitive Pressure / Substitutes | 10 | What do people use today — including spreadsheets, manual processes, interns, or "my nephew"? How deeply entrenched is the current solution? What would make someone switch? |
| 6 | Distribution / CAC Reality | 12 | How do you actually reach these buyers at scale? What's the realistic CAC (not the optimistic one)? Are there natural aggregation points (associations, marketplaces, channel partners) or is this cold outbound to a fragmented market? |
| 7 | Regulatory / Compliance Burden | 8 | Does this idea sit in regulated territory (HIPAA, FDCPA, PCI, SOC2, etc.)? Is compliance a one-time cost or an ongoing operational tax? Does it create existential tail risk (lawsuits, fines) if something goes wrong? |
| 8 | Implementation / Operational Complexity | 8 | How hard is it to build, maintain, and support the MVP? What's the integration burden? Are there data quality or cold-start dependencies? What does support look like at 100 customers? |
| 9 | Unit Economics | 10 | LTV:CAC ratio, gross margins, payback period. Are the revenue assumptions realistic at the proposed price point and churn rate? What does break-even look like in terms of customer count and timeline? |
| 10 | Trust Gap / Sales Proof Burden | 6 | How much proof does this buyer need before handing over their data, money, or workflow? How long is the trust-building sales cycle? Does the product touch sensitive data (financial, medical, legal) that raises the bar? |
| 11 | Retention / Stickiness | 10 | What's the expected monthly churn? Does usage deepen over time or plateau? Is there natural lock-in (data gravity, integrations, learned workflows), or can they leave easily? |
| 12 | Expansion / Strategic Ceiling | 4 | Can this grow beyond the initial niche? Is there a land-and-expand motion (upsell, cross-sell, adjacent segments)? Or is this a small market with a hard cap? |
| 13 | Defensibility | 5 | What prevents a well-funded competitor or an incumbent from replicating this in 6 months? Is there a data moat, network effect, or meaningful switching cost? Or is the only barrier "we got there first"? |
| 14 | Founder-Market Fit | 5 | Does this idea require deep domain expertise to execute? Does the founder (or team) have that expertise, or is it accessible? Score as 3 (neutral) if unknown. |

**Total weight: 125**

## Verdict Thresholds

Calculate weighted average = sum(effective_score x weight) / sum(weights).

| Weighted Average | Verdict | Meaning |
|-----------------|---------|---------|
| >= 3.5 and no category below 2 | **Go** | Rare. Strong enough to invest real time and money. Expect to give this verdict to fewer than 1 in 5 ideas. |
| 2.8 – 3.49, AND no more than 2 categories at 1 | **Narrow and Test** | Something real is here, but critical questions remain. Validate before building anything. |
| 2.3 – 2.79 | **Pivot** | The core insight might have value but the current shape of the idea doesn't work. Don't build this — rethink fundamentally. |
| < 2.3, OR 3+ categories at 1 | **No-go** | Walk away. The idea has structural problems that can't be fixed by iteration. |

**Additional rules:**
- If Distribution / CAC Reality scores 1, the verdict cannot be higher than Pivot regardless of weighted average. You can't build a business you can't sell.
- If Unit Economics scores 1, the verdict cannot be higher than Pivot. Math that doesn't work doesn't get better with optimism.
- B2C consumer subscription ideas start with a -0.3 penalty to the weighted average. Consumer economics are structurally harder and most evaluators (and founders) underestimate this.

**Sanity check (apply after scoring all 14 categories):**
After completing all scores, count how many categories scored ≤2. If 5 or more categories scored ≤2, go back and re-examine any category you gave a 4 or 5. Ask: "Is this high score genuinely earning the idea points, or is it just a freebie because the category doesn't apply?" Categories like Regulatory/Compliance can score high simply because the idea doesn't touch regulated territory — that's not a strength, it's an absence of a weakness. In those cases, cap the score at 3. A "not applicable" dimension shouldn't rescue a bad idea.

The goal: an idea with serious problems across its core dimensions (pain, distribution, economics, defensibility) should not be pulled up into a higher verdict by peripheral categories scoring well. Only count 4s and 5s when they represent genuine competitive advantages, not just the absence of risk.

## Required Output Sections

### 1. Weighted Score Table
A table with all 14 categories showing: raw score, confidence, effective score (after confidence cap), weight, and weighted contribution (effective_score x weight).

Include the weighted average at the bottom.

### 2. Overall Verdict
One of: Go / Narrow and Test / Pivot / No-go. State the weighted average and explain the verdict in 2-3 sentences.

### 3. Top 5 Customer Objections (in first person)
Write these as things a real buyer would actually say. At least 2 must be non-price objections (trust, workflow disruption, "my nephew can do this," "I tried something like this before," etc.).

### 4. Top 5 Execution Risks
Ranked by severity. Include a likelihood estimate (likely / possible / unlikely) for each.

### 5. Unit Economics Pressure Test
Include:
- Realistic CAC estimate (challenge the founder's optimistic number)
- Expected monthly revenue per customer
- Gross margin estimate (accounting for API costs, infrastructure, support)
- LTV at three churn scenarios: 5%, 7%, 10% monthly
- LTV:CAC ratio at each churn rate
- Break-even customer count (to cover a solo founder's costs)
- Months to break-even at realistic acquisition pace (2-4 customers/month for a solo founder)

### 6. Red Flags
Label each as Mild / Serious / Critical. Explain why.

### 7. Top 3–5 Assumptions Needing Validation
For each, describe a concrete test that could be run in under 30 days with less than $500.

### 8. Who Loses If This Succeeds?
If the answer is "nobody, really" — flag this as a possible sign the idea is a feature, not a company. If someone specific loses (a receptionist, a collection agency, a bookkeeper's manual process), describe what this means for adoption — the loser may resist, the winner may not have budget authority, etc.

### 9. Concrete Recommendations (only for Narrow and Test or Go verdicts)
If the verdict is **Narrow and Test** or **Go**, provide specific, actionable changes to positioning, pricing, scope, go-to-market, or MVP definition that would improve the idea's chances.

If the verdict is **Pivot** or **No-go**, do NOT provide a detailed improvement roadmap. Instead, write 1-2 sentences max explaining what kernel of the idea (if any) might be worth preserving, and stop. The founder needs to hear "no" clearly, not "no, but here's how to make it work anyway."

### 10. What Would Have to Be True for This to Become a Great Business?
List 3–5 falsifiable statements. For each, describe how you'd test it in under 30 days with under $500.

For No-go verdicts, this section should make clear how unlikely these conditions are — the point is to show the founder why this path is unrealistic, not to give them a checklist to follow.
