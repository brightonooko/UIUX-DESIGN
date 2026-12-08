# Homework 4 -- Problem Definition and Opportunity Search

## Student information

-   **Name:** Brighton Onyango Ooko
-   **Neptun ID:** J2ADF0
-   **Project:** StockPilot -- Intelligent Inventory Management
-   **Tagline:** "Don't just track inventory. Predict it."
-   **FigJam / Figma board:** [FigJam board link]

------------------------------------------------------------------------

# 1. One-page project brief

## Project

**StockPilot -- Intelligent Inventory Management**

StockPilot is an inventory-management platform designed to help
businesses monitor stock, identify replenishment risks and make accurate
stock decisions.

## Problem

The project covers inventory management, including stock tracking, order
management, supplier coordination and inventory optimization.

Store managers need to bring current stock, expected demand and supplier
delivery time together when deciding whether a product needs
replenishment and how much to order.

The project focuses on this specific decision rather than attempting to
solve every inventory-management problem at once.

## Target user

**Primary user:** Store manager responsible for reviewing product stock
and deciding whether replenishment is needed.

Other stakeholders in the product context include warehouse workers,
business owners, suppliers and accountants.

## Primary task

A store manager reviews one product's stock situation, determines
whether it may run out before the next delivery, and decides whether and
how much to reorder.

**Task boundary:** Start when the manager selects or searches for a
product to review. End when the manager has made a replenishment
decision and, if needed, prepared or created a purchase order.

## Organizational goal

Support inventory optimization and stock/order management by reducing
avoidable stockouts while preventing unnecessary over-ordering and
excess inventory holding costs.

## Constraints

-   The decision depends on reliable current stock information (with
    clear update timestamps and visibility into stock already on order,
    per Homework 2 `P1`–`P3`).
-   Demand estimates, supplier pack sizes, and supplier lead times can
    vary by supplier and season.
-   Safety-stock, target-level, and purchase-approval rules differ by
    product or business.
-   The interface must make its recommendation understandable rather
    than presenting an unexplained number.

## Success criterion

**Usability success criterion:** In a usability test, a store manager can
review a product and correctly explain whether it needs replenishment and
why, then identify the suggested order quantity, within two minutes and
without facilitator help.

Measure: - Whether the participant completes the task. - Time taken. -
Whether the participant correctly identifies the stock risk. - Whether
the participant can explain the recommendation using the information
shown.

**Product outcome metric:** Measure stockout frequency and excess stock
or inventory holding cost against baseline levels.

## Exclusions

The primary replenishment flow excludes: - Full accounting or financial
reporting. - Complete supplier relationship management beyond order
details. - Warehouse workforce scheduling. - Multi-location transfer
optimization. - Barcode hardware integration or stock receiving. -
Automatic purchasing without manager review.

These capabilities sit outside the single replenishment decision flow
defined here.

------------------------------------------------------------------------

# 2. Stakeholder table

  --------------------------------------------------------------------------
  Stakeholder       Relationship to   Need or concern      Involvement
                    the task                               
  ----------------- ----------------- -------------------- -----------------
  **Store manager** Primary user;     Understand stock     Interview,
                    reviews stock and risk and make a      observe and
                    decides whether   suitable             usability-test
                    to reorder        replenishment        
                                      decision             

  **Warehouse       Handles physical  Accurate stock       Interview or
  worker**          stock and may     records and clear    consult about
                    update stock      receiving/movement   stock updates
                    quantities        information          

  **Business        Responsible for   Product availability Confirm
  owner**           business          without unnecessary  organizational
                    performance and   stock investment     goals and success
                    inventory costs                        measures

  **Supplier**      Provides products Clear purchase       Validate supplier
                    and delivery      orders and realistic lead-time and
                    information       delivery             order information
                                      expectations         

  **Accountant**    Uses inventory    Accurate quantities, Consult about
                    and purchase      costs and traceable  later integration
                    information for   orders               and records
                    financial records                      

  **StockPilot      Defines and tests Usable,              Synthesize
  product/design    the solution      understandable and   evidence,
  team**                              feasible workflow    prototype and
                                                           test
  --------------------------------------------------------------------------

------------------------------------------------------------------------

# 3. User story for the main task

> **As a store manager, I want to review a product's current stock,
> expected demand and supplier delivery time together, so that I can
> decide whether to reorder and choose an appropriate quantity before
> the product runs out.**

