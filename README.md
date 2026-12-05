# Pharma Bridge

A drug distribution company that connects pharmacies with manufacturers, built on standard **Odoo 19**. Graduation project for the DEPI Odoo Application Consultant program, defended on 5 December 2026.

**Team:** Mahmoud Abdelhamid Elmetwally (team leader), Ahmed Walid, Mazen Eldeeb, Abdelrahman Lotfy. **Instructor:** Ehab Mahmoud.

At the time of the defense (checked 4 December 2026) the system held **54 tracked lots** and **946 units** in stock, worth **131,276.95 EGP**.

## The problem

Drug distribution leaks money in three quiet ways:

1. **Expiry becomes waste.** Staff ship the box nearest the door, not the one nearest expiry, so short-dated stock sits until it is thrown away.
2. **Recalls take days.** When a manufacturer recalls a lot, finding which pharmacies received it on spreadsheets takes days.
3. **Stock of unknown value.** Freight never reaches the cost and valuation methods differ, so true value and margin stay hidden.

An untracked lot is a financial loss and a patient safety risk.

## The solution

Odoo 19 with **FEFO by Removal Date** at its core. FEFO here does not follow the expiration date printed on the box. It follows the removal date, the date after which the product must stop being sold. Odoo reserves the lot with the nearest removal date first, with no manual choice, and lots past their removal date leave available quantity automatically.

Three things complete the picture:

- A 3-step receipt (Receive, Quality Control, Putaway) with a "Quarantine - Do Not Sell" location.
- Landed cost, so freight becomes part of the true inventory value.
- A Near Expiry pricelist (15% discount) that turns short-dated lots into cash.

## The core cycle

One cycle, from purchase to collection:

| Stage | What happens |
|---|---|
| Purchase | Approval from 10,000 EGP, 3-way matching |
| Receipt | Receive, Quality Control, Putaway, lots with expiry and removal dates |
| Quality | 4 control points |
| FEFO storage | Reserves the earliest Removal Date |
| Sales | Pricelists per customer type, credit limit alert |
| Invoice | Medicines 0% exempt, per-pharmacy profit through the analytic plan "Pharmacies" |
| Collection | Payment follow-ups at 7 and 14 days |
| Beside the cycle | Barcode and GS1, Point of Sale (B2C pricelist, 4 payment methods) |

## Modules

### Inventory (the heart)

- FEFO reservation by Removal Date, native in Odoo 19.
- Lots past their Removal Date leave available quantity automatically, so expired stock cannot be sold by mistake.
- Lot tracking with expiry and removal dates (for example Tramadol, Cyanaro, Ferrotron, Tobradex, Conventin 400). Every box is traceable to its lot.
- 3-step receipt: Receive, Quality Control, Putaway, plus the "Quarantine - Do Not Sell" location.
- Expiry filters for 30, 60 and 90 days, and a lot expiry alert automation.
- Storage categories with putaway rules: Cold Chain 2-8°C, Controlled / Narcotic, General / Ambient. Each receipt is routed to the right place.
- Reorder rules: Augmentin 625mg is automatic (min 10, max 50). Others exist for Acetratine, Elica-M, Clexane, Fortam, Augmentin 1g and Epifasi.
- Valuation: all 11 product categories were unified on 3 December to one method, Average + Perpetual (previously 3 different methods).
- Live proof of FEFO (4 December): a delivery to Al-Fath for 15 units of Augmentin 1g (WH/OUT/00015) reserved 10 from DEMO-FEFO-01 (removal 15 Jan 2027) and 5 from DEMO-FEFO-02 (removal 15 Mar 2027). LOT-ABX-005 (removal 30 May 2027, 44 on hand) stayed untouched.
- Live proof of a recall: lot **RECALL-DEMO-01**, from GSK Egypt through a 3-step receipt into stock and out to 3 pharmacies. One screen shows **45 sold**, **55 quarantined**, **15 returned by Al-Fath** and **30 net sold**. The return produced a credit note of **2,700 EGP**.

### Purchase

