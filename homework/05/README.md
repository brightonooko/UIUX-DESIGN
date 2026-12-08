# Homework 5 -- Information Architecture and User Flow

## Student information

-   **Name:** Brighton Onyango Ooko
-   **Neptun ID:** J2ADF0
-   **Project:** StockPilot -- Intelligent Inventory Management
-   **Chosen solution direction:** An explainable replenishment decision
    flow
-   **FigJam / Figma board:** [FigJam board link]

------------------------------------------------------------------------

# 1. Scope and main user task

## Primary user

**Store manager** who is responsible for reviewing product stock and
deciding whether replenishment is needed.

## Main task

> I need to check whether a specific product has enough stock to last
> until the next supplier delivery, understand whether I should reorder
> it, and decide what quantity to order.

The task starts with the user's goal of checking a product's stock risk
and deciding whether to reorder.

## Scope boundary

Included: - Finding and identifying a product. - Reviewing current stock
and relevant replenishment information. - Understanding a stock-risk
warning and its explanation. - Reviewing a suggested order quantity. -
Preparing and confirming a purchase order.

------------------------------------------------------------------------

# 2. Content inventory

The content inventory lists the information and functions required to
complete the main task, ordered by importance.

  -----------------------------------------------------------------------
  Priority          Information or    Why it is needed  Where it appears
                    function                            
  ----------------- ----------------- ----------------- -----------------
  **1 --            Product name and  Confirms that the Product
  Essential**       SKU               manager is        search/results
                                      reviewing the     and Product
                                      correct item.     Details

  **1 --            Current available Establishes how   Product Details
  Essential**       stock             many units are    
                                      available now.    

  **1 --            Expected demand   Helps estimate    Reorder
  Essential**       during supplier   whether current   Recommendation
                    lead time         stock will last   
                                      until delivery.   

  **1 --            Supplier lead     Establishes how   Product Details /
  Essential**       time / expected   long the manager  Reorder
                    delivery          must cover        Recommendation
                                      demand.           

  **1 --            Safety stock or   Shows the stock   Reorder
  Essential**       reorder threshold buffer or         Recommendation
                                      business rule     
                                      used in the       
                                      decision.         

  **1 --            Risk status and   Explains why the  Product Details /
  Essential**       explanation       product may need  Reorder
                                      attention.        Recommendation

  **1 --            Suggested order   Helps the manager Reorder
  Essential**       quantity and      decide how much   Recommendation
                    calculation       to order and      
                    explanation       assess the        
                                      recommendation.   

  **1 --            Supplier name     Identifies the    Purchase Order
  Essential**                         supplier for the  
                                      purchase order.   

  **1 --            Order quantity,   Allows the        Purchase Order
  Essential**       unit cost and     manager to review 
                    total             the order before  
                                      submitting it.    

  **1 --            Expected delivery Allows the        Purchase Order
  Essential**       date              manager to review 
                                      the planned       
                                      delivery          
                                      information.      

  **1 --            Save/create       Completes the     Purchase Order /
  Essential**       action and        task and confirms Purchase Order
                    success           that the order    Created
                    confirmation      was created.      

  **2 --            Stock location    Helps distinguish Product Details
  Supporting**                        stock held in     
                                      different         
                                      locations, when   
                                      relevant to the   
                                      item.             

  **2 --            Last updated time Helps the manager Product Details /
  Supporting**      for stock data    judge whether the Reorder
                                      information is    Recommendation
                                      current.          

  **2 --            Ability to adjust Allows the        Reorder
  Supporting**      suggested         manager to use    Recommendation /
                    quantity          their judgement   Purchase Order
                                      before creating   
                                      the order.        

  **2 --            Clear validation  Helps the manager Purchase Order
  Supporting**      and error         correct missing   
                    messages          or invalid order  
                                      information.      

  **2 --            Open orders /     Prevents          Product Details /
  Supporting**      inbound stock     duplicate orders  Reorder
                    and pack size     when stock is on  Recommendation
                                      the way (Homework 
                                      2 `Note 8`,       
                                      `Note 13`).       
  -----------------------------------------------------------------------

