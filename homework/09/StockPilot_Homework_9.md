# Homework – Iteration, Components, and a Mini Design System

**Student:** Brighton Onyango Ooko  
**Neptun ID:** J2ADF0  
**Project:** StockPilot – Intelligent Inventory Management  
**Tagline:** “Don’t just track inventory. Predict it.”

**Shareable Figma link:** ADD_YOUR_UPDATED_FIGMA_LINK_HERE  
**Mini design system page/frame:** `03 - Mini Design System`  
**Handoff screen:** `Reorder Recommendation - Desktop`

---

## 1. Project scope and main task

StockPilot supports a store manager who needs to review a product’s stock situation, understand a replenishment recommendation, and prepare a purchase order.

**Main task flow:**

Inventory / Product Search → Product Details → Reorder Recommendation → Purchase Order → Purchase Order Created

This iteration focuses on the repeated interface elements and interaction rules used in that flow. It does not attempt to componentize every possible future feature.

### Design goals

1. Make stock status and the reason for a recommendation easy to understand.
2. Make the next action and the result of that action predictable.
3. Keep repeated controls visually and behaviorally consistent.
4. Give developers enough information to implement the selected screen without guessing about states, validation or accessibility.

---

## 2. Decision log – three essential iterations

Complete the evidence field using the actual participant notes and finding IDs from Homework 8. Each hypothesis should be measurable. Keep the rejected alternative and trade-off visible.

### Iteration 1 – Make stock risk understandable without color alone

**Evidence / finding:**  
[ADD HOMEWORK 8 FINDING ID, PARTICIPANT CODE, AND OBSERVED BEHAVIOR. Example evidence to look for: a participant did not notice or correctly interpret a stock status because it was shown mainly through color.]

**Hypothesis:**  
If the stock status uses a text label and a short explanation in addition to its color, participants will identify the product’s risk level more accurately without relying on color alone.

**Change made:**  
- Add explicit status text such as `Healthy`, `Low stock`, or `Critical`.
- Add a short explanatory sentence where the risk needs interpretation.
- Keep status color as a supporting cue, not the only cue.
- Use the same status component and naming across Inventory, Product Details and Reorder Recommendation.

**Rejected alternative:**  
Use a stronger or brighter color only.

**Trade-off:**  
Text and explanation take more space, but provide a clearer meaning and support users who cannot distinguish the colors.

**Expected effect:**  
More participants correctly identify the status and explain its meaning without help.

**Open question:**  
Does the explanatory text remain understandable when the product has several stock indicators or when viewed on a narrow mobile screen?

### Iteration 2 – Explain the reorder recommendation

**Evidence / finding:**  
[ADD HOMEWORK 8 FINDING ID, PARTICIPANT CODE, AND OBSERVED BEHAVIOR. Example evidence to look for: a participant saw the suggested quantity but could not explain why it was recommended.]

**Hypothesis:**  
If the recommendation shows its key inputs and a plain-language reason, participants will be more likely to explain why replenishment is suggested and what the suggested quantity means.

**Change made:**  
Show the recommendation in a consistent information group:
- Current stock
- Expected demand during supplier lead time
- Safety stock / buffer
- Supplier lead time
- Suggested order quantity
- A short explanation of the recommendation

Example explanation (keep values consistent with the final prototype):  
“Your current stock may not cover expected demand before the next delivery. The suggested order helps restore the planned stock level.”

**Rejected alternative:**  
Show only a large suggested quantity and a “Create order” button.

**Trade-off:**  
The screen contains more information, but the recommendation is more transparent and easier to evaluate.

**Expected effect:**  
Participants can explain the reason for the recommendation and identify the suggested quantity without moderator help.

**Open question:**  
Do users understand the difference between expected demand, safety stock and the suggested order quantity, or are shorter labels needed?

### Iteration 3 – Improve purchase-order form feedback

**Evidence / finding:**  
[ADD HOMEWORK 8 FINDING ID, PARTICIPANT CODE, AND OBSERVED BEHAVIOR. Example evidence to look for: a participant missed a required field, did not notice a validation message, or was unsure whether the order had been created.]

**Hypothesis:**  
If required fields are clearly labelled and errors appear beside the relevant field in text, participants will correct invalid order details more successfully and understand when the order is complete.

**Change made:**  
- Give each field a persistent label.
- Show a clear focus state.
- Show validation text beside the field in error state.
- Preserve entered values when possible.
- Use a clear final action label such as `Create Purchase Order`.
- On the success screen, show a confirmation message and the purchase-order reference.

