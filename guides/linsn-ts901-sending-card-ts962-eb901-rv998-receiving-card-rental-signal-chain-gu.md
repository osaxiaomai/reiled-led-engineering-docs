# Linsn TS901 Sending Card & TS962/EB901/RV998 Receiving Card Guide (2027): Rental Screen Signal Chain Setup

> **Canonical Guide:** https://reiled.com/linsn-ts901-sending-card-ts962-eb901-rv998-receiving-card-rental-signal-chain-guide/  
> **Updated:** 2027-01-01 | **Publisher:** REILED Shenzhen LED Display Factory (`info@reiled.com` | WhatsApp `+86 139 2283 9425`, Alice)

**Summary:** Rental LED screen signal chain setup guide for Linsn TS901 sending card with TS962, EB901 and RV998 receiving cards: loading limits, wiring, troubleshooting and spare parts sourcing.

REILED Engineering Column · Parts & MRO · Updated December 2026 · Reading time: 10 min

## Linsn TS901 Sending Card & TS962 / EB901 / RV998 Receiving Card Guide (2027): Rental Screen Signal Chain Setup

Rong-Electric MA300SH4.5 4.5V 60A 300W ultra-slim LED display power supply

Executive Summary: The Linsn TS901 sending card is the head of a rental LED screen signal chain that pairs with TS962, EB901 or RV998 receiving cards. Hard rule for engineers: confirm the receiving card model and scan mode first, then allocate TS901 Ethernet ports by pixel count — never the other way round. For rental crews, the practical sequence is: confirm receiving card model, HUB75 pinout and scan configuration before the first power-on, then keep matched spare receiving cards and power supplies in the road case. REILED stocks original Linsn control cards, MeanWell / CZCL / G-Energy power supplies and rental spare parts from our Shenzhen factory, with pre-shipment testing and DDP door-to-door delivery.

Table of Contents
- What Is the Linsn TS901 Sending Card and How Does It Anchor a Rental Signal Chain?
- Which Receiving Card Should You Use: TS962, EB901 or RV998?
- How Do You Calculate Loading and Wire the TS901 to Receiving Cards?
- How Do You Configure TS901 and Receiving Cards in Linsn Studio / LEDSet?
- Why Does a Rental Screen Show No Image or Flicker, and How Do You Troubleshoot It?
- When Should Rental Companies Stock Spare Cards and Power Supplies?

## What Is the Linsn TS901 Sending Card and How Does It Anchor a Rental Signal Chain?

The Linsn TS901 is a sending card that converts video input into a gigabit Ethernet signal stream for LED receiving cards, forming the head of a rental screen signal chain. In a typical rental setup, a video processor or media player feeds the TS901, which distributes data over Cat5e/Cat6 cable to receiving cards such as the TS962, EB901 or RV998 inside each cabinet. The chain must be planned before rigging: source resolution, sending card output ports, cable runs and receiving card count all determine whether the wall maps cleanly on the first power-on.

- Signal path: video source → processor / media player → TS901 sending card → Ethernet cable → receiving card → HUB75 ribbon → LED modules.

- Rental priority: fast setup, cabinet-level redundancy and quick swap of receiving cards between shows.

- Pre-show check: confirm sending card firmware, receiving card model and cabinet scan configuration match the rental inventory.

Exact port count, supported pixel capacity and firmware compatibility for the TS901 are defined in the Linsn official specification sheet — confirm against the current Linsn datasheet or ask REILED engineering before ordering.

## Which Receiving Card Should You Use: TS962, EB901 or RV998?

Choose the receiving card by cabinet resolution, scan mode and redundancy needs rather than by price alone. The TS962, EB901 and RV998 are all Linsn receiving cards used behind rental cabinets. Because Linsn publishes different interface and redundancy configurations across its receiving card range, the safe engineering approach is to match the card to the cabinet's existing configuration file rather than to a generic "best fit" label. For a rental fleet, standardizing on one receiving card family per cabinet type reduces spare-part count and avoids mismatched configurations on site.

| Item | TS962 | EB901 | RV998 |

| Function in signal chain | Linsn receiving card | Linsn receiving card | Linsn receiving card |

| Supported pixel capacity | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote |

| Scan mode support | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote |

| HUB75 interface count | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote |

| Redundancy / backup function | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote |

| Supply voltage | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote | Per Linsn official spec sheet — confirm at quote |

