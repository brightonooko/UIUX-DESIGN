# StockPilot – Project Presentation (5–10 minutes)

**Student:** Brighton Onyango Ooko  
**Neptun ID:** J2ADF0  
**Project:** StockPilot – Intelligent Inventory Management  
**Tagline:** “Don’t just track inventory. Predict it.”  

**PWMD presentation:** [presentation.md](../../presentation/10-01/presentation.md)  
**Final clickable Figma prototype:** https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1

---

## Presentation story and timing

Suggested length: **7–8 minutes**, followed by questions if needed.

| Slide | Main message | Suggested time |
|---|---|---:|
| 1. The project | Why this problem matters | 30 sec |
| 2. The problem | The store manager’s replenishment decision | 50 sec |
| 3. Research | User research method and insights | 60 sec |
| 4. Persona and journey | Store manager persona and single-task flow | 50 sec |
| 5. Opportunity and solution | Chosen explainable replenishment flow | 50 sec |
| 6. Design decisions | Key UI decisions and Mini Design System | 60 sec |
| 7. Feedback and iteration | Usability testing and design changes | 80 sec |
| 8. Final prototype | Live demo of the five-screen task flow | 60 sec |
| 9. Scope and next steps | Focused scope and follow-up comprehension test | 50 sec |
| 10. Reflection | Key evidence and next investigation | 30 sec |

Keep each slide focused on one main claim. Use a screenshot, diagram, quote, or short metric rather than long paragraphs.

---

## Slide 1 – StockPilot: making replenishment decisions clearer

**Main claim:** StockPilot helps a store manager recognize stockout risk early and decide whether and how much to reorder.

**Show:**
- Project name and tagline.
- Visual flow: **Monitor → Predict → Recommend → Act**.
- Why the topic was chosen.

**Slide text:**

**StockPilot – Intelligent Inventory Management**

“Don’t just track inventory. Predict it.”

Inventory management requires more than tracking raw quantities: store managers must decide whether current stock will cover demand until the next supplier delivery and choose an accurate reorder quantity.

**Reason for choosing the topic:** [ADD CONTEXT FROM THE PROJECT BRIEF OR PERSONAL MOTIVATION.]

---

## Slide 2 – The problem: stock information does not automatically make the decision clear

**Main claim:** A store manager needs to evaluate current stock, expected demand, safety stock, and supplier lead time together.

**Show:**
- Problem diagram linking the four decision inputs (`Current stock`, `Expected demand`, `Safety stock`, `Supplier lead time`).
- Problem statement.
- Key observation from Homework 2.

**Problem statement:**

“The problem of the store manager is that they lack a clear way to assess whether a product’s current stock will last until the next supplier delivery, because of which they make late or unsuitable replenishment decisions and products run out or become over-ordered.”

**Target user:** Store manager responsible for checking product stock and deciding whether to replenish an item.

**Key pain points:**
- Finding products that need attention.
- Checking whether current stock will last through supplier lead time.
- Understanding why a reorder is recommended.
- Deciding an appropriate order quantity.
- Confirming that a purchase order was created successfully.

**Evidence:** “I look at the shelf, then the back room. The number in the till helps, but I check it before I order.” (`P1`, `Note 1`, 14 Oct 2026) and “I need to know what is already on its way before I ask the buyer for more.” (`P3`, `Note 13`, 9 Nov 2026).

---

## Slide 3 – Research: what I learned from participants

**Main claim:** Design decisions are grounded in how retail inventory managers check stock, judge replenishment timing, and coordinate deliveries.

**Show:**
- Three semi-structured interviews (`14 October – 9 November 2026`).
- Three core insights (`Observation → Interpretation → Design consequence`).
- Direct anonymized quotes (`Note 1`, `Note 4`, `Note 7`, `Note 10`, `Note 13`, `Note 16`).

**Research method:** Three 12–15 minute semi-structured interviews (13-min video on 14 October 2026; 12-min in-person on 26 October 2026; 15-min phone on 9 November 2026).

**Participants:** 3 retail inventory staff — `P1` (small home-goods store manager, 8 yrs retail / 5 yrs stock), `P2` (convenience-store assistant manager, 3 yrs retail inventory), `P3` (multi-store stock coordinator across 4 apparel stores, 6 yrs).

### Research insight 1 – Stock visibility