**Rejected alternative:**  
Use only a red border or a generic “Something went wrong” message.

**Trade-off:**  
Inline validation and a more informative confirmation require additional screen space, but reduce ambiguity.

**Expected effect:**  
Participants can identify and correct the field error, then recognize the success state without asking for confirmation.

**Open question:**  
Should validation appear while typing, when leaving a field, or only after submitting the form?

---

## 3. Check one modification against a success criterion

Choose one of the changes above and test it again. A retest with a participant who did not take part in the first round is useful, but if that is not possible, state that clearly.

### Selected modification

[CHOOSE ITERATION 1, 2 OR 3.]

### Success criterion

Use a criterion that matches the selected change. Suggested criteria:

- **Stock status:** Participant correctly identifies the stock status and explains it in their own words without help.
- **Recommendation explanation:** Participant correctly identifies why replenishment is recommended and what quantity is suggested without help.
- **Form validation:** Participant identifies the field error, corrects it, and reaches the confirmation state without moderator guidance.

**Selected criterion:** [WRITE THE EXACT CRITERION USED.]

### Check method

- Method: [RETEST / EXPERT REVIEW / ACCESSIBILITY CHECK / OTHER]
- Participant or reviewer code: [ANONYMOUS CODE; OR DESCRIBE THE NON-PARTICIPANT CHECK]
- Date: [DATE]
- Screen / prototype version: [VERSION OR FIGMA PAGE]
- Task: [TASK WORDING]
- Help provided: [NONE OR EXACT HELP]
- Metric: [TASK COMPLETION, CORRECT EXPLANATION, ERROR RECOVERY, TIME, ETC.]

### Result

| Measure | Before change | After change |
|---|---|---|
| Criterion result | [BASELINE FROM HOMEWORK 8, IF RECORDED] | [ACTUAL NEW RESULT] |
| Completion / correctness | [RESULT] | [RESULT] |
| Help required | [RESULT] | [RESULT] |
| Relevant observation | [EVIDENCE] | [EVIDENCE] |

**Conclusion:** [STATE WHETHER THE RESULT SUPPORTS THE HYPOTHESIS, PARTLY SUPPORTS IT, OR DOES NOT SUPPORT IT.]

**Limitations:**  
[STATE THE NUMBER AND TYPE OF PARTICIPANTS CHECKED, DEVICE / SCREEN DETAILS, AND METRICS RECORDED.]

---

## 4. Mini design system – Figma page structure

Create a separate Figma page named:

**`03 - Mini Design System`**

Recommended sections / frames:

1. `00 - Foundations`
2. `01 - Buttons`
3. `02 - Inputs`
4. `03 - Status and Cards`
5. `04 - Handoff Example`

Use Auto Layout for components and meaningful names for layers. Use component properties and variants rather than making separate unrelated copies of the same control.

### Component naming pattern

Use a consistent hierarchy:

- `Button/Primary`
- `Button/Secondary`
- `Button/Disabled`
- `Input/Text`
- `Input/Number`
- `Status/Healthy`
- `Status/LowStock`
- `Status/Critical`
- `Card/Product`
- `Card/Recommendation`

For components with variants, use properties such as:
- `Type = Primary | Secondary`
- `State = Default | Hover | Pressed | Focus | Disabled`
- `State = Default | Focus | Error | Disabled`

Only create components and variants that occur in the current StockPilot screens or are needed to express their states.

---

## 5. Foundations: variables, typography and spacing

### 5.1 Color variables

Create Figma color variables using role names. These are suggested starting values; check every actual foreground/background pairing in the final components.

| Variable | Suggested light-mode value | Role |
|---|---|---|
| `color/text/primary` | `#1F2937` | Main text |
| `color/text/secondary` | `#526071` | Supporting text |
| `color/surface/page` | `#FFFFFF` | Main screen background |
| `color/surface/subtle` | `#F9FAFB` | Secondary surfaces |
| `color/border/default` | `#667085` | Input and component boundaries |
| `color/action/primary` | `#1D4ED8` | Main action |
| `color/action/secondary` | `#FFFFFF` | Secondary button surface |
| `color/status/success` | `#166534` | Success status |
| `color/status/warning` | `#92400E` | Warning / low stock |
| `color/status/danger` | `#B42318` | Critical / error |

