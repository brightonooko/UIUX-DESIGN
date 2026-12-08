# Homework 6 -- Low-Fidelity Wireframe

## Student information

-   **Name:** Brighton Onyango Ooko
-   **Neptun ID:** J2ADF0
-   **Project:** StockPilot -- Intelligent Inventory Management
-   **Chosen task:** Review a product's stock risk and decide whether
    and how much to reorder.
-   **Figma file:** [Figma link](https://www.figma.com/proto/lDc1fU58orANIpVBOfWMLX/StockPilot?node-id=0-1&t=6XRmiCoHswfCrAHm-1)

> **Purpose of this document:** Wireframe specification and annotation
> guide for the Figma file linked above, covering low-fidelity frames,
> Auto Layout rules, prototype connections, and mobile/desktop layouts.

------------------------------------------------------------------------

# 1. Scope and design goal

The wireframes build on Homework 5's sitemap and user flow. They cover
one task only:

> As a store manager, I want to check whether a product's current stock
> will last until the next supplier delivery, understand the
> replenishment recommendation, and decide how much to order.

The flow starts from the user's goal of reviewing a product's stock
situation and replenishment decision.

## Included screens

1.  Inventory / Product Search
2.  Product Details
3.  Reorder Recommendation -- main decision screen
4.  Purchase Order
5.  Purchase Order Created -- confirmation
6.  Empty state -- no product found
7.  Error state -- required data unavailable or outdated

The empty and error states are critical branches from the Homework 5
flow. They are designed as states of the relevant screens within this
focused task.

------------------------------------------------------------------------

# 2. Screen inventory and wireframe specifications

## Screen 1 -- Inventory / Product Search

**Frame name:** `01_Inventory_Search_Desktop`

**User purpose:** Find and select the product that needs a replenishment
review.

**Content hierarchy:** 1. Page title: Inventory 2. Search field: Search
by product name or SKU 3. Product list/table 4. Each row: product name,
SKU, current stock, stock status 5. Primary row action: View product

**Main action:** Select the correct product.

**Next:** Product Details.

**Annotations for Figma:** - Search should support product name and
SKU. - Make the product name and SKU easy to distinguish to reduce
wrong-item selection. - Use text status labels such as "Healthy", "Low"
or "Critical"; do not rely on color. - Keep filters secondary
to search. - If the list is long, use a scrollable list area so the
screen stays focused on locating the product.

**Suggested low-fidelity layout:**

``` text
+------------------------------------------------------+
| StockPilot                         User / Account    |
+------------------------------------------------------+
| Inventory                                            |
| [ Search product name or SKU________________ ]       |
|                                                      |
| Product              SKU       Stock    Status       |
|------------------------------------------------------|
| Wireless Headphones  WH-204    24       Critical     |
| Wireless Mouse       WM-102    148      Healthy      |
| USB-C Hub            UC-310    18       Low          |
| Keyboard             KB-402    86       Healthy      |
|                                                      |
| [Select product / View details]                      |
+------------------------------------------------------+
```

The products and stock quantities shown above match the StockPilot
product dataset used across the flow.

------------------------------------------------------------------------

## Screen 2 -- Product Details

**Frame name:** `02_Product_Details_Desktop`

**User purpose:** Confirm the selected product and understand its
current stock situation before reviewing the recommendation.

**Content hierarchy:** 1. Product name and SKU 2. Current stock quantity
3. Stock status / risk summary 4. Supplier and stock location 5.
Relevant stock information 6. Main action: Review Reorder Recommendation

**Main action:** Review the recommendation.

**Next:** Reorder Recommendation.

**Annotations for Figma:** - Keep product identity visible near the
top. - Current stock should be visually prominent in the hierarchy, but
do not use final color styling. - Show the source or last-updated time
for stock data if available. - Do not present an exact stockout
prediction unless the underlying demand and lead-time data support it. -
Secondary navigation such as back to Inventory should remain available.

**Suggested low-fidelity layout:**

``` text
+------------------------------------------------------+
| ← Inventory                                          |
+------------------------------------------------------+
| Product Details                                      |
|                                                      |
| Wireless Headphones                                  |
| SKU: WH-204                                          |
|                                                      |
| Current stock                                        |
| 24 units                                             |
| Stock status: Critical                               |
|                                                      |
| Supplier: TechSupply Ltd.                            |
| Location: Warehouse A                                |
|                                                      |
| [Review Reorder Recommendation]                      |
+------------------------------------------------------+
```

------------------------------------------------------------------------

## Screen 3 -- Reorder Recommendation (main decision screen)

**Frame name:** `03_Reorder_Recommendation_Desktop`

`<badge>`{=html} Main decision screen `</badge>`{=html}

**User purpose:** Understand whether replenishment is needed, why it is
needed and what quantity is suggested.

**Content hierarchy:** 1. Product identity and current stock 2. Clear
risk statement 3. Inputs used in the decision 4. Explanation of the
recommendation 5. Suggested order quantity 6. Main action: Continue to
Purchase Order 7. Secondary action: Go back / review product

**Main action:** Continue to Purchase Order with the proposed quantity.

**Decision point:** Does the manager accept the suggested quantity?

-   If yes, continue to Purchase Order.
-   If no, allow the manager to adjust the quantity before reviewing the
    order.

**Annotations for Figma:** - This is the central screen of the product
task. - Explain the recommendation in plain language; do not show only a
number. - Keep current stock, expected demand, supplier lead time and
safety stock visible together. - Distinguish the system's suggested
quantity from the manager's editable decision. - State when information
is missing or outdated. - Ensure calculation rules and displayed values
are internally consistent across every screen.

**Suggested low-fidelity layout:**

``` text
+------------------------------------------------------+
| ← Product Details                                    |
+------------------------------------------------------+
| Reorder Recommendation                               |
| Wireless Headphones · WH-204                         |
|                                                      |
| STOCK RISK                                           |
| Current stock: 24 units                              |
| [Risk explanation / reason]                          |
|                                                      |
| INFORMATION USED                                     |
| Expected demand: [value]                             |
| Supplier lead time: [value]                          |
| Safety stock: [value]                                |
| Last updated: [date/time]                            |
|                                                      |
| WHY REORDER?                                         |
| [Short explanation of the comparison and result]     |
|                                                      |
| SUGGESTED ORDER QUANTITY                             |
| [ - ]       [ 60 units ]       [ + ]                 |
| [Explanation of how this quantity is determined]     |
|                                                      |
| [Continue to Purchase Order]                         |
| [Back to Product Details]                            |
+------------------------------------------------------+
```

**Data consistency rule:** Use consistent product figures across every
screen: current stock 24 units, expected demand 38 units (over the
5-day supplier lead time), safety stock 20 units, and suggested order
quantity 60 units. Make sure the explanation, reorder threshold, and
suggested quantity match this demand period.

------------------------------------------------------------------------

## Screen 4 -- Purchase Order

**Frame name:** `04_Purchase_Order_Desktop`

**User purpose:** Review and confirm the supplier and order details
before creating the purchase order.

**Content hierarchy:** 1. Page title and selected supplier 2. Product
and SKU 3. Editable quantity 4. Unit cost and total 5. Expected delivery
6. Main action: Create Purchase Order 7. Secondary action: Back to
Recommendation

**Main action:** Create Purchase Order.

**Next:** Purchase Order Created if successful.

**Annotations for Figma:** - Clearly label units and currency. - Show
how the total is calculated. - Validate quantity and required
information. - Preserve entered values if validation fails. - Keep the
final create action distinct from the back action. - Do not show a
success state until order creation is confirmed.

**Suggested low-fidelity layout:**

``` text
+------------------------------------------------------+
| ← Reorder Recommendation                             |
+------------------------------------------------------+
| Purchase Order                                       |
|                                                      |
| Supplier                                             |
| [TechSupply Ltd.________________________]            |
|                                                      |
| Product: Wireless Headphones                         |
| SKU: WH-204                                          |
|                                                      |
| Quantity                                             |
| [ 60 units______________________________ ]           |
|                                                      |
| Unit cost                                            |
| [ €42___________________________________ ]           |
|                                                      |
| Total                                                |
| €2,520                                               |
|                                                      |
| Expected delivery                                    |
| [Select / review date___________________]            |
|                                                      |
| [Create Purchase Order]                              |
| [Back to Recommendation]                             |
+------------------------------------------------------+
```

**Cost consistency rule:** Use the same currency, unit cost, and total
consistently across the Purchase Order and confirmation screens: €42 per
unit × 60 units = €2,520.

------------------------------------------------------------------------

## Screen 5 -- Purchase Order Created (confirmation)

**Frame name:** `05_Purchase_Order_Confirmation_Desktop`

**User purpose:** Know that the purchase order was successfully created
and review its key details.

**Content hierarchy:** 1. Clear success heading 2. Purchase-order
reference 3. Supplier and product 4. Quantity and total 5. Expected
delivery 6. Main next action: Return to Inventory / Product

**Main action:** Return to Inventory or the product context.

**Annotations for Figma:** - Use a clear text confirmation, not only a
green color or icon. - Show the order reference so the manager can
identify the created order. - Repeat the key details to reduce
uncertainty. - The confirmation must only appear after successful
creation.

**Suggested low-fidelity layout:**

``` text
+------------------------------------------------------+
| Purchase Order                                       |
+------------------------------------------------------+
|                                                      |
| Purchase Order Created                               |
|                                                      |
| Order reference: PO #10484                           |
|                                                      |
| Supplier: TechSupply Ltd.                            |
| Product: Wireless Headphones                         |
| Quantity: 60 units                                   |
| Total: [confirmed total]                             |
| Expected delivery: [confirmed date]                 |
|                                                      |
| [Return to Inventory]                                |
| [View Product]                                       |
+------------------------------------------------------+
```

------------------------------------------------------------------------

# 3. Critical state wireframes

At least two critical states are required. These are based on risks
identified in Homework 5.

## Critical state A -- Empty search result

**Frame name:** `06_Empty_Search_State`

**Related screen:** Inventory / Product Search.

**Trigger:** The search term does not match any product.

**User risk:** The manager cannot find the correct product and may
assume the system has no inventory records.

**Required content:** - Heading: "No products found" - Explanation: "No
products match this name or SKU." - Keep the entered search term
visible. - Main recovery action: Clear search / Edit search. - Secondary
action: Return to full product list.

**Suggested layout:**

``` text
+------------------------------------------------------+
| Inventory                                            |
| [ Wireless Headphones_______________________ ]       |
|                                                      |
| No products found                                    |
| No products match this name or SKU.                  |
|                                                      |
| [Clear search]                                       |
| [Show all products]                                  |
+------------------------------------------------------+
```

**Annotation:** Do not use an empty blank table. Explain the result and
give the user a clear recovery action.

------------------------------------------------------------------------

## Critical state B -- Recommendation unavailable because data is missing or outdated

**Frame name:** `07_Data_Unavailable_Error_State`

**Related screen:** Reorder Recommendation.

**Trigger:** One or more required inputs (for example current stock,
demand or supplier lead time) are missing or outdated.

**User risk:** The manager may trust an inaccurate recommendation or
order an unsuitable quantity.

**Required content:** - Heading: "Recommendation unavailable" - Explain
which data is missing or outdated. - Show last-updated time if known. -
Main recovery action: Refresh / update data. - Secondary action: Return
to Product Details. - If the business process allows a manual decision,
make it clearly separate from the unavailable recommendation.

**Suggested layout:**

``` text
+------------------------------------------------------+
| Reorder Recommendation                               |
| Wireless Headphones · WH-204                         |
|                                                      |
| Recommendation unavailable                           |
|                                                      |
| Supplier lead-time information is missing or         |
| stock information is out of date.                    |
|                                                      |
| Last updated: [date/time, if known]                  |
|                                                      |
| [Refresh information]                                |
| [Back to Product Details]                            |
+------------------------------------------------------+
```

**Annotation:** Do not show a suggested quantity as reliable while
required data is unavailable. Preserve the user's place in the flow
after refresh.

------------------------------------------------------------------------

## Critical state C -- Purchase-order validation error

**Frame name:** `08_Purchase_Order_Validation_Error`

**Related screen:** Purchase Order.

**Trigger:** Quantity is blank, zero, invalid or required order
information is incomplete.

**User risk:** An incorrect or incomplete order could be submitted.

**Required behavior:** - Identify the field that needs correction. -
Explain the expected input. - Keep all other entered values. - Move
focus to or clearly identify the field needing correction. - Do not
clear the form.

**Suggested annotation:** "Quantity must be a positive number of units.
Keep the entered supplier and other order details while the manager
corrects this field."

------------------------------------------------------------------------

# 4. Mobile and larger-screen versions of the main decision screen

The assignment requires both a mobile and a larger-screen version of at
least the main screen. Create two separate frames that preserve the same
content and decision logic.

## Desktop / larger screen

**Frame name:** `03A_Reorder_Recommendation_Desktop`

**Layout logic:** - Use a wider content area. - Place the risk summary
and product identity near the top. - Use two columns where helpful: -
Left: current stock and input information. - Right: recommendation
explanation and suggested quantity. - Keep the primary action visible
after the decision content. - Avoid making the two columns compete
equally with the main decision.

**Desktop sketch:**

``` text
+------------------------------------------------------------------+
| StockPilot                                      User / Account   |
+------------------------------------------------------------------+
| ← Product Details                                                |
| Reorder Recommendation                                           |
| Wireless Headphones · WH-204                                     |
|                                                                  |
| +------------------------------+  +-----------------------------+ |
| | STOCK RISK                   |  | RECOMMENDATION              | |
| | Current stock: 24 units      |  | Suggested quantity          | |
| | Risk explanation             |  | [ - ] [ 60 ] [ + ]           | |
| |                              |  | Why this quantity?          | |
| +------------------------------+  +-----------------------------+ |
|                                                                  |
| INFORMATION USED                                                 |
| Expected demand | Lead time | Safety stock | Last updated        |
|                                                                  |
| [Continue to Purchase Order]                                     |
| [Back to Product Details]                                        |
+------------------------------------------------------------------+
```

## Mobile

**Frame name:** `03B_Reorder_Recommendation_Mobile`

**Layout logic:** - Use one vertical column. - Keep product identity and
current stock at the top. - Stack the risk explanation and input
information. - Put suggested quantity after its explanation. - Keep the
main action easy to reach without hiding essential information. - Avoid
horizontal tables and side-by-side columns. - Keep secondary navigation
visually less prominent.

**Mobile sketch:**

``` text
+------------------------------+
| ← Product Details            |
+------------------------------+
| Reorder Recommendation       |
| Wireless Headphones          |
| WH-204                       |
|                              |
| STOCK RISK                   |
| Current stock                |
| 24 units                     |
| [Risk explanation]           |
|                              |
| INFORMATION USED             |
| Expected demand: [value]     |
| Lead time: [value]           |
| Safety stock: [value]        |
| Last updated: [date/time]    |
|                              |
| SUGGESTED QUANTITY           |
| [ - ]     60     [ + ]       |
| [Why this quantity?]         |
|                              |
| [Continue to Purchase Order] |
| [Back]                       |
+------------------------------+
```

**Responsive behavior annotation:** The mobile version changes the
layout, not the information hierarchy or decision logic. The manager
must still be able to understand the risk and recommendation before
continuing.

------------------------------------------------------------------------

# 5. Connections between screens

Connect the Figma frames with arrows and label the interactions.

``` text
User goal:
Check whether a product needs replenishment
             |
             v
01 Inventory / Product Search
             |
             | Select product
             v
02 Product Details
             |
             | Review recommendation
             v
03 Reorder Recommendation
             |
             | Accept / adjust quantity
             v
04 Purchase Order
             |
             | Create order successfully
             v
05 Purchase Order Created
```

## Exceptional connections

-   `01 Inventory / Product Search` → `06 Empty Search State` when no
    product matches.
-   `03 Reorder Recommendation` → `07 Data Unavailable Error State` when
    required information is missing or outdated.
-   `04 Purchase Order` → `08 Purchase Order Validation Error` when
    order details are invalid.
-   From each critical state, show a clear recovery arrow back to the
    relevant screen.

## Figma prototype interaction labels

Use simple prototype interactions: - Select product → Navigate to
Product Details. - Review recommendation → Navigate to Reorder
Recommendation. - Continue to Purchase Order → Navigate to Purchase
Order. - Create Purchase Order → Navigate to Purchase Order Created. -
No search match → Show Empty Search State. - Required data unavailable →
Show Data Unavailable State. - Invalid quantity → Show Purchase Order
Validation Error.

------------------------------------------------------------------------

# 6. Layout logic and content hierarchy

## Main layout principle

The layout follows the order in which the manager makes the decision:

1.  **Identify the product.**
2.  **Understand the current stock.**
3.  **Understand the risk and the data behind it.**
4.  **Review or adjust the suggested quantity.**
5.  **Review the purchase order.**
6.  **Receive confirmation.**

## Main action

The most important action on the Reorder Recommendation screen is:

**Continue to Purchase Order**

It should be visually distinct through placement, size and spacing, even
in a black-and-white wireframe. The suggested quantity should be visible
before the action.

## Secondary actions

-   Back to Product Details
-   Adjust quantity
-   Refresh information
-   Clear search

Secondary actions should not compete with the main action.

## Why this hierarchy?

The manager's primary goal is a replenishment decision, not exploring
every feature in an inventory platform. The most important information
is therefore product identity, current stock, stock risk, recommendation
reasoning and order quantity. Other information should be included only
when it supports that decision.

------------------------------------------------------------------------

# 7. Figma layer naming and Auto Layout plan

Use clear, consistent frame and layer names so the design can be
reviewed and updated easily.

## Suggested frame names

-   `01_Inventory_Search_Desktop`
-   `02_Product_Details_Desktop`
-   `03A_Reorder_Recommendation_Desktop`
-   `03B_Reorder_Recommendation_Mobile`
-   `04_Purchase_Order_Desktop`
-   `05_Purchase_Order_Confirmation_Desktop`
-   `06_Empty_Search_State`
-   `07_Data_Unavailable_Error_State`
-   `08_Purchase_Order_Validation_Error`

## Suggested layer naming

Use names that describe purpose rather than generic defaults such as
"Frame 42" or "Rectangle 17".

Examples: - `Header` - `Page_Title` - `Product_Search_Field` -
`Product_List` - `Product_Row` - `Stock_Status_Label` -
`Current_Stock_Value` - `Risk_Summary` - `Recommendation_Inputs` -
`Recommendation_Explanation` - `Suggested_Quantity_Control` -
`Primary_Action` - `Secondary_Action` - `Validation_Message` -
`Success_Confirmation`

## Where to use Auto Layout

  -----------------------------------------------------------------------
  Component               Suggested Auto Layout   Reason
  ----------------------- ----------------------- -----------------------
  Page frame              Vertical                Keeps header, content
                                                  and actions in a
                                                  consistent order.

  Header                  Horizontal              Aligns product/service
                                                  name and account
                                                  controls.

  Search area             Horizontal or vertical  Keeps search input and
                          depending on viewport   related action
                                                  together; can stack on
                                                  mobile.

  Product row             Horizontal              Aligns product name,
                                                  SKU, stock and status.

  Information group       Vertical                Makes labels and values
                                                  easy to scan.

  Recommendation summary  Vertical                Preserves a clear
                                                  top-to-bottom reading
                                                  order.

  Quantity control        Horizontal              Groups decrement, value
                                                  and increment controls.

  Form fields             Vertical                Keeps labels, inputs
                                                  and validation messages
                                                  together.

  Button group            Horizontal on desktop,  Keeps primary and
                          vertical on mobile if   secondary actions
                          needed                  organized.

  Confirmation details    Vertical                Makes the order summary
                                                  easy to review.
  -----------------------------------------------------------------------

**Auto Layout annotation:** Use Auto Layout for repeated rows, form
fields, information groups and button groups so spacing and alignment
remain consistent when text or content changes. Use nested Auto Layout
for larger sections. Do not force every element into a single complex
layout if it makes the structure difficult to understand.

------------------------------------------------------------------------

# 8. Low-fidelity visual rules

The wireframes should remain low fidelity.

Use: - Black, white and neutral grey only. - Simple rectangles for
containers and input fields. - Text placeholders and basic labels. -
Simple lines and arrows for navigation. - Basic text hierarchy using
size and weight. - Consistent spacing and alignment.

Do not use: - Final brand colors. - Photos or product imagery. -
Decorative icons or illustrations. - Gradients, shadows or polished
visual effects. - Detailed charts or final visual styling.

The goal is to communicate structure, content priority, navigation and
behavior---not the final appearance.

------------------------------------------------------------------------

# 9. Annotations to add in Figma

Place short notes next to complex elements:

1.  **Recommendation logic:** "Show the inputs and explain why the
    product is at risk, keeping calculation rules and displayed values
    consistent."
2.  **Data freshness:** "If required information is missing or outdated,
    do not show a confident recommendation."
3.  **Quantity control:** "Manager can accept or adjust the suggested
    quantity before continuing."
4.  **Purchase-order validation:** "Show a field-specific error and
    preserve entered information."
5.  **Success state:** "Show this confirmation only after the order is
    successfully created."
6.  **Mobile behavior:** "Stack content vertically while keeping the
    same decision order."
7.  **Status accessibility:** "Use text labels as well as any future
    color treatment; do not communicate stock status through color
    alone."
