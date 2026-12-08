# StockPilot – Project Presentation (5–10 minutes)

**Student:** Brighton Onyango Ooko  
**Neptun ID:** J2ADF0  
**Project:** StockPilot – Intelligent Inventory Management  
**Tagline:** “Don’t just track inventory. Predict it.”

**Presentation link / slides:** ADD_YOUR_SHAREABLE_FIGMA_OR_PRESENTATION_LINK_HERE  
**Final clickable Figma prototype:** https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1

---

## Presentation story and timing

Suggested length: **7–8 minutes**, followed by questions if needed.

| Slide | Main message | Suggested time |
|---|---|---:|
| 1. The project | Why this problem matters | 30 sec |
| 2. The problem | The store manager’s decision is difficult | 50 sec |
| 3. Research | What I learned from users | 60 sec |
| 4. Persona and journey | Who I designed for and where the difficulty occurs | 50 sec |
| 5. Opportunity and solution | Why I chose this direction | 50 sec |
| 6. Design decisions | How the solution supports the task | 60 sec |
| 7. Feedback and iteration | What testing showed and what changed | 80 sec |
| 8. Final prototype | Demonstrate the key decision | 60 sec |
| 9. Scope and next steps | Focused flow and next validation step | 50 sec |
| 10. Reflection | What I learned and would investigate next | 30 sec |

Keep each slide focused on one main claim. Use a screenshot, diagram, quote or short metric rather than long paragraphs.

---

## Slide 1 – StockPilot: making replenishment decisions clearer

**Main claim:** StockPilot explores how an inventory tool can help a store manager recognize stock risk and decide what to do next.

**Show:**
- Project name and tagline.
- One simple visual of the flow: **Monitor → Predict → Recommend → Act**.
- A short statement about why you chose the topic.

**Slide text:**

**StockPilot – Intelligent Inventory Management**

“Don’t just track inventory. Predict it.”

I chose this topic because inventory management involves more than recording quantities: store managers also need to decide whether stock will last until the next delivery and whether replenishment is needed.

**Reason for choosing the topic:** [ADD CONTEXT FROM THE PROJECT BRIEF OR YOUR OWN MOTIVATION.]

---

## Slide 2 – The problem: stock information does not automatically make the decision clear

**Main claim:** A store manager needs to consider current stock, expected demand, safety stock and supplier lead time together.

**Show:**
- A simple problem diagram with the four information inputs.
- The problem statement.
- One real research observation if you have one.

**Problem statement:**

“The problem of the store manager is that they may not have a clear way to assess whether a product’s current stock will last until the next supplier delivery, because of which they may make a late or unsuitable replenishment decision and the product may run out or be over-ordered.”

**Target user:** Store manager responsible for checking stock and deciding whether to replenish a product.

**Key pain points:**
- Finding products that need attention.
- Understanding whether stock will last through supplier lead time.
- Knowing why a reorder is recommended.
- Deciding an appropriate order quantity.
- Understanding whether a purchase order has been prepared successfully.

**Evidence:** [ADD INTERVIEW QUOTE OR OBSERVATION FROM HOMEWORK 2.]

---

## Slide 3 – Research: what I learned from participants

**Main claim:** The design direction should be based on what participants actually do and need, not on assumptions.

**Show:**
- Your research method and number of participants.
- Two or three real insights.
- One short anonymized quote or observation.

**Research method:** [INTERVIEW / QUESTIONNAIRE / OBSERVATION – STATE WHAT YOU ACTUALLY DID.]

**Participants:** [NUMBER AND RELEVANT EXPERIENCE; DO NOT INCLUDE NAMES OR PERSONAL DETAILS.]

### Research insight 1

- **Observation:** [WHAT A PARTICIPANT ACTUALLY SAID OR DID.]
- **Interpretation:** [WHAT YOU THINK IT MEANS.]
- **Design consequence:** [WHAT THIS MEANS FOR STOCKPILOT.]

