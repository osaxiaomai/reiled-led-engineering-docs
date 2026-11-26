# LED Display Power Consumption & Electrical Sizing Formulas

> Full guide & power supply catalog: https://reiled.com/led-display-power-consumption-complete-calculation-guide/

## Engineering Formulas

1. **Total Maximum Load (kW)** *(Use for breakers & main cables)*:
   `Total Area (㎡) × Max Power per ㎡ (W) ÷ 1,000`
2. **Real-World Average Load (kW)** *(Use for monthly electricity estimates)*:
   `Total Max Load (kW) × 0.35` (typical dynamic video content runs at 30%–40% of peak white)
3. **AC Current Draw (Amps)**:
   - Single-Phase 110V/120V (US): `Total Max Watts ÷ 110`
   - Single-Phase 220V/230V (EU/Global): `Total Max Watts ÷ 220`
   - Three-Phase 380V/400V: `Total Max Watts ÷ (380 × 1.732)`

## Typical Power Reference Table

| Screen Type | Pixel Pitch | Max Power | Avg Power |
| :--- | :--- | :--- | :--- |
| Indoor Fine-Pitch / COB | P1.25 / P1.53 / P1.86 | 450 – 550 W/㎡ | 150 – 200 W/㎡ |
| Indoor Commercial / Rental | P2.5 / P2.97 / P3.91 | 550 – 650 W/㎡ | 180 – 230 W/㎡ |
| Outdoor High-Brightness | P3.91 / P4 / P5 / P10 | 750 – 900 W/㎡ | 260 – 320 W/㎡ |
| Foldable GOB Poster (640×1920mm) | P1.86 / P2.5 | ~600 W / unit | ~220 W / unit |

- **MeanWell LRS/RSP Power Supplies:** https://reiled.com/product-category/shop-by-brand/mean-well/
- **G-Energy 5V Power Supplies:** https://reiled.com/product-category/shop-by-brand/g-energy/
