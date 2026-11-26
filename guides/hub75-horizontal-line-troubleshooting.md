# HUB75 Horizontal Line Faults: 4-Step Field Troubleshooting

> Full troubleshooting guide & spare parts: https://reiled.com/how-to-fix-horizontal-line-issues-in-led-displays/

## Symptom Diagnosis
- **Single bright/colored horizontal line:** Damaged row driver IC or bent pin on the module's 16-pin HUB75 connector.
- **Full row of modules dark/flickering:** Loose HUB75 ribbon cable cascading from the receiving card.
- **Lines appearing after warm-up:** 5V DC power supply sagging below `4.5V` under load.

## 4-Step Field Fix
1. **Reseat HUB75 Ribbon Cable:** Power off cabinet, inspect for bent pins/oxidation, firmly reseat or swap cable.
2. **Module Swap Test:** Swap faulty module with an adjacent working module. If the fault moves, replace the module; if it stays, trace upstream to the ribbon cable or receiving card port.
3. **Receiving Card & RCFGx Check:** Test a spare HUB75 port on the receiving card (`MRV208`, `MRV336`, `R712`) and re-send the `.rcfgx` file in NovaLCT / HDSet.
4. **Verify 5V DC Rail:** Measure DC output under load (`4.8V – 5.1V` nominal). Replace PSU if `< 4.5V`.

- **In-Stock Replacement Parts:** https://reiled.com/led-display-replacement-parts/