| Spare strategy | Matched spares per cabinet batch | Matched spares per cabinet batch | Matched spares per cabinet batch |

Table: receiving card selection logic for rental LED screen signal chains. All electrical and interface values above are intentionally left to the Linsn official specification sheet — confirm exact scan mode, HUB75 pinout and redundancy support with REILED engineering before ordering.

## How Do You Calculate Loading and Wire the TS901 to Receiving Cards?

Calculate loading from cabinet pixel count and receiving card capacity, then wire the TS901 output ports in a daisy chain that keeps each Ethernet run within the cable limit. Start with the wall's total resolution, divide by the receiving card's supported pixels (from the Linsn official spec sheet), and confirm the number of TS901 output ports covers the resulting card count with spare capacity. Use Cat5e or Cat6 cable, keep runs as short as practical, and label every cable end so a failed link can be swapped in minutes during a show.

- Step 1: Confirm total wall resolution and cabinet layout.

- Step 2: Divide by receiving card pixel capacity to get card count per port.

- Step 3: Assign TS901 output ports and label each Ethernet run.

- Step 4: Verify receiving card configuration and scan mode in the control software before power-on.

- Step 5: Run a full-screen test pattern and check for flicker, missing cabinets or color shift.

## How Do You Configure TS901 and Receiving Cards in Linsn Studio / LEDSet?

Linsn's configuration software is where the signal chain is actually defined. The workflow below follows the standard Linsn Studio / LEDSet sequence; menu names may vary slightly by software version, so confirm against the version installed on your rental laptop.

- Detect the sending card: connect the TS901 to the laptop and confirm it appears in the sending card detection window.

- Set the screen size: enter the wall's total width and height in pixels, matching the cabinet layout.

- Load the cabinet configuration file: import the .rcfg / cabinet file supplied by the cabinet manufacturer so scan mode and HUB75 pinout match the receiving card.

- Map the receiving cards: assign each receiving card to a TS901 Ethernet port and confirm the card count per port stays within the receiving card's pixel capacity.

- Send and verify: send the configuration to the screen, then run a test pattern and check every cabinet for correct mapping, no flicker and no color shift.

- Save and label: export the final configuration file and label it with the show name, cabinet batch and receiving card model for fast reload on site.

Screenshot reference: REILED engineering can supply annotated Linsn Studio / LEDSet screenshots for your exact TS901 + TS962 / EB901 / RV998 combination on request.

## Why Does a Rental Screen Show No Image or Flicker, and How Do You Troubleshoot It?

Most rental screen faults trace to the signal chain rather than the LED modules: a loose Ethernet cable, a mismatched receiving card configuration, an unseated HUB75 ribbon or a power supply issue. Troubleshoot from the source outward: confirm the video source and processor output, check the TS901 sending card status, then inspect each receiving card and ribbon connection. Swap suspect receiving cards with known-good spares before changing cabinet wiring.

Why does one cabinet stay black while the rest of the wall works?Check the Ethernet cable and receiving card in that cabinet first. A single black cabinet usually means a loose RJ45 link, a failed receiving card or an unseated HUB75 ribbon. Swap the receiving card with a known-good spare and re-test before replacing modules.

Why does the screen flicker after a receiving card swap?Flicker after a swap usually indicates a configuration mismatch: the replacement receiving card may have a different scan mode or firmware version. Reload the correct cabinet configuration file and confirm the receiving card model matches the rest of the wall.

How do you check whether the TS901 sending card is outputting signal?Confirm the video source is detected by the processor, then check the TS901 status indicator and the control software's sending card detection page. If the sending card is detected but no cabinets respond, inspect the Ethernet runs and receiving card power.

What should you do if the TS901 and TS962 / EB901 / RV998 firmware versions do not match?Do not force the configuration. First record the firmware version reported for the sending card and each receiving card in Linsn Studio / LEDSet, then update the receiving card firmware to the version required by the cabinet configuration file, or contact REILED engineering with the reported versions and cabinet batch so we can confirm the correct firmware and configuration file before the show.


*(Full tables & interactive specs continue on the official REILED guide below.)*

---
- Full Specification & Official Guide: https://reiled.com/linsn-ts901-sending-card-ts962-eb901-rv998-receiving-card-rental-signal-chain-guide/
- Live Factory Demos & 72h Aging Tests: https://reiled.com/video-hub/