Rules:
- Use status text and labels as well as color.
- Do not use the action color for every decorative element.
- Use the same semantic variable for the same role across screens.
- If a tinted status background is added, check the text/background pair separately.
- Disabled controls must remain recognizable as controls, even though their visual emphasis is reduced.

### 5.2 Contrast requirements

Use WCAG AA as the baseline:
- Normal text: at least **4.5:1**.
- Large text: at least **3:1**.
- Important non-text component boundaries and visual control indicators: generally at least **3:1** against adjacent colors.

Previously proposed light-mode pairs to recheck in the actual Figma file:

| Foreground | Background | Previously calculated ratio | Requirement |
|---|---|---:|---|
| `#1F2937` | `#FFFFFF` | 14.68:1 | Pass for normal text |
| `#526071` | `#FFFFFF` | 6.42:1 | Pass for normal text |
| `#FFFFFF` | `#1D4ED8` | 6.70:1 | Pass for normal text |
| `#667085` | `#FFFFFF` | 4.97:1 | Check boundary visibility in context |

These ratios apply only to the exact pairs listed. Check all actual states, including error text, status backgrounds, focus indicators, hover states and disabled states. Record the results:

| Component / state | Foreground | Background | Ratio | Result |
|---|---|---|---:|---|
| Primary button / default | [HEX] | [HEX] | [RATIO] | [PASS / CHANGE] |
| Input / default border | [HEX] | [HEX] | [RATIO] | [PASS / CHANGE] |
| Input / error text | [HEX] | [HEX] | [RATIO] | [PASS / CHANGE] |
| Focus indicator | [HEX] | [HEX] | [RATIO] | [PASS / CHANGE] |
| Status label | [HEX] | [HEX] | [RATIO] | [PASS / CHANGE] |

**Dark mode:** Optional. If implemented, create a separate variable mode and verify the contrast of every used pair.

### 5.3 Text styles

Use a small set of text styles, with one sans-serif family (for example, Inter) throughout.

| Figma style | Suggested size / weight | Use |
|---|---|---|
| `Type/Heading` | 24 px / Semibold | Screen and section headings |
| `Type/Body` | 16 px / Regular | Main content, labels and descriptions |
| `Type/Caption` | 14 px / Regular or Medium | Supporting metadata only |

Rules:
- Use sentence case.
- Do not use caption size for essential instructions or critical inventory information.
- Keep quantities and units together, e.g. `24 units`.
- Use persistent labels for inputs; placeholder text is not a replacement for a label.

### 5.4 Spacing variables

Use an 8 px base system, with 4 px for small adjustments.

| Variable | Value | Use |
|---|---:|---|
| `space/1` | 4 px | Small icon-to-label gap |
| `space/2` | 8 px | Compact related elements |
| `space/3` | 16 px | Form rows and content groups |
| `space/4` | 24 px | Section spacing |
| `space/5` | 32 px | Major layout separation |

Apply Auto Layout and reuse spacing tokens rather than entering unrelated values on every screen.

---

## 6. Reusable components and variants

### 6.1 Buttons

Create a button component with properties such as:

- `Type = Primary | Secondary`
- `State = Default | Hover | Pressed | Focus | Disabled`

Required visible examples:
- Primary / Default
- Secondary / Default
- Primary / Disabled
- Secondary / Disabled

Rules:
- Use one prominent primary action per screen where possible.
- Use a secondary button for supporting actions such as Back or Cancel.
- Use clear verb-based labels: `Review Recommendation`, `Continue to Purchase Order`, `Create Purchase Order`.
- Keep padding, height, radius and typography consistent.
- Include a visible focus treatment for keyboard users.
- Disabled state must look inactive and must not appear clickable. If possible, add a short explanation when the reason for disabling is not obvious.

### 6.2 Input fields

Create a reusable input component with properties:

- `Type = Text | Number`
- `State = Default | Focus | Error | Disabled`

Required examples:
- Default: neutral border, persistent label, optional hint.
- Focus: clearly visible focus indicator.
- Error: error text next to the relevant field, not just a red border.
- Disabled: clearly unavailable, with readable label and value where relevant.

Rules:
- Use a persistent label.
- Use placeholder text only as a hint or example.
- Explain what needs correcting.
- Keep the user’s entered value after validation errors where possible.
- For order quantity, use a number-oriented field and state the unit (for example, `Quantity (units)`).

### 6.3 Status component

Create only the status types used in StockPilot:

- `Status/Healthy`
- `Status/LowStock`
- `Status/Critical`

