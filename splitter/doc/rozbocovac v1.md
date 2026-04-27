Ah, you're absolutely right — I misread the orientation logic. Let me think through this again carefully.

When you flip a breakout 180° to point its barrel the *other* way, you don't just mirror the pin order along the breadboard's x-axis. You also flip which **row** the breakout sits in. Specifically:

- **J1, J2** (top jacks): pins stick down into row **a** of the breadboard (the breakout sits above the board with the barrel pointing outward over the edge).
- **J3, J4** (bottom jacks): pins stick up into row **j** of the breadboard.

But the breakout itself is the same physical PCB — when you rotate it 180° to make the barrel face right instead of left, the "Sleeve" pin doesn't move to a different column number on the breadboard; it stays at whatever hole the breakout's leftmost-pin-from-the-board's-perspective lands on.

So if you tell me "Sleeves on the upper row are both on the left side, and Sleeves on the bottom row are both on the right side," that means:

- **J1** (top-left, barrel pointing left): Sleeve at **a1** (leftmost). ✓
- **J2** (top-right, barrel pointing right): Sleeve at **a12** (also leftmost of its 6-column span). ✓ — because both top jacks are oriented the same way as far as the breakout's "front" relative to the breadboard goes.
- **J3** (bottom-left, barrel pointing left): Sleeve at **j6** (rightmost of its span). ✓
- **J4** (bottom-right, barrel pointing right): Sleeve at **j17** (rightmost). ✓

I had the mirroring axis wrong. The mirror is **between top and bottom rows**, not between left and right columns. That makes much more sense physically — it's what happens when you flip a board over to fit it pin-side-down on the other side of the breadboard.

## Corrected pin-to-column mapping

```
J1 (top-left, a1–a6, barrel ← left):
   a1 = Sleeve     a2 = Right    a3 = RSw      
   a4 = LSw        a5 = Left     a6 = Ring

J2 (top-right, a12–a17, barrel → right):
   a12 = Sleeve    a13 = Right   a14 = RSw     
   a15 = LSw       a16 = Left    a17 = Ring

J3 (bottom-left, j1–j6, barrel ← left):
   j1 = Ring       j2 = Left     j3 = LSw      
   j4 = RSw        j5 = Right    j6 = Sleeve

J4 (bottom-right, j12–j17, barrel → right):
   j12 = Ring      j13 = Left    j14 = LSw     
   j15 = RSw       j16 = Right   j17 = Sleeve
```

So the **top row reads identically left-to-right** for both J1 and J2 (Sleeve, Right, RSw, LSw, Left, Ring). The **bottom row reads in reverse** for both J3 and J4 (Ring, Left, LSw, RSw, Right, Sleeve).

## Visual summary

```
   J1 HP ←                                                     → J2 PC
        1   2   3   4   5   6     7   8   9   10  11    12  13  14  15  16  17
        ┌───────────────────┐                       ┌───────────────────┐
   a   [S][R1][--][--][T][R2]    .   .   .   .   . [S][R1][--][--][T][R2]   ← J1 / J2
   b    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   c    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   d    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   e    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
        ─────────────────────── center gap ────────────────────────────
   f    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   g    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   h    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   i    .   .   .   .   .   .    .   .   .   .   .   .   .   .   .   .   .
   j   [R2][T][--][--][R1][S]    .   .   .   .   . [R2][T][--][--][R1][S]   ← J3 / J4
        └───────────────────┘                       └───────────────────┘
   MIX HP ←                                                     → Mix Mic

   Top row     (J1, J2):  Sleeve, Right, RSw, LSw, Left, Ring  (cols 1→6 / 12→17)
   Bottom row  (J3, J4):  Ring, Left, LSw, RSw, Right, Sleeve  (cols 1→6 / 12→17)
```

## Updated spider lead mapping

With the corrected pin layout, here's where each of the 7 spider leads plugs in:

| Spider lead | Net | Lands on jack pins | Suggested column | Notes |
|---|---|---|---|---|
| `L_IN` (red) | L audio in | J1.Left = a5 | **e5** | direct |
| `R_IN` (red) | R audio in | J1.Right = a2 | **e2** | direct |
| `MIC_IN` (red) | Mic in | J1.Sleeve = a1 | **e1** | direct |
| `L_OUT` (blue) | L audio out | J2.Left = a16, J3.Left = j2 | **e16** primary | jumper to f2 for J3 |
| `R_OUT` (blue) | R audio out | J2.Right = a13, J3.Right = j5 | **e13** primary | jumper to f5 for J3 |
| `MIC_OUT` (blue) | Mic out | J2.Sleeve = a12, J4.Tip = j13, J4.Right = j16 | **e12** primary | jumpers to f13 and f16 for J4 (the bridge) |
| `GND` (black) | Star ground | J1.Ring = a6, J2.Ring = a17, J3.Ring = j1, J4.Ring = j12 | **e6** primary | see GND bus below |

## Star ground bus

The Ring pins are now at **columns 6, 17, 1, 12** — they no longer line up neatly between top and bottom rows like they did in my previous (wrong) layout. Updated jumper list:

| # | From | To | Net | Why |
|---|---|---|---|---|
| 1 | e6 | e17 | GND top | tie J1.Ring ↔ J2.Ring |
| 2 | e6 | f6 | GND cross-gap (left side) | tie top to bottom |
| 3 | f6 | f1 | GND bottom-left | tie cross-gap point to J3.Ring (which is at j1) — wait, this is just within column 1 |

Actually let me redo this: J3.Ring is at **j1**, and j1↔f1 are already shorted (same column on bottom half). J4.Ring is at **j12**, and j12↔f12 are shorted. So the bottom-half GND nodes are at **f1 and f12**, top-half at **e6 and e17**. Four nodes, three jumpers needed:

| # | From | To | Spans | Purpose |
|---|---|---|---|---|
| 1 | e6 | e17 | 11 cols (top) | J1.Ring → J2.Ring |
| 2 | f1 | f12 | 11 cols (bottom) | J3.Ring → J4.Ring |
| 3 | e6 | f1 | diagonal across gap | top-left ↔ bottom-left, joining the two halves into one star |

Then the spider's `GND` lead lands at **e6** (or anywhere on the now-connected GND ring), and electrically all four jack grounds plus the spider GND meet at one bus.

## Updated full jumper list

| # | From | To | Net |
|---|---|---|---|
| 1 | e6 | e17 | GND top bus |
| 2 | f1 | f12 | GND bottom bus |
| 3 | e6 | f1 | GND cross-gap link (the actual "star tie") |
| 4 | e16 | f2 | L_OUT fan-out to J3.Left |
| 5 | e13 | f5 | R_OUT fan-out to J3.Right |
| 6 | e12 | f13 | MIC_OUT fan-out to J4.Tip |
| 7 | f13 | f16 | J4 mic bridge (Tip ↔ Right) |

Plus the 7 spider leads = 14 wires total. Same total as before, but now physically *correct*.

## A small but meaningful improvement from getting this right

In the previous (wrong) version, jumpers 4–7 all had to cross the breadboard's center gap diagonally — awkward to route, and they'd cross over each other. With the corrected mirroring, **all the fan-out jumpers are now short straight runs within the bottom half** (`f2`, `f5`, `f13`, `f16` are all in the same row as J3/J4). Much cleaner.

Want me to draw the final placement diagram with all 7 spider leads and 7 jumpers shown explicitly, ready to use as a build reference?