- **Observation:** Low-stock lists or POS figures are paired with physical verification (`Note 1`–`Note 3`, `Note 7`–`Note 9`).
- **Interpretation:** A system stock number is a useful starting signal, while confidence in the order depends on whether on-shelf, back-room, and system quantities agree.
- **Design consequence:** Show current stock quantity, location, last-updated timestamp, and explicit text status (`Healthy`, `Low`, `Critical`) prominently in `Inventory / Product Search` and `Product Details`.

### Research insight 2 – Replenishment decision

- **Observation:** Quantity choices account for sales or target level, supplier lead time, pack size, and incoming stock (`Note 4`–`Note 9`, `Note 13`–`Note 15`).
- **Interpretation:** A reorder prompt alone is not enough; managers need to judge whether stock will last until the next delivery and whether the suggested quantity fits demand and ordering constraints.
- **Design consequence:** Present `Current stock`, `Expected demand`, `Supplier lead time`, `Safety stock`, and open-order context together with a plain-language explanation and editable quantity on `Reorder Recommendation`.

### Research insight 3 – Supplier lead time and roles

- **Observation:** `P1` refers unusual purchases to an owner, `P2` works within a spending limit, and `P3` sends proposals to a buyer (`Note 4`–`Note 6`, `Note 14`–`Note 18`).
- **Interpretation:** A replenishment workflow can pause at an approval boundary, while a supplier delay or short shipment (`Note 10`) can alter the plan after an order is proposed.
- **Design consequence:** Provide itemized `Purchase Order` review (supplier, cost, total, expected delivery) and explicit `Purchase Order Created` confirmation (`PO #10484`).

---

## Slide 4 – Persona and journey: one user, one task

**Main claim:** The project focuses on the store manager’s single replenishment task from product lookup to purchase-order confirmation.

**Show:**
- Store Manager persona (`Alex`).
- Single-task journey map grounded in `P1`–`P3` evidence (`Note 1`–`Note 18`).

### Persona

**Name / label:** Alex (Store Manager)

- **Situation:** Reviews fast-moving and low-stock products across floor and back room using POS/low-stock lists as a starting cue (`Note 1`, `Note 7`).
- **Goal:** Keep products available until the next supplier delivery while avoiding unnecessary over-ordering (`Note 4`, `Note 13`).
- **Knowledge:** Experienced with daily shelf checks, supplier lead times, case/pack sizes, open orders, and approval limits (`Note 5`, `Note 8`, `Note 14`).
- **Constraint:** System counts can lag physical stock or partial deliveries; unusual orders need owner/buyer approval (`Note 4`, `Note 10`, `Note 15`).
- **Risk:** Ordering late during supplier lead time causes stockouts, while overlooking inbound orders causes overstock.

### Journey

| Step | User action | Difficulty / evidence | Opportunity |
|---|---|---|---|
| 1. Find product | Searches or browses `Inventory / Product Search` | POS counts and low-stock alerts only prompt where to look (`Note 1`, `Note 7`) | Make product name, SKU, and status easy to scan |
| 2. Review stock | Checks stock, location, and supplier on `Product Details` | Must verify physical vs recorded stock and open orders (`Note 10`, `Note 13`) | Show stock, location, timestamp, and supplier together |
| 3. Understand risk | Evaluates demand, safety stock, and lead time on `Reorder Recommendation` | Unexplained prompts fail when lead time or delays matter (`Note 4`, `Note 16`) | Explain why attention is needed in plain language |
| 4. Decide quantity | Reviews or adjusts the suggested order quantity | Adjusts manually for case pack, demand, and approval limits (`Note 5`, `Note 8`) | Show calculation inputs and editable quantity control |
| 5. Prepare order | Reviews and submits `Purchase Order`, verifies `Purchase Order Created` | Partial deliveries and delays create follow-up work (`Note 10`, `Note 16`) | Provide validation, itemized total, and PO reference |

---

## Slide 5 – Choosing the solution direction

**Main claim:** StockPilot prioritizes an explainable five-screen replenishment decision flow over broad inventory management features.

**Show:**
- How Might We question.
- Prioritized solution ideas from the 2×2 impact–feasibility matrix.
- The chosen five-screen flow.

**How Might We question:**

“How might we help a store manager understand whether a product will last until the next delivery and decide whether and how much to reorder?”