Each status should have:
- Text label
- Semantic color treatment
- Optional icon if it improves recognition
- Consistent padding and typography

Do not make the color or icon the only source of meaning.

### 6.4 Product card

Create `Card/Product` if the same product summary appears in more than one place.

Suggested content:
- Product name
- SKU
- Current stock and unit
- Location
- Stock status

Keep the product name and SKU easy to distinguish. Make the click target clear if the card or row opens Product Details.

### 6.5 Recommendation card

Create `Card/Recommendation` for the reorder decision screen.

Suggested content:
- Recommendation title
- Suggested order quantity
- Short reason
- Key supporting inputs
- Primary next action

Do not hide the explanation behind an icon or hover-only interaction.

### 6.6 Supplier dropdown component

Include only controls that occur in the StockPilot replenishment screens:
- `Input/Dropdown` for supplier selection on the Purchase Order screen, with `Default`, `Focus`, `Selected`, and `Error` states.

---

## 7. Selected screen prepared for developer handoff

<badge color="info">Suggested handoff screen</badge>

**Screen:** `Reorder Recommendation - Desktop`

This is the most important decision screen in the main StockPilot task because the manager must understand the risk and decide whether to continue to a purchase order.

### 7.1 Handoff frame contents

The frame should include:
1. Product identity: Wireless Headphones, SKU WH-204.
2. Current stock with units.
3. Risk/status label with explanatory text.
4. Key recommendation inputs, such as expected demand, safety stock and supplier lead time.
5. Suggested order quantity.
6. Primary action: `Continue to Purchase Order`.
7. Secondary action: `Back to Product Details`.

Keep all product values and calculation figures consistent across every screen.

### 7.2 Required states

Prepare the selected screen or its component states for:

| State | Expected behavior |
|---|---|
| Default | Shows product data and recommendation. |
| Loading (if represented) | Indicates that data is being retrieved; do not show stale values as current without a label. |
| Data unavailable / outdated | Explains what is missing or outdated and provides a retry or return path. |
| No replenishment needed (if supported) | Explains why no order is recommended and does not present a misleading create-order action. |
| Action focus | Keyboard focus is clearly visible on interactive controls. |
| Disabled primary action | Explains why the action cannot be used, where the reason is not obvious. |

Include all states relevant to the replenishment decision flow.

### 7.3 Behavior annotations

Add numbered notes directly beside the handoff frame:

1. **Product identity:** The product name and SKU identify which item the recommendation concerns.
2. **Stock status:** The status is communicated using a text label and not color alone.
3. **Recommendation explanation:** Show the inputs that influence the suggestion and a short plain-language reason.
4. **Suggested quantity:** Display the unit with the number and keep it aligned with the inputs shown.
5. **Primary action:** `Continue to Purchase Order` navigates to the Purchase Order screen.
6. **Secondary action:** `Back to Product Details` returns to the previous product screen.
7. **Data unavailable:** If required values are missing or outdated, do not present the recommendation as reliable; show an explanation and recovery path.
8. **Keyboard focus:** All actionable controls have a visible focus indicator and a logical focus order.
9. **Responsive behavior:** On narrow screens, stack information groups vertically and keep the primary action easy to find without horizontal scrolling.

### 7.4 Variable references

List the exact Figma variables used in the handoff frame. Example:

- `color/text/primary`
- `color/text/secondary`
- `color/surface/page`
- `color/surface/subtle`
- `color/border/default`
- `color/action/primary`
- `color/status/warning`
- `color/status/danger`
- `space/1` through `space/5`
- `Type/Heading`
- `Type/Body`
- `Type/Caption`

Remove any variable not actually used and add any variable that is used.

---

## 8. Proposed next step to reduce a concrete uncertainty

**Uncertainty:** Do store managers understand the recommendation inputs and the suggested order quantity, or do they need a simpler explanation?

**Next step:** Run a short follow-up comprehension test on the refined Reorder Recommendation screen with at least three relevant people who were not all part of the original test, if possible.

**Task:** “Please review this product information and explain what you think the recommendation is telling you and what you would do next.”

**Measure:**
- Can they identify the current stock?
- Can they explain why the product may need replenishment?
- Can they identify the suggested order quantity and its unit?
- Can they explain what the primary action will do?

**Success criterion:** Each participant can correctly explain the stock risk, the reason for the recommendation and the suggested quantity without moderator help.

This follow-up directly tests whether the iteration improved comprehension, rather than only checking whether the screen looks more consistent.