**Data note:** The recommendation is displayed when the required inputs
are available and current. If demand, stock or lead-time data is
missing or outdated, the interface explicitly states which input needs
updating before presenting a recommendation.

------------------------------------------------------------------------

# 3. Label comprehension test

## Purpose

Check whether people understand the names used for the main StockPilot
screens, actions and information. The aim is to use language that
matches how users describe their task, not only internal product
terminology.

## Method

**Method:** Short label comprehension test.

**Participants:** At least three people. Prefer people who have
experience with store management, retail inventory, warehouse stock or
replenishment. If participants do not have this experience, record that
limitation.

**Time:** Approximately 5--10 minutes per participant.

**Procedure:** 1. Show each label without explaining it. 2. Ask the
participant what they expect to find or do when selecting it. 3. Ask
them to explain the label in their own words. 4. Record their response
as closely as possible. 5. Ask whether they would use a different name.
6. Do not lead them toward the intended answer.

## Labels to test

  -----------------------------------------------------------------------
  Current label           What the participant    Neutral test question
                          should understand       
  ----------------------- ----------------------- -----------------------
  Inventory               Products and their      "What information would
                          stock quantities        you look for under
                                                  'Inventory'?"

  Product Details         Information about one   "What do you expect
                          selected product        this screen to show?"

  Smart Recommendation    Explanation of stock    "What do you think you
                          risk and suggested      can do or learn here?"
                          replenishment action    

  Purchase Order          Review and creation of  "What do you expect to
                          an order sent to a      happen under 'Purchase
                          supplier                Order'?"

  Purchase Order Created  Confirmation that an    "What would this screen
                          order has been created  tell you?"

  Stockout Risk           Possibility that a      "What does 'Stockout
                          product will run out of Risk' mean to you?"
                          stock                   

  Expected Demand         Estimated quantity      "How would you explain
                          customers may need      'Expected Demand'?"
                          during a period         

  Safety Stock            Extra stock kept as a   "What do you think
                          buffer                  'Safety Stock' means?"
  -----------------------------------------------------------------------

## Participant results

Complete this table after testing three or more people. Use anonymous
participant codes, not names.

  ----------------------------------------------------------------------------------
  Label            Participant P1:  Participant P2:  Participant P3:  Confusion or
                   interpretation   interpretation   interpretation   alternative
                                                                      wording
  ---------------- ---------------- ---------------- ---------------- --------------
  Inventory        \[Add response\] \[Add response\] \[Add response\] \[Add result\]

  Product Details  \[Add response\] \[Add response\] \[Add response\] \[Add result\]

  Smart            \[Add response\] \[Add response\] \[Add response\] \[Add result\]
  Recommendation                                                      

  Purchase Order   \[Add response\] \[Add response\] \[Add response\] \[Add result\]

  Purchase Order   \[Add response\] \[Add response\] \[Add response\] \[Add result\]
  Created                                                             

  Stockout Risk    \[Add response\] \[Add response\] \[Add response\] \[Add result\]

  Expected Demand  \[Add response\] \[Add response\] \[Add response\] \[Add result\]

  Safety Stock     \[Add response\] \[Add response\] \[Add response\] \[Add result\]
  ----------------------------------------------------------------------------------

## Lessons learned

Complete after the test:

-   **Labels understood by most participants:** \[Add labels and
    evidence.\]
-   **Labels that caused confusion:** \[Add labels and what participants
    misunderstood.\]
-   **Words participants naturally used:** \[Add exact words or short
    anonymized paraphrases.\]
-   **Changes made to the labels:** \[List old label → new label.\]
-   **Remaining questions:** \[Add anything that needs another test.\]

