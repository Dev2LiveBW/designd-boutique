# Product & Inventory Logic

## 1. The Master Tee Variants
All products are based on a single SKU structure with three weight attributes:

| Name | Weight | Price | Shipping (BW) |
| :--- | :--- | :--- | :--- |
| **The Limpopo** | 160g | P649.99 | Included (Gabs +20km) |
| **The Delta** | 210g | P649.99 | Included (Gabs +20km) |
| **The Kalahari** | 300g | P649.99 | Included (Gabs +20km) |

## 2. AI Design Logic
- **Constraint:** Designs cannot exceed a 40cm x 50cm print area.
- **Resolution:** System must upscale all user/AI assets to 300 DPI before generating the vendor "Tech Pack."
- **Background Removal:** Any image uploaded must pass through the `remove-bg` webhook before placement.

## 3. Localization (Botswana)
- **Currency:** BWP (Pula).
- **Taxes:** 14% VAT included in the P649.99 display price.
- **Courier:** Orders trigger a webhook to local courier APIs with the customer's digital address/GPS.