**Prioritized ideas (High Impact / High Feasibility):**
- Stock coverage indicator.
- Reorder-point alert (`Healthy`, `Low`, `Critical`).
- Suggested order quantity with editable control.
- Plain-language recommendation explanation.
- Structured purchase-order review and confirmation.

**Chosen flow:**

`Inventory / Product Search → Product Details → Reorder Recommendation → Purchase Order → Purchase Order Created`

**Why this direction:** Directly addresses Homework 2 Insights 1–3 (`P1`–`P3`): managers verify POS cues physically (`Note 1`, `Note 7`), weigh demand against lead time and inbound orders (`Note 4`, `Note 13`), and review/adjust quantities before owner or buyer sign-off (`Note 5`, `Note 15`). Selected via Homework 4's High Impact / High Feasibility quadrant while keeping unrelated analytics and accounting out of scope.

---

## Slide 6 – Main design decisions

**Main claim:** Every screen reveals the exact information needed for the next step of the replenishment decision.

**Show:** Key annotations from the five core screens and the Mini Design System (`03 - Mini Design System`).

### Decision 1 – Show product identity and stock status together

**Design decision:** Pair product name, SKU (`WH-204`), stock quantity (`24 units`), and text status (`Critical`) across `Inventory / Product Search` and `Product Details`.

**Reason:** `P1` and `P2` (`Note 1`, `Note 7`) use system counts and low-stock lists as starting cues, requiring clear status and location/freshness context before acting.

### Decision 2 – Explain the recommendation transparently

**Design decision:** Present `Current stock` (`24 units`), `Expected demand` (`38 units`), `Supplier lead time` (`5 days`), and `Safety stock` (`20 units`) alongside the editable suggested order quantity (`60 units`) on `Reorder Recommendation`.

**Reason:** `P1`–`P3` (`Note 4`, `Note 5`, `Note 8`, `Note 13`) evaluate supplier lead time, pack sizes, demand, and inbound stock together and do not trust unexplained numbers.

### Decision 3 – Make purchase-order review and confirmation unmistakable

**Design decision:** Display supplier (`TechSupply Ltd.`), quantity (`60 units`), unit cost (`€42`), total (`€2,520`), field-level validation, and `Purchase Order Created` confirmation (`PO #10484`).

**Reason:** `P1`–`P3` (`Note 5`, `Note 10`, `Note 16`, `Note 18`) handle partial deliveries, delivery slips, and owner/buyer approval steps that require clear totals and traceable order confirmation.

### Mini Design System highlights

- **Semantic color variables:** Role-based tokens (`color/text/primary`, `color/action/primary`, `color/status/success|warning|danger`) checked to WCAG AA contrast, never relying on colour alone.
- **Typography & spacing:** Consistent styles (`Type/Heading` 24 px Semibold, `Type/Body` 16 px Regular, `Type/Caption` 14 px) and `8 px` base spacing tokens (`4 / 8 / 16 / 24 / 32 px`).
- **Reusable components:** Auto Layout variants for `Button` (`Primary`, `Secondary`, `Disabled`), `Input` (`Default`, `Focus`, `Error`, `Disabled`), `Status` badges, `Card/Product`, `Card/Recommendation`, and `Input/Dropdown`, with `Reorder Recommendation - Desktop` annotated for developer handoff.

---

## Slide 7 – Feedback and iteration: what changed after testing?

**Main claim:** Usability feedback drives targeted improvements across status clarity, recommendation comprehension, and purchase-order feedback.

**Show:**
- Participant summary (`P1`, `P2`, `P3`).
- Evidence-to-change mapping.
- Measured result against the two-minute success criterion.

### Test summary

- **Participants:** [NUMBER OF PARTICIPANTS; HOMEWORK 8 USES P1, P2, P3.]
- **Relevant experience:** [SHORT ANONYMIZED DESCRIPTION.]
- **Task tested:** Find an at-risk product (`WH-204`), explain the recommendation, and create a purchase order.
- **Success criterion:** Participant identifies the at-risk product, explains why replenishment is needed, and identifies the suggested order quantity within two minutes without assistance.

### Evidence and changes

