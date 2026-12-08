<!--@slide Opening-->
# StockPilot – Intelligent Inventory Management

Don’t just track inventory. Predict it.

- **Student:** Brighton Onyango Ooko (`J2ADF0`)
- **Focus:** Helping store managers decide whether and how much to reorder before a product runs out

```mermaid
flowchart LR
    A[Monitor] --> B[Predict] --> C[Recommend] --> D[Act]
```

---

<!--@slide The Problem-->
# Stock numbers alone do not explain replenishment risk

Store managers need current stock, expected demand, safety stock, and supplier lead time evaluated together.

- **Target user:** Store manager responsible for stock checks and replenishment
- **Problem statement:** Assessing stock levels against demand and supplier lead time separately leads to late reorders, stockouts, or over-ordering
- **Key pain points:** Finding at-risk products, checking lead-time coverage, understanding recommendation reasons, and confirming purchase orders
- **Evidence:** [ADD INTERVIEW QUOTE OR OBSERVATION FROM HOMEWORK 2]

---

<!--@slide Research-->
# Research Plan and Participant Insights

- **Method:** [INTERVIEW / QUESTIONNAIRE / OBSERVATION]
- **Participants:** [NUMBER AND RELEVANT EXPERIENCE]

| Insight | Observation | Interpretation | Design Consequence |
|---|---|---|---|
| Stock visibility | [OBSERVATION] | [INTERPRETATION] | [CONSEQUENCE] |
| Replenishment decision | [OBSERVATION] | [INTERPRETATION] | [CONSEQUENCE] |

---

<!--@slide Persona and Journey-->
# Store Manager Persona and Single-Task Journey

**Persona:** Alex (Store Manager) — keeps products available using accurate stock, demand, and supplier lead-time data.

| Step | User Action | Evidence / Friction | Design Opportunity |
|---|---|---|---|
| 1. Find product | Searches or browses inventory | [ADD EVIDENCE] | Make product search and status clear |
| 2. Review stock | Checks quantity and status | [ADD EVIDENCE] | Show stock details together |
| 3. Understand risk | Weighs demand and lead time | [ADD EVIDENCE] | Explain why attention is needed |
| 4. Decide quantity | Reviews suggested order | [ADD EVIDENCE] | Show inputs and reasoning |
| 5. Prepare order | Reviews and creates PO | [ADD EVIDENCE] | Validate fields and confirm PO |

---

<!--@slide Solution Direction-->
# Explainable Replenishment Decision Flow

**How Might We:** Help a store manager understand whether a product will last until the next delivery and decide whether and how much to reorder?

```mermaid
flowchart LR
    A[Inventory / Search] --> B[Product Details] --> C[Reorder Recommendation] --> D[Purchase Order] --> E[Purchase Order Created]
```

- Combines stock coverage, reorder-point alerts, plain-language reasoning, and editable order quantities
- **Why this direction:** [CONNECT TO RESEARCH INSIGHTS, CONSTRAINTS, AND 2x2 PRIORITIZATION]

---

<!--@slide Design Decisions-->
# Main Design Decisions and Mini Design System

- **Show product context first:** Display name, SKU (`WH-204`), stock (`24 units`), and text status (`Critical`) together — [ADD REASON]
- **Explain the recommendation:** Pair suggested quantity (`60 units`) with demand (`38 units`), lead time (`5 days`), and safety stock (`20 units`) — [ADD REASON]
- **Make the next action clear:** Dedicated CTA (`Continue to Purchase Order`), itemized total (`€2,520`), and `PO #10484` confirmation — [ADD REASON]
- **Design system:** Role-based colour variables (`color/status/*`) with text labels, type scale (`24 / 16 / 14 px`), reusable button/input states, and `8 px` spacing tokens (`4 / 8 / 16 / 24 / 32 px`)

---

<!--@slide Feedback and Iteration-->
# Usability Testing and Design Iteration

- **Participants:** [NUMBER] ([RELEVANT EXPERIENCE])
- **Task:** Review inventory, understand risk, and create a purchase order
- **Success criterion:** [EXACT CRITERION]

| Evidence from Test (`P1`/`P2`/`P3`) | Interpretation | Change Made |
|---|---|---|
| [OBSERVATION / QUOTE] | [INTERPRETATION] | [UI CHANGE] |
| [OBSERVATION / QUOTE] | [INTERPRETATION] | [UI CHANGE] |
| [OBSERVATION / QUOTE] | [INTERPRETATION] | [UI CHANGE] |

- **Measured outcome:** Before: [BASELINE] · After: [RETEST RESULT] · Help: [RESULT] · Limits: [LIMITATION]

---

<!--@slide Prototype Demo-->
# Final Clickable Prototype Demo

**Target item:** Wireless Headphones (`WH-204`) — `24 units` (`Critical`), `38 units` demand / `5 days` lead time / `20 units` safety stock, suggested order `60 units` (`€42 × 60 = €2,520`), supplier `TechSupply Ltd.`, confirmation `PO #10484`.

1. Start at **Inventory / Product Search** and open **Wireless Headphones (`WH-204`)**
2. Review stock, location (`Warehouse A`), and supplier on **Product Details**
3. Inspect risk inputs and explanation on **Reorder Recommendation**
4. Review totals on **Purchase Order** and confirm **Purchase Order Created** (`PO #10484`)

- **Live prototype:** [Open StockPilot in Figma](https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1)
- **Demo backup:** Screen recording and screenshots of `Reorder Recommendation` (Desktop & Mobile) and `Purchase Order Created`

---

<!--@slide Scope and Next Steps-->
# Focused Scope and Next Validation Step

- **Current scope:** Single-product replenishment workflow with accessible status labels, keyboard focus, and explicit error recovery
- **Next step:** Run follow-up comprehension checks with additional store managers on the refined `Reorder Recommendation` screen
- **Primary question:** [QUESTION TO EXPLORE IN NEXT ITERATION]
- **Success measure:** Participants independently explain why attention is needed, what the suggested quantity means, and what happens next

---

<!--@slide Takeaway-->
# Takeaway and Self-Reflection

StockPilot turns raw stock counts into explainable, actionable replenishment decisions (`Monitor → Predict → Recommend → Act`).

- **Strongest evidence:** [STRONGEST OBSERVATION, QUOTE, OR TEST RESULT]
- **Examine further:** [SPECIFIC QUESTION ON RECOMMENDATION INPUTS OR FLOW]
- **Key learning:** [CONCRETE EXAMPLE OF HOW TESTING SHAPED THE DESIGN]
