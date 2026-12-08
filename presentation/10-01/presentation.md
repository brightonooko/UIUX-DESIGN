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
- **Evidence:** “I look at the shelf, then the back room. The number in the till helps, but I check it before I order.” (`P1`, `Note 1`) and “I need to know what is already on its way before I ask the buyer for more.” (`P3`, `Note 13`)

---

<!--@slide Research-->
# Research Findings from Three Retail Interviews

- **Method:** 3 semi-structured interviews (`12–15 min`): video (`14 Oct 2026`), in-person (`26 Oct 2026`), phone (`9 Nov 2026`)
- **Participants:** `P1` (small store manager, 8 yrs), `P2` (convenience-store assistant manager, 3 yrs), `P3` (multi-store stock coordinator across 4 stores, 6 yrs)

| Insight | Observation | Interpretation | Design Consequence |
|---|---|---|---|
| Stock visibility | POS/low-stock lists paired with physical checks (`Note 1`–`Note 3`, `Note 7`–`Note 9`) | Confidence depends on shelf, back-room, and system alignment | Show quantity, location, freshness, and text status clearly |
| Replenishment decision | Quantity weighs sales, lead time, pack size, inbound stock (`Note 4`–`Note 9`, `Note 13`–`Note 15`) | Reorder prompts alone cannot replace decision reasoning | Display inputs, explanation, and editable quantity together |
| Lead time & roles | Approval limits (`P1` owner, `P2` cap, `P3` buyer) and delays (`Note 4`–`Note 6`, `Note 14`–`Note 18`) | Orders pause at approvals or shift when deliveries slip | Provide itemized PO review, arrival date, and PO confirmation |

---

<!--@slide Persona and Journey-->
# Store Manager Persona and Single-Task Journey

**Persona:** Alex (Store Manager) — verifies low-stock cues, weighs demand/lead time/inbound stock, and manages approval limits.

| Step | User Action | Evidence / Friction | Design Opportunity |
|---|---|---|---|
| 1. Find product | Searches or browses inventory | POS/alerts only cue where to check (`Note 1`, `Note 7`) | Make product search and text status clear |
| 2. Review stock | Checks quantity and status | Must verify physical vs recorded stock & inbound (`Note 10`, `Note 13`) | Show stock, freshness, and supplier together |
| 3. Understand risk | Weighs demand and lead time | Needs to see if stock lasts until arrival (`Note 4`, `Note 16`) | Explain why attention is needed |
| 4. Decide quantity | Reviews suggested order | Adjusts for case pack, demand, and approval limits (`Note 5`, `Note 8`) | Show inputs and editable quantity |
| 5. Prepare order | Reviews and creates PO | Partial deliveries and delays create rework (`Note 10`, `Note 16`) | Validate fields and confirm PO |

---

<!--@slide Solution Direction-->
# Explainable Replenishment Decision Flow

**How Might We:** Help a store manager understand whether a product will last until the next delivery and decide whether and how much to reorder?

```mermaid
flowchart LR
    A[Inventory / Search] --> B[Product Details] --> C[Reorder Recommendation] --> D[Purchase Order] --> E[Purchase Order Created]
```

- Combines stock coverage, reorder-point alerts, plain-language reasoning, and editable order quantities
- **Why this direction:** Addresses Homework 2 Insights 1–3 (`P1`–`P3`) and High Impact / High Feasibility items from the 2×2 matrix

---

<!--@slide Design Decisions-->
# Main Design Decisions and Mini Design System

- **Show product context first:** Display name, SKU (`WH-204`), stock (`24 units`), and text status (`Critical`) together — supports physical/system verification (`Note 1`, `Note 7`)
- **Explain the recommendation:** Pair suggested quantity (`60 units`) with demand (`38 units`), lead time (`5 days`), and safety stock (`20 units`) — answers `Note 4`, `Note 8`, `Note 13`
- **Make the next action clear:** Dedicated CTA (`Continue to Purchase Order`), itemized total (`€2,520`), and `PO #10484` confirmation — supports delivery/approval tracking (`Note 5`, `Note 10`, `Note 16`)
- **Design system:** Role-based colour variables (`color/status/*`) with text labels, type scale (`24 / 16 / 14 px`), reusable button/input states, and `8 px` spacing tokens (`4 / 8 / 16 / 24 / 32 px`)

---

<!--@slide Feedback and Iteration-->
# Usability Testing and Design Iteration

- **Participants:** [3] ([RELEVANT EXPERIENCE])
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

- **Strongest evidence:** 3 retail interviews (`14 Oct – 9 Nov 2026`, `Note 1`–`Note 18`) showing managers verify system counts physically and need lead-time, inbound, and approval context before ordering
- **Examine further:** How `Reorder Recommendation` should display open orders in transit, case-pack constraints, and owner/buyer approval thresholds (`Note 5`, `Note 8`, `Note 13`, `Note 15`)
- **Key learning:** Because managers treat system counts only as cues (`Note 1`, `Note 4`, `Note 13`), `Reorder Recommendation` was redesigned to show `Current stock`, `Expected demand`, `Lead time`, and `Safety stock` with an editable quantity (`60 units`) instead of an unexplained number
