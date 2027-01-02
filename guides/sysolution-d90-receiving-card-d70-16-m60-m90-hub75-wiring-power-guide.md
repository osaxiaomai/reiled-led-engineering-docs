# Sysolution D90 Receiving Card & D70-16/M60/M90 Guide: Rental Screen HUB75 Wiring & Power Setup

> **Canonical Guide:** https://reiled.com/sysolution-d90-receiving-card-d70-16-m60-m90-hub75-wiring-power-guide/  
> **Updated:** 2027-01-02 | **Publisher:** REILED Shenzhen LED Display Factory (`info@reiled.com` | WhatsApp `+86 139 2283 9425`, Alice)

**Summary:** Field guide to Sysolution D90 receiving card with D70-16, M60, and M90 controllers: HUB75 pinout, 5V power budgeting, cascading, and rental screen troubleshooting.

REILED Engineering Series · Parts & MRO · Updated December 2026 · Reading time: 10 min

## Sysolution D90 Receiving Card Wiring & 5V Power Setup (D70-16/M60/M90)

Rong-Electric MA300SH4.5 4.5V 60A 300W ultra-slim LED display power supply
Executive Summary: The Sysolution D90 receiving card pairs with D70-16, M60, and M90 sending controllers over standard HUB75E 16-pin ribbon cables and requires a regulated 5V DC feed. Exact current draw depends on module scan mode and full-white load — size your PSU from measured current, and confirm the final figure with a REILED engineer before locking a fleet build. This guide covers the data link, HUB75E pinout and orientation, 5V power budgeting, post-transport fault isolation, a 10-point pre-show checklist, and the spare parts rental companies actually need. REILED stocks compatible receiving cards, 5V power supplies, and control hardware from its Shenzhen warehouse with DDP door-to-door shipping.

Table of Contents
- How Does the Sysolution D90 Receiving Card Connect to D70-16, M60, and M90 Controllers?
- What Is the Correct HUB75 Pinout and Cable Orientation for D90 Rental Panels?
- How Much 5V Power Does a D90 Receiving Card Need on a Rental Screen?
- Why Do D90 Rental Screens Flicker, Drop Rows, or Fail After Transport?
- 10-Point Pre-Show Engineering Checklist for D90 Rental Screens
- Which Spare Parts Should Rental Companies Stock for D90, D70-16, M60, and M90 Systems?

## How Does the Sysolution D90 Receiving Card Connect to D70-16, M60, and M90 Controllers?

The Sysolution D90 receiving card connects to D70-16, M60, and M90 sending controllers through a standard Ethernet data link, then distributes pixel data to LED modules over HUB75E 16-pin ribbon cables. The D70-16 is a multi-port sending controller for medium rental walls, the M60 targets mid-size rental builds, and the M90 handles large-format stages; all three use the same D90 card-side wiring logic, so a single spare kit covers the fleet.

- Data link: Cat5e/Cat6 from controller Ethernet port to D90 RJ45 input; daisy-chain D90 output to the next card's input.

- Cascade limit: Cascade depth per controller port depends on refresh-rate target, cable length, and controller model — confirm the exact limit for your build with a REILED engineer rather than assuming a fixed number.

- HUB75E output: Each D90 drives parallel RGB data groups; confirm module scan mode (1/16, 1/32) matches the receiving card configuration file before power-up.

- Controller mapping: D70-16 is the multi-port workhorse for medium rental walls; M60 suits compact stages; M90 is specified for large-format rental and touring screens.

Can I mix D90 receiving cards with older Sysolution cards on one controller?Yes, provided each card is loaded with the correct configuration file and the cascade stays within the limit confirmed for your controller and refresh target. Mixed firmware versions should be updated to a single baseline before a show to prevent mapping conflicts.

## What Is the Correct HUB75 Pinout and Cable Orientation for D90 Rental Panels?

The D90 uses the industry-standard HUB75E 16-pin (2×8) ribbon interface: pins carry R1/G1/B1, R2/G2/B2, A/B/C/D/E address lines, CLK, LAT, OE, and GND. On rental panels, the single most common wiring fault is a reversed ribbon — pin 1 must align with the module's pin-1 silkscreen, and the red stripe on the cable marks pin 1. Always verify orientation before applying 5V power.

HUB75E 16-Pin Signal Map for D90 Rental Builds
| Pin | Signal | Function |
| 1 | R1 | Red data, upper half |
| 2 | G1 | Green data, upper half |
| 3 | B1 | Blue data, upper half |
| 4–6 | R2/G2/B2 | Lower-half RGB data |
| 7–11 | A–E | Row address lines |
| 12 | CLK | Shift clock |
| 13 | LAT | Latch |
| 14 | OE | Output enable |
| 15–16 | GND | Ground reference |
Conclusion: red stripe = Pin 1. A reversed ribbon will scramble rows or kill the module bank — always confirm orientation before applying 5V.

What happens if a HUB75 ribbon is plugged in reversed?A reversed ribbon typically causes blank rows, scrambled colors, or a dead module bank. Power down immediately, re-seat the cable with the red stripe on pin 1, and inspect the module connector for bent pins before re-testing.

