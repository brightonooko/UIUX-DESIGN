# Homework 1 -- Finding an Idea and Exploring the Problem

## Student information

-   **Name:** Brighton Onyango Ooko
-   **Neptun ID:** J2ADF0
-   **Project:** StockPilot -- Intelligent Inventory Management

## FigJam board

-   **Shareable FigJam board link:** [Add FigJam board link here](ADD_YOUR_FIGJAM_LINK_HERE)

------------------------------------------------------------------------

## 1. Project idea

**StockPilot -- Intelligent Inventory Management**

StockPilot is an intelligent digital inventory management platform
designed to help store managers monitor product stock, identify products
at risk of running out, and make clear replenishment decisions.

**First-pitch message:** Don't just track inventory. Predict it.

The project focuses on identifying a product that needs replenishment
and deciding what action to take. The Figma design covers the complete
replenishment workflow from stock monitoring and risk evaluation to
purchase-order creation.

## 2. The specific problem situation

### What is the problem?

When a store manager reviews product inventory, they need to work out
which products require replenishment and whether there is enough stock
to cover demand until a supplier delivers more. If stock levels, demand
and supplier lead-time information are not considered together, a
product may run out before replacement stock arrives.

This describes a specific inventory-review and replenishment task,
rather than the general topic of inventory management.

### Who does it affect?

**Primary user:** A store manager responsible for monitoring stock and
coordinating replenishment.

**Other affected stakeholders:** - Warehouse workers who receive, move
and record stock. - Business owners who want to manage inventory costs
and product availability. - Suppliers who receive and fulfil
replenishment orders. - Accountants who need accurate inventory records
and valuation.

### In what situation does it occur?

The situation occurs when a store manager checks inventory, notices that
a product has a low quantity or may not last until the next delivery,
and must decide whether to reorder it.

### User goal

The store manager wants to identify which product needs attention,
understand the reason, and decide how much to reorder before the product
becomes unavailable.

### Organization goal

The business wants to maintain product availability while avoiding
unnecessary excess stock and controlling inventory costs.

### Most important constraint

The quality of a replenishment decision depends on reliable and
up-to-date information, especially current stock, demand, safety stock
and supplier lead time. If these inputs are inaccurate or missing, the
recommendation may also be inaccurate.

## 3. One-sentence problem statement

> When a store manager reviews inventory and needs to replenish a
> product, they want to identify whether the product will remain
> available until the next delivery and how much to reorder, but they
> may not have a clear way to evaluate current stock, demand and
> supplier lead time together, which can lead to late replenishment
> decisions and products running out of stock.

### The five parts

  -----------------------------------------------------------------------
  Framework element                   StockPilot definition
  ----------------------------------- -----------------------------------
  User                                Store manager

  Situation                           Reviewing inventory and deciding
                                      whether to replenish a product

  Goal                                Identify replenishment needs and an
                                      appropriate order quantity

  Obstacle                            Current stock, demand and supplier
                                      lead-time information may be
                                      difficult to evaluate together

  Consequence                         Replenishment may happen too late
                                      and the product may run out of
                                      stock
  -----------------------------------------------------------------------

## 4. Verifiable success criterion

> In a short usability test, a store manager can find a product
> identified as at risk, explain why it needs attention, and identify
> the suggested reorder quantity within two minutes, without assistance.

### How to verify it

Give a participant a product scenario in StockPilot and observe whether
they can: 1. Find the product that needs attention. 2. Identify the
stockout or low-stock risk. 3. Find the reason for the recommendation.
4. Identify the suggested reorder quantity.

**Measure:** Task completion, time taken, and whether the participant
correctly explains the recommendation.

This criterion measures user behaviour and understanding rather than
whether the participant likes the visual design.

## 5. Assumption map

The claims below are labelled by their source to connect project scope,
domain logic, and research priorities.

  -----------------------------------------------------------------------
  Claim                   Source label            Why it matters
  ----------------------- ----------------------- -----------------------
  The product supports    Brief                   This is part of the
  stock tracking and                              core StockPilot
  inventory monitoring.                           product scope.

  Store managers need to  Brief                   The project brief
  monitor inventory                               defines the
  levels.                                         store-manager user
                                                  need.

  Supplier coordination   Brief                   These are core
  and replenishment are                           workflows in the
  part of the product.                            product scope.

  Current stock, demand,  Professional rule       These are key inputs to
  safety stock and                                a replenishment
  supplier lead time                              calculation.
  affect replenishment                            
  decisions.                                      

  Managers find it        Research focus          This is the central
  difficult to identify                           problem area examined
  stockout risks early.                           in user research.

  Showing the reason and  Design rationale        This explains how
  quantity behind a                               StockPilot supports
  recommendation helps                            manager decision-making.
  managers make                                   
  decisions.                                      

  A manager acts sooner   Design outcome          This is evaluated
  when a product at risk                          through usability
  is clearly highlighted.                         testing.
  -----------------------------------------------------------------------

### Primary research question

**How do store managers identify stockout risks early and decide how
much stock to reorder?**

**Why it matters:** This question anchors the core value of
StockPilot's recommendation workflow and guides how stock risk and
reorder quantities are explained in the interface.

**How to investigate it:** Interview a store manager or another person
responsible for inventory. Ask them to describe the last time a product
was running low, how they noticed it, and how they decided how much to
reorder.

## 6. Short visual first pitch

Use four connected sections on the FigJam board:

### 1. MONITOR

Review current stock levels and identify products that need attention.

### 2. PREDICT

Highlight products that may run out before replenishment arrives.

### 3. RECOMMEND

Show the replenishment reason and suggested order quantity.

### 4. ACT

Allow the manager to review and create a purchase order.

**StockPilot: Monitor → Predict → Recommend → Act**

**The essence of the idea:** StockPilot aims to help store managers turn
inventory information into clearer replenishment decisions.
