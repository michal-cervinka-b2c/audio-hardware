Good idea — having the spider topology and breadboard landing spots in one diagram means you don't have to flip between two references while soldering.

```
┌──────────────────────────────────────────────────────────────────────────────┐
│                     FILTER SPIDER — TOPOLOGY + BREADBOARD MAP                │
│                                                                              │
│                                                                              │
│                           L1 (radial inductor)                               │
│   ●═══════════════●═══════███═══════●═══════════════●                       │
│   │   L_IN (red)  │                 │  L_OUT (blue) │                       │
│   │   → e5        │                 │  → e16        │                       │
│   │   (= J1.Left) │                 │  (= J2.Left,                          │
│   │               │                 │     jumper to f2 = J3.Left)           │
│   │              [D1]              [C1]                                      │
│   │           bidir TVS          ceramic                                     │
│   │               │                 │                                        │
│   │               ●═════════════════●                                        │
│   │                        │                                                 │
│   │                        ║ L-channel ground pigtail                        │
│   │                        ║                                                 │
│   │                                                                          │
│   │                       L2 (radial inductor)                               │
│   ●═══════════════●═══════███═══════●═══════════════●                       │
│   │   R_IN (red)  │                 │  R_OUT (blue) │                       │
│   │   → e2        │                 │  → e13        │                       │
│   │   (= J1.Right)│                 │  (= J2.Right,                         │
│   │               │                 │     jumper to f5 = J3.Right)          │
│   │              [D2]              [C2]                                      │
│   │           bidir TVS          ceramic                                     │
│   │               │                 │                                        │
│   │               ●═════════════════●                                        │
│   │                        │                                                 │
│   │                        ║ R-channel ground pigtail                        │
│   │                        ║                                                 │
│   │                                                                          │
│   │                       R1 (resistor, e.g. 2k2)                            │
│   ●═══════════════●══════[ ▭ ]══════●═══════════════●                       │
│       MIC_IN (red)│                 │  MIC_OUT (blue)                       │
│       → e1        │                 │  → e12                                 │
│       (= J1.Sleeve)                 │  (= J2.Sleeve,                         │
│                   │                 │     jumper e12→f13 = J4.Tip,          │
│                   │                 │     jumper f13→f16 = J4.Right bridge) │
│                  [D3]              [C3]                                      │
│               bidir TVS          ceramic                                     │
│                   │                 │   ⚠ value matters: see corner-freq    │
│                   ●═════════════════●     warning at end                     │
│                            │                                                 │
│                            ║ Mic-channel ground pigtail                      │
│                            ║                                                 │
│                                                                              │
│         ╔═══════════════════════════════════╗                               │
│         ║  ║  ║                            ║                                 │
│         L  R  M  ─────●───── GND (black)   ║         ★ STAR GROUND          │
│         pigtails       │                   ║         (single solder joint    │
│                        ●  → e6             ║          where all 4 wires      │
│                        (= J1.Ring,         ║          meet)                  │
│                         GND bus jumpers    ║                                 │
│                         e6↔e17, e6↔f1,     ║                                 │
│                         f1↔f12 tie         ║                                 │
│                         all jack grounds)  ║                                 │
│                                            ║                                 │
└──────────────────────────────────────────────────────────────────────────────┘

  Legend:
    ●        solder joint (a node where 2+ wires are joined)
    ═══      flexible flex wire (red/blue/black, see lead colors)
    ║        bare ground pigtail (internal, no insulation needed)
    ███      radial inductor body
    [ ▭ ]    resistor body
    [D]      bidirectional TVS diode (no polarity arrow — either way works)
    [C]      ceramic cap (no polarity)
    ★        the star ground point — ONE physical solder joint
```

## Lead color and breadboard hole — quick reference

```
┌─────────────┬──────────┬──────────────────┬──────────────────────┐
│ Spider lead │ Color    │ Breadboard hole  │ Connects to (jack)   │
├─────────────┼──────────┼──────────────────┼──────────────────────┤
│ L_IN        │ red      │ e5               │ J1.Left (a5)         │
│ R_IN        │ red      │ e2               │ J1.Right (a2)        │
│ MIC_IN      │ red      │ e1               │ J1.Sleeve (a1)       │
│ L_OUT       │ blue     │ e16              │ J2.Left (a16)        │
│             │          │  + jumper f2     │ J3.Left (j2)         │
│ R_OUT       │ blue     │ e13              │ J2.Right (a13)       │
│             │          │  + jumper f5     │ J3.Right (j5)        │
│ MIC_OUT     │ blue     │ e12              │ J2.Sleeve (a12)      │
│             │          │  + jumper f13    │ J4.Tip (j13)         │
│             │          │  + jumper f16    │ J4.Right (j16) bridge│
│ GND         │ black    │ e6               │ J1.Ring (a6)         │
│             │          │  + bus jumpers   │ J2.R / J3.R / J4.R   │
└─────────────┴──────────┴──────────────────┴──────────────────────┘
```

## How to read this when you're soldering

When you're at your bench with parts in hand, the diagram above gives you everything you need in one view:

- **Three horizontal "rails"** — each rail is one channel (L, R, Mic). Each has the same recipe: `IN ─[D]─ then ─[L or R1]─ then ─[C]─ to channel-GND`.
- **Three vertical pigtails** dropping down from each channel's GND node to a single bottom point. That bottom point is the **star ground**.
- **Seven leads** exit the spider — three reds at the left (the IN side), three blues at the right (the OUT side), one black at the bottom (the GND side). Each lead has its breadboard column written next to it.

## Suggested physical orientation

When you build this, lay the components flat on a piece of cardboard in the same arrangement as the diagram — three horizontal channels stacked vertically, with the diodes and caps dropping to a common ground rail at the bottom. Then once everything is soldered, fold or coil it into a compact shape, glue or zip-tie it under the breadboard, and route the 7 leads up through the gap or around the side.

If you orient it so the **red leads exit toward the breadboard's left edge** and the **blue leads exit toward the right**, the wiring naturally aligns with the jack positions: J1 on the left receives all the reds, J2/J3/J4 on the right receive all the blues. The black GND lead can exit downward to the breadboard's bottom edge or go wherever's convenient — it just needs to land at e6.

## ⚠️ Two reminders before you start

**Verify your C3 value.** The Mic channel's R1 + C3 form a low-pass filter. With R1 = 2.2 kΩ, C3 should be in the range of **100 pF to 1 nF** to keep the corner frequency above audio. If your C3 is 10 nF or larger, the mic will sound dull. Don't solder C3 in until you've confirmed the value.

**Test each channel before joining the star.** After building the L channel but before soldering its pigtail to the others, check with a multimeter: `L_IN` → `L_OUT` should read near zero ohms (just L1's DC resistance, often <1 Ω); `L_IN` → channel GND pigtail should read open. Same test for R and Mic. Catching a swap or cold joint at this stage takes 30 seconds; catching it after the star is soldered means peeling heat-shrink off and probing in a tangle.

Want me to also produce a **build-order checklist** — numbered steps from "open the parts bag" to "plug the spider into the breadboard and play test tone" — or is this enough to work from?