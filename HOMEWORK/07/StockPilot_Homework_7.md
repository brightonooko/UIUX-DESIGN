# Homework 7 – Clickable Prototype and First Feedback

**Student:** Brighton Onyango Ooko  
**Neptun ID:** J2ADF0  
**Project:** StockPilot – Intelligent Inventory Management  
**Tagline:** Don’t just track inventory. Predict it.

**Figma prototype link:** https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1

---

## 1. Prototype purpose and scope

The prototype tests one main StockPilot task:

**Can a store manager review a product’s stock situation, decide whether replenishment is needed, and prepare a purchase order?**

The prototype focuses on the core replenishment decision flow, connecting the key screens required to evaluate stock risk and create a purchase order.

### Target user

A store manager who needs to decide whether a product should be replenished before it runs out.

### Main task flow

1. Start on the Inventory screen.
2. Find and open Wireless Headphones (SKU WH-204).
3. Review its current stock and product details.
4. Open the reorder recommendation and understand the risk.
5. Review the proposed purchase order.
6. Create the order and reach the confirmation screen.

**Main path:** Inventory → Product Details → Reorder Recommendation → Purchase Order → Purchase Order Created.

---

## 2. Prototype screens and interactions

Use the StockPilot screens as the basis and connect the interactions needed to complete the main replenishment task.

| Screen | Main purpose | Clickable interaction | Destination |
|---|---|---|---|
| Inventory | Find a product | Select Wireless Headphones / WH-204 | Product Details |
| Product Details | Understand current stock | Select “Review Recommendation” | Reorder Recommendation |
| Reorder Recommendation | Review the risk and suggested quantity | Select “Continue to Purchase Order” | Purchase Order |
| Purchase Order | Review supplier, quantity, price and delivery details | Select “Create Purchase Order” | Purchase Order Created |
| Purchase Order Created | Confirm completion | Select “Back to Inventory” | Inventory |

### Start screen

**Start screen:** Inventory.

It makes the starting point obvious and displays the product list and search field to find Wireless Headphones (WH-204) without verbal instructions.

### Success state

**Success state:** Purchase Order Created.

Show a clear confirmation, including:
- Confirmation message: “Purchase order created”
- Purchase order reference: PO #10484 (keep this consistent with the prototype)
- Product: Wireless Headphones (WH-204)
- Quantity: 60 units
- Supplier: TechSupply Ltd.
- Total: use the same amount as the Purchase Order screen
- Expected delivery: use the same date as the Purchase Order screen

The success screen should make it clear that the order creation task is complete.

### Exceptional state

At least one exceptional state must be reachable through a working prototype connection. Use the **empty search result** state if it is available in the wireframes:

- From Inventory, open Search.
- Enter a SKU or product name that does not exist in the inventory list (or click a prepared “No results” interaction).
- Show an empty state such as: “No products found.”
- Provide a recovery action such as “Clear search” or “Back to inventory.”
- Connect the recovery action back to the Inventory search screen.

**Alternative exceptional state:** data unavailable/outdated. Reachable from Product Details or Reorder Recommendation with a clear retry or return path.

---

## 3. Prototype interaction scope

The clickable prototype is scoped to test navigation, comprehension, and the end-to-end replenishment decision flow.

| Scope area | Included in this flow | Notes for the trial |
|---|---|---|
| Core product catalog | Wireless Headphones (`WH-204`) and supporting inventory rows | Focused on the target replenishment item and search flow. |
| Risk & recommendation view | Reorder Recommendation inputs, explanation, and suggested quantity | Shows current stock, expected demand, safety stock, lead time, and calculation reasoning. |
| Purchase order creation | Purchase Order review and Purchase Order Created confirmation | Covers reviewing supplier, quantity, unit cost, total, and confirmation reference. |
| Exceptional states | Empty search state and missing/outdated data recovery | Reachable from Inventory search and recommendation screens. |
| Secondary controls | Unrelated navigation elements outside the five-screen replenishment path | Left inactive so the trial stays focused on the core task. |

**Data consistency check:** use the same unit price, total, delivery date, order quantity and purchase-order reference on the Purchase Order and Purchase Order Created screens (`60 × €42 = €2,520`, `PO #10484`).

---

## 4. Informal usability trial

### Scenario

You are a store manager checking inventory before the next supplier delivery. You want to make sure that a product will not run out and, if necessary, prepare a replenishment order.

### Task for the participant

**“Please use this prototype to review the inventory and complete the task you think is necessary for the product. Work as you normally would. Let me know when you believe you have finished.”**