## How Much 5V Power Does a D90 Receiving Card Need on a Rental Screen?

There is no single fixed current figure that applies to every D90 build: draw depends on the module scan mode, pixel pitch, and full-white load. Size the 5V PSU from the measured full-white current of the actual cabinet, keep total load comfortably below the PSU nameplate rating, and confirm the final PSU count with a REILED engineer before locking a fleet build. REILED stocks 5V power supplies for LED display cabinets — ask for the current 5V PSU range and pricing.

- Voltage drop: Keep 5V feeder runs short and use adequate copper gauge; measure voltage at the card under full white and keep it within the module's specified input range.

- Inrush: Stagger PSU power-up or use soft-start to avoid tripping breakers on large rental walls.

- Cooling: Leave clearance around PSUs inside the cabinet; rental cases trap heat during outdoor shows.

- Universal input: Confirm the AC input range of the specific PSU model for US, EU, UK, and AU rental markets.

Can one PSU power a full 500×500mm rental cabinet?It depends on the module scan mode and measured full-white current. Measure current at the PSU output under full white and confirm it stays comfortably below the PSU nameplate rating before locking the cabinet into a touring fleet — or ask a REILED engineer to size it for you.

## Why Do D90 Rental Screens Flicker, Drop Rows, or Fail After Transport?

Most D90 rental failures trace to three causes: loose HUB75 ribbons after transport, 5V voltage sag at the far end of a daisy chain, and configuration-file mismatch between the D90 and the sending controller. A structured pre-show check — ribbon seating, PSU voltage under load, and config verification — eliminates the majority of on-site faults.

- Flicker: Usually a clock or ground issue on the HUB75 ribbon; re-seat and check pin 12 and pins 15–16.

- Dropped rows: Address line (A–E) fault or wrong scan-mode config; reload the D90 configuration file.

- Dead card: Confirm 5V at the card input and Ethernet link LED; swap with a known-good D90 to isolate.

- Transport damage: Use locking ribbon connectors and strain-relief ties; inspect after every load-out.

How do I confirm a D90 card is receiving data from a D70-16 or M90?Check the RJ45 link LED on the D90 and the port status on the controller software. If the link is up but the panel is blank, reload the configuration file and verify the cascade count against the limit confirmed for your controller and refresh target.

## 10-Point Pre-Show Engineering Checklist for D90 Rental Screens

Run this checklist after every load-in, before the first pixel test. It replaces guesswork with a repeatable routine your crew can sign off on.

- Ribbon orientation: Confirm the red stripe on every HUB75E ribbon aligns with Pin 1 on both the D90 and the module connector.

- Ribbon seating: Press every connector fully home; check for bent pins and locking clips engaged.

- 5V at the card: Measure 5V at the D90 input under load and confirm it is within the module's specified input range.

- PSU load margin: Measure full-white current at the PSU output and confirm it stays comfortably below the nameplate rating.

- Ethernet link: Verify RJ45 link LED on every D90 and port status in the controller software.

- Cascade count: Confirm the cascade depth per port matches the limit confirmed for your controller and refresh target.

- Config file: Confirm the D90 configuration file matches the module scan mode (1/16, 1/32) and cabinet mapping.

- Firmware baseline: Confirm all D90 cards in the fleet run the same firmware baseline before the show.

- Strain relief: Confirm ribbon and data cables are tied down and will not pull on connectors during transport or vibration.

- Spare kit on site: Confirm a known-good D90, a spare 5V PSU, and spare HUB75E ribbons are in the case before doors open.

## Which Spare Parts Should Rental Companies Stock for D90, D70-16, M60, and M90 Systems?

Spare ratios should be set from your own failure history and show schedule — there is no universal percentage. As a starting point, stock enough D90 receiving cards to cover the largest single cabinet bank in your fleet, at least one spare 5V PSU per fleet, and one spare sending controller per controller model in service. REILED ships compatible receiving cards, power supplies, and control hardware from its Shenzhen warehouse with DDP door-to-door delivery; warranty terms are confirmed per order — ask your REILED contact for the current policy.

Recommended Rental Fleet Spares (Starting Point)
| Item | Starting Stock | Notes |
| D90 receiving card | Cover largest cabinet bank | Pre-loaded with config file |
| 5V PSU | 1 per fleet minimum | Match model to cabinet load |
| Sending controller | 1 per model | D70-16 / M60 / M90 |
| HUB75E ribbon cables | Match card count | Locking connectors preferred |
Does REILED provide configuration files for D90 rental builds?Yes. REILED supports remote screen configuration and configuration-file debugging for receiving cards and controllers. Ask your REILED contact for the current burn-in and QC process applied to your order.

---
- Full Specification & Official Guide: https://reiled.com/sysolution-d90-receiving-card-d70-16-m60-m90-hub75-wiring-power-guide/
- Live Factory Demos & 72h Aging Tests: https://reiled.com/video-hub/