### Label candidates to evaluate

  -----------------------------------------------------------------------
  Current label           Alternative to test     Reason
  ----------------------- ----------------------- -----------------------
  Smart Recommendation    Reorder Recommendation  More directly describes
                                                  the task outcome.

  Stockout Risk           Risk of Running Out     Uses more everyday
                                                  language.

  Expected Demand         Expected Sales /        Choose based on the
                          Expected Usage          type of business and
                                                  how participants
                                                  describe demand.

  Safety Stock            Buffer Stock            May be easier to
                                                  understand, but test it
                                                  with participants.

  Purchase Order Created  Order Created           Shorter confirmation
                                                  wording.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 4. Sitemap

The sitemap shows the hierarchy and relationships of the screens that
support the replenishment task.

``` text
StockPilot
└── Inventory / Product Search
    └── Product Details
        └── Reorder Recommendation
            └── Purchase Order
                └── Purchase Order Created
```

## Relationships and navigation

-   The manager enters directly through Inventory / Product Search to
    locate the target item.
-   Selecting a product opens Product Details.
-   Product Details provides access to the Reorder Recommendation.
-   The recommendation leads to the Purchase Order review.
-   Submitting a valid purchase order leads to the Purchase Order
    Created confirmation.
-   The manager can return to Product Details or Reorder Recommendation
    before submitting to review or adjust details.

------------------------------------------------------------------------

# 5. Main screens and supported functions

  --------------------------------------------------------------------------
  Screen             Purpose           Main information  Main functions
  ------------------ ----------------- ----------------- -------------------
  **1. Inventory     Help the manager  Product name,     Search, filter if
  list / Product     find the product  SKU, stock        needed, select a
  search**           they need to      quantity, status. product.
                     review.                             

  **2. Product       Let the manager   Product name,     Review product,
  Details**          verify the        SKU, current      open replenishment
                     selected product  stock, stock      recommendation.
                     and understand    location,         
                     its current       supplier and      
                     stock.            relevant stock    
                                       information.      

  **3. Reorder       Explain whether   Risk status,      Review explanation,
  Recommendation**   replenishment is  expected demand,  adjust or accept
                     needed and what   lead time, safety proposed quantity,
                     quantity is       stock, reorder    continue to
                     suggested.        threshold,        purchase order.
                                       suggested         
                                       quantity, data    
                                       freshness.        

  **4. Purchase      Let the manager   Supplier,         Edit permitted
  Order**            check order       product,          fields, validate
                     details before    quantity, unit    details, create
                     creating the      cost, total and   order, go back.
                     order.            expected          
                                       delivery.         

  **5. Purchase      Confirm that the  Order reference,  Review confirmation
  Order Created**    action succeeded. supplier,         and return to the
                                       product,          relevant
                                       quantity, total   inventory/product
                                       and expected      context.
                                       delivery.         
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 6. User flow -- main replenishment task

## User goal

> "I want to know whether this product will run out before the next
> delivery and decide how much to reorder."

The flow begins with this goal.

``` mermaid
flowchart TD
    A([Goal: Check whether a product needs replenishment])
    B[Search for or select the product]
    C[Review product identity and current stock]
    D{Is the correct product selected?}
    E[Select the correct product]
    F[Review stock risk and replenishment information]
    G{Is the required data available and current?}
    H[Show missing or outdated data message]
    I[Check whether replenishment is recommended]
    J{Is replenishment needed?}
    K[No order needed: show reason and return to product]
    L[Review suggested order quantity and explanation]
    M{Does the manager accept the quantity?}
    N[Adjust quantity]
    O[Review supplier and purchase-order details]
    P{Are order details valid?}
    Q[Show validation errors and allow correction]
    R[Create purchase order]
    S([Show order-created confirmation])

    A --> B --> C --> D
    D -- No --> E --> C
    D -- Yes --> F --> G
    G -- No --> H --> F
    G -- Yes --> I --> J
    J -- No --> K
    J -- Yes --> L --> M
    M -- No --> N --> O
    M -- Yes --> O
    O --> P
    P -- No --> Q --> O
    P -- Yes --> R --> S
```

## Main path

1.  The manager wants to check a product's replenishment situation.
2.  The manager searches for or selects the product.
3.  The manager checks the product name, SKU and current stock.
4.  The manager reviews the risk information and the data used in the
    recommendation.