| Evidence from test | Interpretation | Change made |
|---|---|---|
| [OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [UI CHANGE] |
| [OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [UI CHANGE] |
| [OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [UI CHANGE] |

### Measured outcome

**Success criterion:** [EXACT CRITERION MEASURED.]

- Before change: [BASELINE RESULT.]
- After change: [RETEST RESULT.]
- Help required: [RESULT.]
- Test scope: [PARTICIPANT COUNT, DEVICE, AND METRICS RECORDED.]

---

## Slide 8 – Final prototype: demonstrate the key decision

**Main claim:** The clickable Figma prototype demonstrates the full five-screen replenishment task and exceptional-state recovery.

**Show:** Live Figma prototype walkthrough focused on `Reorder Recommendation`.

### Demo path

1. Start at **Inventory / Product Search**.
2. Select **Wireless Headphones (`WH-204`)** (`24 units`, `Critical`).
3. Review current stock, location (`Warehouse A`), and supplier (`TechSupply Ltd.`) on **Product Details**.
4. Open **Reorder Recommendation** and review `Expected demand` (`38 units`), `Supplier lead time` (`5 days`), `Safety stock` (`20 units`), and suggested quantity (`60 units`).
5. Continue to **Purchase Order** and verify `60 units × €42 = €2,520`.
6. Select **Create Purchase Order** to confirm **Purchase Order Created** (`PO #10484`).
7. Show exceptional-state recovery: **Empty Search (`No products found`)**, **Data Unavailable**, and **Purchase Order Validation Error**.

**Keep the demo short:** Spend most of the demo on **Reorder Recommendation**, showing how StockPilot explains the stock risk and keeps the manager in control of the order quantity.

### Demo backup

- Screen recording and screenshots of the full five-screen flow.
- Direct link to the prototype start screen.
- High-resolution captures of `Reorder Recommendation` (Desktop & Mobile) and `Purchase Order Created`.

**Final prototype link:** https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1

---

## Slide 9 – Scope and next steps

**Main claim:** StockPilot focuses on the single-product replenishment workflow and defines a concrete follow-up comprehension check.

### Current focus scope

- End-to-end single-product replenishment flow (`Inventory / Product Search → Product Details → Reorder Recommendation → Purchase Order → Purchase Order Created`).
- Responsive desktop and mobile layouts for the central `Reorder Recommendation` screen.
- Accessible status labels, visible keyboard focus, and explicit error-recovery paths.

### Next step

**Concrete uncertainty from Homework 9:** Do store managers immediately distinguish `Expected demand`, `Safety stock`, and `Suggested order quantity` on `Reorder Recommendation - Desktop` without needing shorter labels?

Run a follow-up comprehension test with at least three new relevant participants on the refined `Reorder Recommendation` screen.

**Measure:** Whether each participant can independently explain:
- the current stock (`24 units`) and why the product is flagged;
- how the inputs determine the suggested order quantity (`60 units`);
- what happens when selecting `Continue to Purchase Order`.

---

## Slide 10 – Self-reflection

**Main claim:** The strength of the project is grounding every interface decision in the store manager’s actual replenishment task and decision inputs.

### What is my strongest evidence?

Three semi-structured interviews with retail inventory managers and coordinators (`P1` on 14 Oct 2026, `P2` on 26 Oct 2026, `P3` on 9 Nov 2026; `Note 1`–`Note 18`) consistently showed that digital stock figures serve only as a starting cue (`Note 1`, `Note 7`) and replenishment decisions require lead time, inbound stock, pack size, and approval context (`Note 4`, `Note 13`).

### What would I examine further?

How StockPilot should present open purchase orders in transit, supplier case-pack constraints, and owner or buyer approval limits alongside `Expected demand` and `Safety stock` on `Reorder Recommendation`, so managers can immediately tell whether to submit an order (`60 units`) directly or route it for approval (`Note 5`, `Note 8`, `Note 13`, `Note 15`).

### What did I learn?

Interviewing three retail inventory staff (`P1`–`P3`) showed me that managers treat a system count or low-stock alert as only a starting cue and will not trust an unexplained reorder number without checking supplier lead time, inbound stock, and approval rules (`Note 1`, `Note 4`, `Note 13`). That finding reshaped `Reorder Recommendation` from a single suggested figure into a transparent decision breakdown displaying `Current stock` (`24 units`), `Expected demand` (`38 units`), `Supplier lead time` (`5 days`), and `Safety stock` (`20 units`) alongside an editable order quantity (`60 units`). It also reinforced keeping the flow focused around the manager’s five-screen task from `Inventory / Product Search` to `Purchase Order Created`, with explicit text status labels (`Healthy`, `Low`, `Critical`) and clear error recovery.
