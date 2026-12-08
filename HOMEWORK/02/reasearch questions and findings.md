# StockPilot Simulated Research Pack

> **SIMULATED PRACTICE MATERIAL — NOT REAL USER RESEARCH.** The people, experiences, and responses below are fictional examples written to demonstrate how to organize research. No interviews or observations described here actually took place. Do not submit or describe this material as collected participant evidence. Replace it with real anonymized research before reporting findings.

## Research question

How does a person responsible for retail inventory notice that an item may run low, decide whether to reorder, and choose a quantity?

## Method this example is modeling

The examples model three short semi-structured interviews with people who have different inventory responsibilities. The examples below are paraphrased fictional responses, not direct quotes or transcripts.

## Fictional participant profiles

| Code | Fictional role and experience | Responsibility boundary |
|---|---|---|
| SIM-P1 | Manager of a small grocery shop; several years of stock and ordering experience | Checks stock and places supplier orders |
| SIM-P2 | Supervisor at a small electronics retailer; experience with product and SKU records | Reviews stock and recommends quantities; owner approves larger orders |
| SIM-P3 | Warehouse inventory clerk; experience receiving deliveries and recording stock movements | Updates physical stock records and alerts the manager; does not choose suppliers |

These profile differences are intentional practice examples. They do not describe actual people.

## interview response summaries

| Topic | SIM-P1 — fictional paraphrase | SIM-P2 — fictional paraphrase | SIM-P3 — fictional paraphrase |
|---|---|---|---|
| How stock is checked | Reviews the point-of-sale count each morning and physically checks fast-moving items | Exports SKU counts to a spreadsheet twice a week and checks urgent products between reviews | Records receipts, returns, and transfers; performs spot counts when a quantity looks wrong |
| How low stock is noticed | Looks at a reorder list and notices when a shelf count is lower than the system count | Uses a spreadsheet threshold, then checks recent sales before raising an alert | Usually hears about a low item from the manager or finds a mismatch during a count |
| How reorder timing is decided | Considers current quantity, recent sales, and how long the supplier normally takes | Considers on-hand stock, recent sales, and whether a supplier delivery is already scheduled | Passes the count and discrepancy to the manager; does not make the final reorder decision |
| How quantity is chosen | Uses expected sales until delivery plus a buffer, then adjusts based on shelf space | Starts from recent sales and the last order quantity; checks unusual promotions or seasonal demand | Checks the counted quantity and how much is already in transit before reporting the shortage |
| Supplier delays | A delayed delivery can require checking another supplier or reducing the expected order | Delivery dates can change, so the planned quantity may need review | Marks the receipt as incomplete when fewer units arrive than the order listed |
| Most effortful part | Matching the physical shelf count with the system count | Bringing stock, recent sales, and delivery information together | Keeping transfers and received quantities up to date so the manager sees the right count |
| Information or tool requested | A clear last-updated time and a visible amount already on order | A short explanation of which inputs changed the recommendation | A way to distinguish physical stock, recorded stock, and stock already in transit |

## Example note-taking format

| Note ID | Type | Example content | Source |
|---|---|---|---|
| USER1 | Simulated paraphrase | “The manager compares the point-of-sale count with a physical shelf check before deciding.” | Fictional scenario SIM-P1; not a quote |
| USER2 | Simulated observation | In the fictional scenario, the clerk reports a stock mismatch to the manager rather than placing an order. | Fictional scenario SIM-P3 |
| USER3 | Interpretation hypothesis | The interface may need to distinguish recorded stock from physically checked stock and stock already on order. | Derived from fictional examples; needs real research |

Do not put quotation marks around a real participant’s words unless you recorded the wording accurately. If you paraphrase, label it as a paraphrase.

## Simulated affinity groups

These are practice groupings based only on the fictional responses above. Rebuild the groups from real notes if you conduct interviews.

### Stock records need context

The fictional responses describe differences between recorded quantity, physical count, transfers, and stock already on order. A possible design question is whether StockPilot should show data freshness and stock source beside the quantity.

### Reorder decisions use several inputs

The fictional responses mention recent sales, supplier timing, existing orders, and a buffer. A possible design question is whether the recommendation should show these inputs and let the manager review the suggested quantity.

### Inventory roles differ

The fictional clerk updates or reports stock, while the fictional manager makes the order decision. A possible design question is whether different users need different actions or permissions.

## candidate insights

1. **Stock accuracy:** In the fictional scenarios, recorded stock and physical stock can differ. This suggests testing whether users need a last-updated time, count source, and distinction between on-hand and in-transit quantities.
2. **Recommendation explanation:** In the fictional scenarios, reorder decisions use more than the current count. This suggests testing whether people can understand a recommendation when recent demand, lead time, buffer stock, and existing orders are shown together.
3. **Role clarity:** In the fictional scenarios, the person who updates stock may not be the person who approves an order. This suggests asking who should review, edit, and submit a purchase order in the intended business.

## persona layout review

- **Situation:** Reviews selected products before the next supplier delivery.
- **Goal:** Keep products available while avoiding unnecessary over-ordering.
- **Tasks in the scenario:** Check current and in-transit quantities, compare demand and lead time, review the suggested order, and prepare an order for approval.
- **Potential constraint to validate:** Stock records, recent demand, and supplier timing may be stored or updated in different places.
- **Potential risk to validate:** An unexplained or stale recommendation may lead to an unsuitable order.

## journey layout review

| Stage | Fictional action | Practice question to investigate | Possible design direction to test |
|---|---|---|---|
| Find product | Searches inventory by product name or SKU | Can the person identify the right item quickly? | Show clear product name, SKU, and status |
| Check quantity | Reviews recorded stock and any physical count | Which quantity does the person trust, and when was it updated? | Show stock source and update time where available |
| Understand risk | Considers demand and next delivery | What makes the item urgent? | Explain the inputs behind the risk label |
| Choose quantity | Reviews or adjusts a suggested amount | How are existing orders and business rules considered? | Show the suggested quantity with its assumptions and unit |
| Prepare order | Reviews supplier, quantity, cost, and delivery | Who approves or submits the order? | Keep order details reviewable before submission |
| Confirm | Checks that the action succeeded | What confirmation does the person need? | Show a clear status and order reference |
