# Homework 3 -- Usability and Accessibility Audit

## Student information

-   **Name:** Brighton Onyango Ooko
-   **Neptun ID:** J2ADF0
-   **Project:** StockPilot -- Intelligent Inventory Management
-   **Related homework:** Homework 1 -- Finding an Idea and Exploring
    the Problem; Homework 2 -- User Research, Persona, and User Journey

## FigJam / Figma board

-   **Shareable board link:** [Add FigJam or Figma link here](ADD_YOUR_BOARD_LINK_HERE)
-   **Competitor examined:** Zoho Inventory
-   **Official website:** https://www.zoho.com/inventory/

------------------------------------------------------------------------

# 1. Examined service and task

## 1.1 Service description

**Zoho Inventory** is an inventory-management service. It is selected
for this audit because its product category and inventory workflows are
relevant to StockPilot's intended use.

**Service:** Zoho Inventory\
**Website:** https://www.zoho.com/inventory/\
**Relevant user:** A store manager or inventory worker who manages
products and replenishment.\
**Purpose of the task:** Find a product, review its inventory
information and proceed to create or review a purchase order.

## 1.2 Task to examine

> Imagine you are responsible for inventory. Find a product that needs
> replenishment, review the relevant product and supplier information,
> and determine how you would create a purchase order.

Record the exact path and screen names you actually encounter while
inspecting the service. Interface labels and available features may vary
by account, configuration or product version.

## 1.3 Inspection record

-   **Date inspected:** \[Add date\]
-   **Device / viewport:** \[Desktop or mobile; add viewport if known\]
-   **Access type:** \[Public pages / trial account / demonstration
    account\]
-   **Task completed:** \[Yes / partly / no\]
-   **Screenshots captured:** \[List screenshot filenames or FigJam
    frame references\]
-   **Limitations:** \[For example, features unavailable without an
    account\]

------------------------------------------------------------------------

# 2. Annotated usability findings

The assignment requires at least six findings. Complete each finding
below based on your inspection of Zoho Inventory, attaching a screenshot
or precise screen detail for each observation.

For each finding, document: 1. What was observed (not an opinion). 2.
The relevant usability heuristic or WCAG principle. 3. The consequence
for the task persona. 4. A design improvement direction.

## Finding 1 -- Finding a product

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Describe what the interface actually does
    when you try to find a product.\]
-   **Problem:** \[Explain the obstacle, if one was observed.\]
-   **Principle:** Recognition rather than recall; visibility of system
    status; or another relevant heuristic.
-   **Consequence for the persona:** \[Explain how this affects finding
    the correct product.\]
-   **Improvement direction:** \[Describe a task-focused improvement,
    such as clearer search, product identifiers or filters, if supported
    by the observation.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

## Finding 2 -- Understanding stock status

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Record how stock quantity or status is
    presented.\]
-   **Problem:** \[Describe any ambiguity or missing information
    actually observed.\]
-   **Principle:** Visibility of system status; information should not
    rely on colour alone where relevant.
-   **Consequence for the persona:** \[Explain whether the user can
    recognize which product needs attention.\]
-   **Improvement direction:** \[For example, combine clear text labels
    with visual status indicators, if needed.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

## Finding 3 -- Reviewing supplier information

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Record where supplier and delivery
    information appear in the examined task.\]
-   **Problem:** \[Describe any extra navigation, missing information or
    ambiguity actually observed.\]
-   **Principle:** Match between the system and the real world;
    information hierarchy; or another relevant heuristic.
-   **Consequence for the persona:** \[Explain how this affects the
    replenishment decision.\]
-   **Improvement direction:** \[Describe how related product and
    supplier information could be easier to review.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

## Finding 4 -- Entering order quantity

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Record the quantity field, its label,
    default value and any validation you actually see.\]
-   **Problem:** \[Describe any unclear input requirement or missing
    validation actually observed.\]
-   **Principle:** Error prevention; consistency and standards; form
    accessibility where relevant.
-   **Consequence for the persona:** \[Explain the risk of entering an
    incorrect quantity.\]
