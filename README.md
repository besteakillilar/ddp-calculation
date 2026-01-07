# DDP Calculator (Landing Cost Tool)

This project is a simple, single-file web application designed to calculate DDP (Delivered Duty Paid) and landed costs for international shipments.

It combines:
- Multiple product prices
- Customs duty percentages per product
- Shipping and port-related fees
- Optional fixed fees
- Handling fee as a percentage of total product value

## Features
- Single HTML file (no build tools, no dependencies)
- Add or remove unlimited product lines
- Customs duty calculation per product line
- Automatic HMF calculation (0.125% of total product value)
- Configurable handling fee percentage
- Supports both EU/TR and US number formats (e.g. 1.234,56 and 1,234.56)
- Clean and modern user interface

## Calculation Logic
- Total Product Value: sum of all entered product prices
- Total Customs Duty: sum of (product price × duty percentage)
- HMF (Harbor Maintenance Fee): 0.125% of total product value
- Shipping / Landing Cost Base: loading fee + buffer fee + MPF + HMF + fixed costs + total customs duty
- Handling Fee: total product value × handling percentage
- Final Total: shipping total + handling fee

## How to Use
1. Open index.html in any modern web browser
2. Add product prices and customs duty percentages
3. Enter shipping and port-related fees
4. Adjust the handling fee percentage if required
5. View all calculated totals instantly

## Intended Use
- Import cost estimation
- DDP price simulations
- Landed cost calculations for logistics and international trade

## License
This project is provided as-is for internal or educational use.