### Research insight 2

- **Observation:** [WHAT A PARTICIPANT ACTUALLY SAID OR DID.]
- **Interpretation:** [WHAT YOU THINK IT MEANS.]
- **Design consequence:** [WHAT THIS MEANS FOR STOCKPILOT.]

---

## Slide 4 – Persona and journey: one user, one task

**Main claim:** The project is organized around the store manager’s replenishment task, from finding a product to deciding what to do.

**Show:**
- Your research-based persona.
- A single-task journey map.
- Highlight the point where the main difficulty occurs.

### Persona

**Name / label:** Store Manager (Alex)

- **Situation:** [CONTEXT.]
- **Goal:** Review stock and make a suitable replenishment decision.
- **Knowledge:** [WHAT RESEARCH SHOWED.]
- **Constraint:** [LIMITATION.]
- **Risk:** [WHAT CAN GO WRONG DURING THE TASK.]

### Journey

| Step | User action | Difficulty / evidence | Opportunity |
|---|---|---|---|
| 1. Find product | Searches or browses inventory | [ADD EVIDENCE] | Make product finding clear |
| 2. Review stock | Checks current quantity and status | [ADD EVIDENCE] | Show stock information together |
| 3. Understand risk | Considers demand and delivery time | [ADD EVIDENCE] | Explain why attention is needed |
| 4. Decide quantity | Reviews the suggested order | [ADD EVIDENCE] | Make quantity and reasoning clear |
| 5. Prepare order | Reviews and creates purchase order | [ADD EVIDENCE] | Provide clear validation and confirmation |

---

## Slide 5 – Choosing the solution direction

**Main claim:** I chose an explainable replenishment decision flow rather than adding more inventory features.

**Show:**
- Your HMW question.
- A few considered ideas.
- The chosen direction and why it was selected.

**How might we question:**

“How might we help a store manager understand whether a product will last until the next delivery and decide whether and how much to reorder?”

**Ideas considered:**
- Stock coverage / risk indicator.
- Reorder-point alert.
- Recommendation with explanation.
- Suggested order quantity.
- Editable order quantity.
- Purchase-order review and confirmation.

**Chosen direction:**

A focused flow that shows:
1. Current product stock.
2. Stock risk and the information behind it.
3. Suggested replenishment quantity.
4. A clear path to review and prepare a purchase order.

**Why this direction:** [CONNECT TO RESEARCH INSIGHTS, PROJECT CONSTRAINTS AND PRIORITIZATION.]

---

## Slide 6 – Main design decisions

**Main claim:** The interface makes the decision visible step by step.

**Show:** A small flow or selected screen details, not a gallery of every screen.

### Decision 1 – Show the product situation first

**Design decision:** Display product identity, current stock and stock status together.

**Reason:** [ADD SUPPORTING RESEARCH OR USABILITY FINDING.]

### Decision 2 – Explain the recommendation

**Design decision:** Show the key inputs and a plain-language explanation alongside the suggested quantity.

**Reason:** [ADD SUPPORTING RESEARCH OR USABILITY FINDING.]

### Decision 3 – Make the next action clear

**Design decision:** Use a clear primary action to continue to purchase-order review, followed by a visible success state.

**Reason:** [ADD SUPPORTING RESEARCH OR USABILITY FINDING.]

### Design system decisions

Mention briefly:
- Role-based color variables, with status communicated by text as well as color.
- Consistent heading, body and caption text styles.
- Reusable primary, secondary and disabled buttons.
- Input default, focus and error states.
- Consistent spacing and component naming.

---

## Slide 7 – Feedback and iteration: what changed after testing?

**Main claim:** Usability feedback should lead to specific changes, and each change should be traceable to evidence.

**Show:**
- The number and type of participants actually tested.
- One or two anonymized observations.
- Before-and-after examples of the most important fixes.
- The result measured against the success criterion.

