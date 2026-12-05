# Pharma Bridge

Pharma Bridge is a pharmaceutical distribution company modelled on **Odoo 19** (standard modules). It connects pharmacies with manufacturers. It was built for the **DEPI** program as a final project.

The system runs on real working data: 54 tracked batches and 946 units in stock.

## Core cycle

Purchase to collection: purchase order, receipt, vendor bill, landed cost, sales order, delivery, customer invoice, payment collection.

## Modules covered

- **Inventory**: lot and batch tracking with FEFO (first expired, first out) by removal date, reorder rules, replenishment, quarantine location.
- **Purchase**: three-way matching (order, receipt, bill) and landed cost (freight added to inventory value).
- **Sales**: pricelists and credit limits per customer.
- **Accounting**: automatic journal entries from documents and product categories, with analytic accounting per pharmacy for profitability.
- **CRM**: pipeline with license verification of pharmacies.
- **Quality**: quality control points.
- **POS**: point of sale.

## Repository contents

- `slides/`: final presentation (PPTX and PDF).
- `script/`: presenter script (Arabic) and step-by-step demo script (English).
- `video/`: purchase cycle walkthrough video and its written steps.

## Team

- Mahmoud Abdelhamid (team lead)
- Ahmed Walid
- Mazen El-Deeb
- Abdelrahman Lotfy

## Known limitations

- The GS1 barcode type is still the default.
- Recruitment data is demo data.
- No e-invoicing integration yet.