**Acceptance criteria:** 1. The manager can find and identify the
correct product. 2. The manager can review current stock and the
relevant replenishment information. 3. The interface makes the reason for
a stock-risk warning understandable. 4. The manager can identify the
suggested order quantity and review it before creating an order. 5. The
manager receives clear feedback after the order is created.

------------------------------------------------------------------------

# 4. Problem statement

> **The problem of the store manager is that they lack a clear way to
> assess whether a product's current stock will last until the next
> supplier delivery, because of which they make late or unsuitable
> replenishment decisions and products run out or become over-ordered.**

------------------------------------------------------------------------

# 5. How Might We questions

The questions are focused on the decision-making task and do not
prescribe a particular interface or feature.

1.  **HMW help store managers understand whether a product has enough
    stock to cover demand until the next delivery?**
2.  **HMW help store managers decide when a product needs
    replenishment?**
3.  **HMW help store managers choose an appropriate order quantity when
    demand and delivery times may vary?**
4.  **HMW help store managers understand the information behind a
    replenishment recommendation?**

------------------------------------------------------------------------

# 6. Solution ideas

The ideas below directly address the HMW questions for the
replenishment decision flow.

  -------------------------------------------------------------------------------------
  No.            Related HMW    Solution idea    Short description Implementation
                                                                   status
  -------------- -------------- ---------------- ----------------- --------------------
  1              HMW 1          Stock coverage   Show how long the Core replenishment
                                indicator        current stock is  flow
                                                 expected to last  
                                                 using demand      
                                                 information.      

  2              HMW 1          Product risk     Show products     In StockPilot design
                                list             that need         (Inventory list)
                                                 attention,        
                                                 ordered by        
                                                 urgency.          

  3              HMW 1          Stock timeline   Present current   Future enhancement
                                                 stock, expected   
                                                 demand and        
                                                 estimated         
                                                 delivery on one   
                                                 timeline.         

  4              HMW 2          Reorder-point    Flag a product    Core replenishment
                                alert            when available    flow
                                                 stock falls below 
                                                 its reorder       
                                                 point.            

  5              HMW 2          Replenishment    Guide the manager Supporting helper
                                checklist        through checking  
                                                 stock, demand,    
                                                 safety stock and  
                                                 lead time.        

  6              HMW 3          Suggested order  Calculate a       In StockPilot design
                                quantity         proposed quantity (Smart
                                                 using demand,     Recommendation)
                                                 safety-stock and  
                                                 target-stock      
                                                 rules.            

  7              HMW 3          Editable order   Let the manager   Core replenishment
                                quantity         adjust the        flow
                                                 suggested         
                                                 quantity before   
                                                 preparing the     
                                                 purchase order.   

  8              HMW 4          Recommendation   Show why the      In StockPilot design
                                explanation      product is at     (Smart
                                                 risk and which    Recommendation)
                                                 inputs            
                                                 contributed to    
                                                 the               
                                                 recommendation.   

  9              HMW 4          Data freshness   Show when stock   Supporting indicator
                                indicator        and demand        
                                                 information was   
                                                 last updated.     

  10             HMW 3 and 4    Scenario         Let the manager   Future enhancement
                                comparison       compare order     
                                                 quantities or     
                                                 delivery          
                                                 scenarios before  
                                                 deciding.         
  -------------------------------------------------------------------------------------

------------------------------------------------------------------------

# 7. 2×2 prioritization matrix

## Axes

-   **Impact:** How much the idea could help the primary user complete
    the replenishment decision and reduce the defined task difficulty.
-   **Feasibility:** How practical it is to design, prototype and
    potentially implement, considering data, complexity and
    dependencies.

The placements below evaluate each idea's impact on the replenishment
decision and implementation feasibility.

  -----------------------------------------------------------------------
                          **Higher feasibility**  **Lower feasibility**
  ----------------------- ----------------------- -----------------------
  **Higher impact**       **Prioritize for the    **Explore later:** (3)
                          next prototype:** (1)   Stock timeline; (10)
                          Stock coverage          Scenario comparison.
                          indicator; (2)          
                          Reorder-point alert;    
                          (6) Suggested order     
                          quantity; (8)           
                          Recommendation          
                          explanation.            

  **Lower impact**        **Consider if time      **Defer:** (2) Separate
                          allows:** (5)           risk-list view if it
                          Replenishment           duplicates the
                          checklist; (7) Editable Inventory list or adds
                          order quantity; (9)     little to the single
                          Data freshness          product decision.
                          indicator.              
  -----------------------------------------------------------------------