### Test summary

- **Participants:** [ACTUAL NUMBER; HOMEWORK 8 REQUIRES AT LEAST THREE.]
- **Relevant experience:** [SHORT ANONYMIZED DESCRIPTION.]
- **Task tested:** [ACTUAL TASK.]
- **Success criterion:** [EXACT CRITERION.]

### Evidence and changes

| Evidence from test | Interpretation | Change made |
|---|---|---|
| [REAL OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [ACTUAL CHANGE] |
| [REAL OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [ACTUAL CHANGE] |
| [REAL OBSERVATION / QUOTE, P1/P2/P3] | [INTERPRETATION] | [ACTUAL CHANGE] |

### Measured outcome

**Success criterion:** [EXACT CRITERION, FOR EXAMPLE: participant correctly explains the stock risk and suggested order quantity without help.]

- Before change: [BASELINE RESULT, IF RECORDED.]
- After change: [ACTUAL RETEST RESULT.]
- Help required: [RESULT.]
- Limitation: [SMALL SAMPLE, PARTICIPANT EXPERIENCE, DEVICE, PROTOTYPE LIMITATIONS, OR MISSING BASELINE.]

---

## Slide 8 – Final prototype: demonstrate the key decision

**Main claim:** The prototype demonstrates the main replenishment task from product review to purchase-order confirmation.

**Show:** A short live Figma prototype demo.

### Demo path

1. Start at Inventory / Product Search.
2. Open Wireless Headphones (WH-204).
3. Review current stock and product details.
4. Open Reorder Recommendation.
5. Explain the risk and suggested quantity.
6. Continue to Purchase Order.
7. Show the Purchase Order Created confirmation.

**Keep the demo short:** spend most of the time on the Reorder Recommendation screen. Explain what information supports the decision and what the primary action does.

### Demo backup

Prepare these before presenting:
- A short screen recording or screenshots of the complete flow.
- A direct link to the prototype start screen.
- Screenshots of the Reorder Recommendation and Purchase Order Created screens.
- A backup PDF or slide sequence in case the prototype link or internet connection fails.

Do not rely only on a live click-through.

**Final prototype link:** https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1

---

## Slide 9 – Scope and next steps

**Main claim:** StockPilot focuses on the single-product replenishment decision flow and defines the next usability validation step.

### Current focus scope

- Single-product replenishment workflow from Inventory Search to Purchase Order Created.
- Transparent stock risk breakdown combining current stock, expected demand, safety stock, and supplier lead time.
- Accessible status badges, keyboard-navigable controls, and explicit form validation/error recovery states.

### Next step

**Primary question to explore next:** [CHOOSE ONE QUESTION TO EXPLORE IN THE NEXT ITERATION.]

Run a follow-up comprehension check with additional store managers to confirm they independently understand the recommendation inputs, suggested order quantity, and purchase-order confirmation state.

**Measure:** Whether participants can independently explain:
- why the product needs attention;
- what the suggested order quantity means;
- what will happen when they continue.

---

## Slide 10 – Self-reflection

**Main claim:** The strongest part of the project is the evidence that supports the most important design decision; the next step is expanding testing across broader scenarios.

### What is my strongest evidence?

[NAME THE STRONGEST OBSERVATION, QUOTE, OR TEST RESULT AND WHY IT MATTERED.]

### What would I examine further?

[NAME ONE SPECIFIC QUESTION ABOUT THE REPLENISHMENT FLOW OR RECOMMENDATION INPUTS.]

### What did I learn?

[WRITE TWO OR THREE SENTENCES ABOUT HOW research or usability testing changed your design decisions. Use a concrete example.]

**Suggested reflection structure:**

“My strongest evidence is [specific evidence] because [reason]. It led me to change [design element]. However, I have not yet established [remaining uncertainty]. My next step would be [specific test or development activity], measured by [success criterion].”