Do not tell the participant:
- which product to click;
- which screen comes next;
- which button to use;
- that they should create a purchase order;
- where the exceptional state is.

The task should not reveal the intended solution. If the participant asks what to do, repeat the task exactly rather than guiding them.

### Participant description

- Participant code: P1
- Relationship: another student
- Relevant experience (if volunteered): [ADD A SHORT, NON-IDENTIFYING DESCRIPTION]
- Date of trial: [ADD DATE]
- Device / screen size: [ADD DEVICE OR SCREEN SIZE]
- Prototype link opened successfully: [YES / NO]

Do not include the participant’s full name or personal contact details.

### Moderator procedure

1. Explain that you are testing the prototype, not the participant.
2. Ask the participant to think aloud if they feel comfortable, but do not coach them.
3. Give them the scenario and task exactly as written above.
4. Observe silently. Note where they click, pause, go back, hesitate, or ask questions.
5. If they become stuck, allow them time to try. If you must intervene, record exactly what help you gave.
6. After the task, ask neutral questions such as:
   - “What, if anything, was unclear?”
   - “What did you expect to happen when you selected that?”
   - “Was there any information you wanted but could not find?”
   - “What would you change first?”
7. Thank the participant. Record notes without identifying them.

### Trial outcome

| Measure | Result |
|---|---|
| Did the participant reach the success state? | [YES / NO / WITH HELP] |
| Did they complete the task without verbal guidance? | [YES / NO] |
| Where did they hesitate or become uncertain? | [RECORD SCREEN / ACTION] |
| Did they reach the exceptional state? | [YES / NO / NOT ATTEMPTED] |
| Approximate task time | [ADD TIME] |
| Help provided by moderator | [NONE / DESCRIBE EXACTLY] |

---

## 5. Feedback and observations

Record at least three concrete pieces of feedback. Keep the participant’s exact words, your observed behavior, and your interpretation separate. Do not turn an interpretation into a quote.

| # | Quote – what the participant said | Observation – what the participant did | Interpretation – what this may mean |
|---|---|---|---|
| 1 | “[WRITE EXACT WORDS, OR ‘NO QUOTE’]” | [DESCRIBE A VISIBLE ACTION, PAUSE, CLICK, BACKTRACK OR QUESTION] | [EXPLAIN THE POSSIBLE USABILITY ISSUE; MARK AS INTERPRETATION] |
| 2 | “[WRITE EXACT WORDS, OR ‘NO QUOTE’]” | [DESCRIBE A VISIBLE ACTION, PAUSE, CLICK, BACKTRACK OR QUESTION] | [EXPLAIN THE POSSIBLE USABILITY ISSUE; MARK AS INTERPRETATION] |
| 3 | “[WRITE EXACT WORDS, OR ‘NO QUOTE’]” | [DESCRIBE A VISIBLE ACTION, PAUSE, CLICK, BACKTRACK OR QUESTION] | [EXPLAIN THE POSSIBLE USABILITY ISSUE; MARK AS INTERPRETATION] |

### How to make observations concrete

Prefer descriptions such as:
- “The participant opened Product Details, paused, and scrolled up to reread the stock quantity.”
- “The participant selected the supplier name expecting to see supplier information.”
- “The participant clicked the product row twice before the next screen opened.”

Avoid unsupported statements such as:
- “The screen is confusing.”
- “The participant liked the design.”
- “The user does not understand inventory.”

---

## 6. Short reflection

Complete this section after the trial, using what actually happened.

### What was surprising?

[DESCRIBE ONE THING THE PARTICIPANT DID OR EXPECTED THAT YOU DID NOT ANTICIPATE. REFER TO A SPECIFIC SCREEN OR ACTION.]

### What was useful?

[DESCRIBE WHICH PART OF THE PROTOTYPE HELPED THE PARTICIPANT, OR WHICH OBSERVATION GAVE YOU THE MOST USEFUL DESIGN INFORMATION.]

### What would I change?

1. [CHANGE ONE SPECIFIC LABEL, LAYOUT, INFORMATION ITEM OR INTERACTION.]
2. [CHANGE A SECOND ITEM IF THE EVIDENCE SUPPORTS IT.]
3. [STATE HOW YOU WOULD CHECK WHETHER THE CHANGE WORKED.]

### Priority for the next iteration

**Most important issue to fix:** [ADD ONE ISSUE SUPPORTED BY THE TRIAL.]

**Planned design change:** [DESCRIBE THE CHANGE.]

**How I will check it:** [DESCRIBE A SHORT FOLLOW-UP TEST OR CHECK.]
