# Courier Billing Audit — Company X
**Data Analyst Project | Python · Pandas · NumPy · Matplotlib · Seaborn**

## Project Overview
The goal of this project is to verify the billing accuracy of a courier partner for Company X, an e-commerce giant in India. By comparing internal order data against courier invoices, I identified overcharges and undercharges to optimize supply chain costs.

## Problem Statement
Company X ships thousands of orders daily and pays nearly **Rs. 1 Crore monthly** in shipping fees. This project answers: *"Is the courier company billing us correctly for every order?"*

## Technical Approach
1. **Data Cleaning:** Fixed SKU formatting (scientific notation) and converted data types for merging.
2. **Weight Calculation:** Calculated total order weight by joining SKU master data and applied weight slab logic (0.5 KG increments).
3. **Zone Mapping:** Verified delivery zones (A/B/C/D/E) based on pincode masters.
4. **Expected Charges:** Used a dynamic rate card to calculate expected fees for both 'Forward' and 'RTO' shipments.
5. **Comparison:** Automated the audit to flag discrepancies.

## Key Insights
- **Overcharged Orders:** Identified 124 orders where the company was overcharged.
- **Cost Recovery:** Recovered approximately **Rs. 6,586.60** from just one invoice batch.
- **Process Gap:** Found systematic overcharging in **Zone D** shipments.# Courier-Billing-Audit-Data-Analysis