5.  If replenishment is needed, the manager reviews the suggested
    quantity and its explanation.
6.  The manager accepts or adjusts the quantity.
7.  The manager checks supplier, cost, total and delivery information.
8.  The manager creates the purchase order.
9.  StockPilot confirms that the order was created.

## Decision points

-   **Correct product?** Prevents acting on the wrong item.
-   **Required data available and current?** Prevents an unsupported
    recommendation.
-   **Replenishment needed?** Avoids creating an unnecessary order.
-   **Suggested quantity acceptable?** Keeps the manager in control.
-   **Order details valid?** Prevents submission with missing or invalid
    information.

## Exceptional states and recovery paths

These states cover edge cases and recovery paths within the
replenishment workflow.

### Exception 1 -- Product not found

-   **Trigger:** Search returns no matching product.
-   **Risk:** The manager cannot find the correct item or may select a
    similar product.
-   **System response:** Show a clear "No products found" message,
    preserve the search term and offer a way to edit the search.
-   **Recovery:** Correct the search term or return to the product list.
-   **Do not:** Show an empty screen without explaining what happened.

### Exception 2 -- Stock or demand data missing / outdated

-   **Trigger:** Current stock, demand information or supplier lead time
    is unavailable or has not been updated recently.
-   **Risk:** A recommendation may be inaccurate or misleading.
-   **System response:** Identify which information is missing or
    outdated, show the last update time where available, and explain
    that a reliable recommendation cannot be made yet.
-   **Recovery:** Refresh or update the information, or allow the
    manager to continue with a clearly marked manual decision if the
    business process permits it.
-   **Do not:** Present a confident stockout prediction or suggested
    quantity based on incomplete data.

### Exception 3 -- Replenishment is not needed

-   **Trigger:** Available stock is sufficient for the expected demand
    and the configured stock buffer.
-   **Risk:** The manager may create an unnecessary purchase order.
-   **System response:** Show a clear "No reorder needed" status and
    briefly explain why.
-   **Recovery:** Return to product details or review another product.
-   **Do not:** Force the user into the purchase-order flow.

### Exception 4 -- Invalid purchase-order details

-   **Trigger:** Quantity is missing, invalid or zero, or required
    supplier/order information is incomplete.
-   **Risk:** An incorrect or incomplete order may be created.
-   **System response:** Identify the specific field that needs
    correction and explain what is expected.
-   **Recovery:** Correct the field and review the order again.
-   **Do not:** Clear all entered information or show only a generic
    error.

### Exception 5 -- Order creation fails

-   **Trigger:** The order cannot be saved because of a system or
    connection error.
-   **Risk:** The manager may not know whether the order was created and
    may submit duplicates.
-   **System response:** Explain that the order could not be confirmed,
    preserve the entered details and provide a safe retry or
    status-check action.
-   **Recovery:** Retry after checking the order status.
-   **Do not:** Show a success confirmation unless creation is
    confirmed.

------------------------------------------------------------------------

# 7. Screens to wireframe in Homework 6

The Homework 6 wireframes should focus on the screens that directly
support the main task.

  -----------------------------------------------------------------------
  Priority                Screen to wireframe     Why it is needed
  ----------------------- ----------------------- -----------------------
  **1**                   Inventory list /        The user needs to find
                          Product search          the correct product.

  **2**                   Product Details         The user needs to
                                                  verify product identity
                                                  and current stock.

  **3**                   Reorder Recommendation  This is the key
                                                  decision screen: it
                                                  must explain risk,
                                                  inputs and suggested
                                                  quantity.

  **4**                   Purchase Order          The user needs to
                                                  review and correct the
                                                  order before
                                                  submission.

  **5**                   Purchase Order Created  The user needs clear
                                                  confirmation and order
                                                  details.
  -----------------------------------------------------------------------

**Most important wireframe:** Reorder Recommendation. It is the central
screen where StockPilot must make the replenishment decision
understandable and keep the manager in control.