- Purchase order approval: any order above **10,000 EGP** needs a manager.
- 3-way matching: a bill is paid only if it matches both the purchase order and the receipt.
- Vendor pricelists: Augmentin 1g at 140 EGP from GSK Egypt and Amoun, Ferrotron at 50 EGP from Amoun.
- Blanket agreement BO00001 with GSK Egypt: Augmentin 1g, 100 units at 140 EGP.
- Draft RFQ comparison: GSK Egypt 14,000 EGP against AL SAAD 14,180.56 EGP. The AL SAAD figure is Odoo's default cost, not a real quote.
- Landed cost: freight is added to the true cost. Example shipment: product cost 4,200 EGP + freight 500 EGP = **4,700 EGP** true landed cost.

### Sales

- Per-pharmacy sales report, so it is clear which pharmacy buys what.
- Quotation follow-up: an email template and an automatic reminder after 3 days with no reply.
- Pricelists per customer type: Pharmacy Chains 8%, Hospitals and Distributors 10% from 50 units and 15% from 200 units, and the Near Expiry pricelist at 15%.
- Credit limit of 20,000 EGP per pharmacy. It is a warning at order time, not a block: Odoo warns the salesperson and lets the order through.
- Commission plan "Commision 2026" at 5%, paid on invoiced sales.
- Customer portal: Al-Fath Pharmacy already has access to check its own orders and invoices.

### Accounting

- All medicines are 0% exempt on sales and purchases.
- Analytic plan "Pharmacies": profit is tracked per pharmacy.
- Payment follow-up levels at 7 and 14 days.
- Payment terms of 15, 30 and 60 days.
- Lock date of 30 November on Sales, Purchase and Tax, so closed periods cannot be changed.
- Segregation of duties: the Demo Accountant role cannot access Sales or Inventory.
- Budget 2026 created. The targets are still to be filled.

### CRM

- Pipeline stages: New Lead, License Verification, Credit Review, Pricelist & Offer. No pharmacy is sold to before its license is verified.
- Pharmacy Profile tab built with Studio: Customer Type, Expected Monthly Purchases, License Attachment.
- Lead follow-up automation: no update for 3 days creates a follow-up call task.
- Onboarding checklist when a deal is Won: license in 1 day, credit limit in 2, pricelist in 3.
- Customer segmentation tags: VIP, emerging pharmacy, hospital.
- Two email templates: near-expiry offer (15% discount) and new product announcement.
- Win / loss reasons in Arabic.

### Quality control and cold chain

Flow: Receive (lot and dates recorded), Quality Control (pass / fail and temperature checks), Putaway (passed goes to stock, failed goes to Quarantine).

Four control points in Odoo Quality:

1. General receiving inspection
2. CLEXANE cold-chain temperature check
3. Cold Chain receiving inspection (2-8°C)
4. Controlled / Narcotic receiving inspection

### Point of Sale and barcode

- POS: B2C pricelist in EGP and 4 payment methods (Card, Customer Account, Cash, Online Payment). One session was closed and balanced on 27 November. It is a small channel, the core is B2B distribution.
- Barcode: GS1 rules are fully configured for GTIN, lot and expiry (example: Augmentin 1g, GTIN 6221001005). 27 of 46 products have a barcode.
- Status: the active barcode nomenclature is still **Default, not GS1**. Scanning today fills the product only.

## Known limitations

- Barcode nomenclature is still Default. GS1 rules are built, but scanning fills the product only.
- Recruitment holds sample data. It is excluded from all operational numbers.
- No Egypt e-invoicing (ETA) integration in this build.
- Draft RFQ comparison uses a default cost for AL SAAD, not a real quote.
- Budget 2026 has no targets filled yet.
- POS is a small pilot (one closed session).

## Next steps

1. Switch barcode nomenclature to GS1.
2. Extend the pharmacy portal beyond Al-Fath.
3. Expiry dashboard.
4. Automatic recall notice by WhatsApp or email.
5. Demand forecasting.

## Repository contents

- `slides/`: the defense deck (PPTX and PDF).
- `script/`: the defense script in Arabic and English.
- `video/`: the purchase cycle walkthrough video and its steps PDF.