### Why these placements?

-   The stock coverage indicator, reorder-point alert, suggested
    quantity and explanation directly support the central decision
    identified in Homework 2 (`P1`–`P3`) and are prioritized in the
    design flow.
-   A stock timeline and scenario comparison provide additional
    analytical detail, with higher data and interaction complexity.
-   A checklist, editable quantity (`Note 5`, `Note 8`) and data
    freshness indicator (`Note 1`, `Note 7`) directly address user trust
    in system counts and pack-size adjustments.
-   A separate risk-list view would duplicate the Inventory list and is
    therefore consolidated into one searchable Inventory view.

------------------------------------------------------------------------

# 8. Chosen solution direction

## Focus to take forward

**An explainable replenishment decision flow for one product: show stock
coverage and risk, explain why replenishment is needed, suggest an order
quantity, and let the manager review the purchase order.**

The direction follows the central task rather than expanding into a
complete inventory-management platform.

### Why this direction?

1.  **It matches the defined task.** The manager needs to decide whether
    to replenish a product and what quantity to order.
2.  **It combines the key decision information.** Current stock,
    expected demand, safety stock and supplier lead time can be
    considered together.
3.  **It supports user understanding.** An explanation helps the manager
    review the recommendation rather than blindly accepting a number.
4.  **It keeps the workflow testable end-to-end.** The sequence runs
    across the StockPilot screens: Inventory → Product Details → Reorder
    Recommendation → Purchase Order → Purchase Order Created.
5.  **It keeps the scope focused.** All unrelated accounting, supplier
    CRM, multi-location, and stock-receiving features remain outside
    this replenishment decision flow.

**Selection status:** Chosen solution direction for StockPilot's core
replenishment workflow.

------------------------------------------------------------------------

# 9. Source traceability and research evidence

Use consistent tags on the FigJam board to trace each design decision to
its source.

  -----------------------------------------------------------------------
  Label                   Meaning                 Examples in this
                                                  project
  ----------------------- ----------------------- -----------------------
  **\[BRIEF\]**           Requirements from the   Inventory tracking,
                          StockPilot project      order management,
                          brief                   supplier coordination
                                                  and inventory
                                                  optimization.

  **\[DESIGN\]**          Features implemented in Inventory list alerts,
                          the StockPilot Figma    product details, reorder
                          screens                 recommendation,
                                                  suggested quantity and
                                                  purchase-order flow.

  **\[RESEARCH\]**        Evidence from Homework  Participant quotes,
                          2 interviews and        observed behaviors and
                          observations            pain points.

  **\[PRIORITY\]**        Impact and feasibility  2×2 matrix placements
                          rationale               for solution selection.
  -----------------------------------------------------------------------

## Research evidence from Homework 2

Participant evidence collected from the three semi-structured interviews
(`14 October 2026`, `26 October 2026`, `9 November 2026`):

  -------------------------------------------------------------------------------------
  Evidence ID    Quote or observation     Participant code    Interpretation      Related
                                                                                  problem / HMW
  -------------- ------------------------ ------------------- ------------------- --------------
  E1 (`Note 1`,  “I look at the shelf,    P1, P2              System counts and   HMW 1 / HMW 4
  `Note 7`)      then the back room. The                      low-stock alerts    
                 number in the till                           act as cues, but    
                 helps, but I check it                        confidence requires 
                 before I order.” / “The                      clear stock         
                 low-stock list tells me                      freshness and       
                 where to look. I still                       physical/location   
                 check the shelf before I                     context.            
                 send the order.”                                                 

  E2 (`Note 4`,  “If it will not arrive   P1, P3              Reorder timing and  HMW 1 / HMW 2 /
  `Note 13`)     before we run out, I ask                     order quantity      HMW 3
                 the owner if we should                       depend on combining 
                 find another option.” /                      lead time, open     
                 “I need to know what is                      orders in transit,  
                 already on its way                           and approval        
                 before I ask the buyer                       boundaries.         
                 for more.”                                                       

  E3 (`Note 8`,  Adjusts order toward a   P2, P3              Managers need       HMW 3 / HMW 4
  `Note 10`,     target level using case                      editable quantities 
  `Note 16`)     pack and recent demand;                      and clear delivery  
                 verifies short shipments                     / PO confirmation   
                 and updates allocations                      details when        
                 if delivery slips.                           shipments vary.     
  -------------------------------------------------------------------------------------