-   **Improvement direction:** \[For example, clear units, field labels
    and helpful validation.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

## Finding 5 -- Reviewing purchase-order details

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Record which supplier, item, quantity,
    unit cost and total are visible before submission.\]
-   **Problem:** \[Describe any missing or difficult-to-check
    information actually observed.\]
-   **Principle:** Error prevention; user control and freedom;
    consistency and standards.
-   **Consequence for the persona:** \[Explain how this could affect
    confidence or order accuracy.\]
-   **Improvement direction:** \[For example, provide a clear review
    step and itemized totals.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

## Finding 6 -- Understanding order completion

-   **Screen / screenshot:** \[Attach screenshot and identify the area\]
-   **Observed phenomenon:** \[Record the feedback shown after saving or
    creating an order. If you cannot complete the task, state that.\]
-   **Problem:** \[Describe any unclear or missing confirmation actually
    observed.\]
-   **Principle:** Visibility of system status and informative feedback.
-   **Consequence for the persona:** \[Explain whether the user knows
    the order was created and what to do next.\]
-   **Improvement direction:** \[For example, show a clear success
    message and order reference.\]
-   **Severity / priority:** \[Low / medium / high, with a short
    reason\]

------------------------------------------------------------------------

# 3. Accessibility findings

At least two findings must concern accessibility. At least one check
must be performed manually, not only with an automated tool.

## Accessibility finding A -- Colour and stock status

-   **Screen / screenshot:** \[Attach the relevant screen\]
-   **Manual check:** Inspect whether status is communicated through
    colour alone. Look for text labels, icons or other non-colour cues.
-   **Observed result:** \[Record what is actually present.\]
-   **Accessibility principle:** WCAG 1.4.1 -- Use of Color.
-   **User consequence:** If colour is the only signal, a user who
    cannot distinguish the colours may not understand the stock status.
-   **Improvement direction:** Provide a text label such as "Healthy",
    "Low" or "Critical" in addition to colour, if the observed interface
    needs it.

## Accessibility finding B -- Keyboard operation and visible focus

-   **Screen / screenshot or short recording reference:** \[Record the
    relevant screen and controls\]
-   **Manual check:** Use only the keyboard. Press Tab and Shift+Tab to
    move through the interface; use Enter or Space to activate controls
    where appropriate. Check whether focus is visible and whether the
    product search and purchase-order task can be completed without a
    mouse.
-   **Observed result:** \[Record which controls can and cannot be
    reached or operated, and whether focus is visible.\]
-   **Accessibility principle:** WCAG 2.1.1 -- Keyboard; WCAG 2.4.7 --
    Focus Visible (WCAG 2.2 AA also has Focus Not Obscured
    requirements).
-   **User consequence:** A person who relies on a keyboard may be
    unable to find a product or complete an order if important controls
    cannot be reached or operated.
-   **Improvement direction:** Make interactive controls keyboard
    operable and provide a clear, visible focus indicator.

------------------------------------------------------------------------

# 4. Deceptive-pattern check

The assignment asks you to identify a deceptive pattern only if you find
one in the examined task.

-   **Was a deceptive pattern observed?** \[Yes / no / unable to
    determine\]
-   **Screen and screenshot:** \[Add evidence\]
-   **What happened:** \[Describe the exact observed behaviour; do not
    infer intent.\]
-   **Pattern type, if applicable:** \[For example, hidden cost,
    misleading consent, or difficult cancellation\]
-   **User consequence:** \[Explain how it could mislead or disadvantage
    the user.\]
-   **Fair alternative:** \[Describe a transparent design that gives the
    user clear information and control.\]

If none was observed, write:

> No deceptive pattern was identified in the task and screens inspected.
> This does not establish that no deceptive patterns exist elsewhere in
> the service.

------------------------------------------------------------------------

# 5. Interface-state audit

Examine the same product-search and purchase-order task. For each state,
record whether it was present, missing or weak. Attach evidence where
possible.

  ----------------------------------------------------------------------------
  State          What to inspect  Observed       Evidence /     Improvement
                                  status         screen detail  direction
  -------------- ---------------- -------------- -------------- --------------
  **Normal**     Product list,    \[Present /    \[Add          \[Add
                 product details  weak / missing evidence\]     direction\]
                 and              / not tested\]                
                 purchase-order                                 
                 form in ordinary                               
                 use                                            

  **Loading**    Feedback while   \[Present /    \[Add          \[Add
                 product or order weak / missing evidence\]     direction\]
                 information is   / not tested\]                
                 loading                                        

  **Empty**      Search with no   \[Present /    \[Add          \[Add
                 matching product weak / missing evidence\]     direction\]
                 or a list with   / not tested\]                
                 no records                                     

  **Error**      Invalid input,   \[Present /    \[Add          \[Add
                 failed save or   weak / missing evidence\]     direction\]
                 other task error / not tested\]                

  **Success**    Confirmation     \[Present /    \[Add          \[Add
                 after a purchase weak / missing evidence\]     direction\]
                 order is created / not tested\]                

  **Disabled**   Unavailable      \[Present /    \[Add          \[Add
                 action, such as  weak / missing evidence\]     direction\]
                 a submit action  / not tested\]                
                 before required                                
                 fields are                                     
                 complete                                       
  ----------------------------------------------------------------------------

Do not mark a state as missing just because it did not appear during one
attempt. If you could not trigger or inspect it, use "not tested".

------------------------------------------------------------------------

# 6. Persona update from Homework 2

Review the Store Manager persona from Homework 2 and record any update
revealed by the usability and accessibility audit.

## Persona update record

-   **Previous persona need or risk:** \[Copy the relevant item from
    Homework 2.\]
-   **New audit evidence:** \[Finding number and observed screen
    detail.\]
-   **What changed:** \[Describe the new or revised need/risk.\]
-   **Why the change is justified:** \[Connect the finding to the
    persona's task.\]
-   **Updated persona statement:** \[Write the revised statement.\]

### Update format

> The persona now includes a need to verify order details before
> submission, because Finding 5 showed \[observed issue\]. This matters
> because an incorrect quantity or total could affect the replenishment
> task.

If the audit reveals no new need or risk, write:

> No persona update was made. The audit did not provide sufficient new
> evidence to change the task-related needs or risks identified in
> Homework 2.

------------------------------------------------------------------------

# 7. Three usability and accessibility risks in StockPilot

These risks relate to the main StockPilot task: identify a product at
risk, understand the recommendation and create a purchase order. They
are design risks to prevent and test in the prototype.

## Risk 1 -- Recommendation is not understandable

-   **Risk:** The manager sees a suggested order quantity but cannot
    understand why that quantity is recommended.
-   **Possible consequence:** The user may distrust the recommendation
    or order an unsuitable quantity.
-   **Preventive design direction:** Show the inputs and explanation,
    including current stock, expected demand, safety stock, supplier
    lead time and the reason the product is flagged.
-   **Relevant screen:** Smart Recommendation.
-   **How to test:** Ask a participant to explain why the product needs
    replenishment and how the suggested quantity was determined.

## Risk 2 -- Status relies on colour alone

-   **Risk:** Healthy, low and critical stock statuses are distinguished
    only by colour.
-   **Possible consequence:** Some users may not be able to identify the
    stock status.
-   **Preventive design direction:** Pair colours with text labels and,
    where useful, icons. Check text and control contrast and do not use
    colour as the only way to communicate meaning.
-   **Relevant screens:** Inventory and Product Details.
-   **How to test:** Inspect the screens in greyscale or with a
    colour-vision deficiency checker, and check that labels still
    communicate the status.

## Risk 3 -- Purchase-order errors or unclear confirmation

-   **Risk:** The user enters an incorrect quantity or cost, or cannot
    tell whether the order was successfully created.
-   **Possible consequence:** An incorrect replenishment order or
    uncertainty about whether the task is complete.
-   **Preventive design direction:** Use clear labels and units,
    validate inputs, show an itemized total before submission, and
    display a success message with the purchase-order reference.
-   **Relevant screens:** Purchase Order and Purchase Order Created.
-   **How to test:** Ask a participant to create an order in the
    prototype and check whether they can verify the quantity, total and
    completion status.
