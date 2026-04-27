## Final spider topology (no polarity markings needed)

```
                            L1 (radial inductor)
   L_IN  ●──────────────●───███───●──────────────●  L_OUT
                        │         │
                       [D1]     [C1]
                        │         │
                        ●─────────●─────● ─┐
                                          │
                                          │  L-channel
                                          │  ground
                                          │  pigtail
                                          │
                            L2            │
   R_IN  ●──────────────●───███───●───────│──────●  R_OUT
                        │         │       │
                       [D2]     [C2]      │
                        │         │       │
                        ●─────────●─────● ┼─┐
                                          │ │  R-channel
                                          │ │  ground
                                          │ │  pigtail
                                          │ │
                            R1            │ │
   MIC_IN ●─────────────●──[ ]──●─────────│─│────●  MIC_OUT
                        │         │       │ │
                       [D3]     [C3]      │ │
                        │         │       │ │
                        ●─────────●─────● ┼─┼─┐
                                          │ │ │ Mic-channel
                                          │ │ │ ground
                                          ● ● ●─── pigtail
                                          │
                                          ★  STAR GROUND
                                          │
                                       GND lead → breadboard
```

## Parts checklist before you start

| Qty | Part | Notes |
|---|---|---|
| 2 | Radial inductor (L1, L2) | Same value, ~10–100 µH typical for RFI |
| 1 | Resistor (R1) | Mic Z-match — value matters, see warning at bottom |
| 3 | Ceramic cap (C1, C2, C3) | Small value, e.g. 100 pF–10 nF for RFI bypass |
| 3 | Bidirectional TVS (D1, D2, D3) | E.g. SMAJ5.0CA or P6KE6.8CA, axial DO-15 |
| 7 | Flexible hookup wire, ~10 cm each | 22–26 AWG stranded; ideally three colors: red (signal in), blue (signal out), black (ground) |
| 1 | Bare wire pigtail material | A few cm for internal star-ground joints |
| ~10 cm | Heat-shrink tubing | 2 mm and 3 mm diameters |
| — | Solder, flux, side cutters, helping hands or vise | Standard kit |

**Lead colors I'll use in the rest of this guide** (you can use any colors, but consistency helps when it's done):

- **L_IN, R_IN, MIC_IN** → red (signal entering)
- **L_OUT, R_OUT, MIC_OUT** → blue (signal leaving)
- **GND** → black

## Step 1 — Build channel modules (×3)

Build all three channels identically. The L channel is the example below; repeat for R and Mic, swapping L1→L2→R1 and the appropriate diodes/caps.

### Step 1a: Prepare the inductor
- Bend L1's two leads outward at 90° so they form a "T" with the body.
- Trim each lead to ~10 mm length.
- Tin both lead tips lightly with solder.

### Step 1b: Make the IN-node solder joint
You're combining **3 wires** at one point: L1's left lead, D1's anode lead, and the red `L_IN` flex wire.

- Strip ~5 mm of insulation from one end of the red `L_IN` flex wire and tin it.
- Take D1, bend one of its leads at 90° (D1 is bidirectional, so either lead works).
- Twist these three together: `L1 left lead` + `D1 lead #1` + `red L_IN flex tip`.
- Apply flux, solder thoroughly. The joint should be shiny and bright, no dull "cold" look.
- Slip a 5 mm piece of 2 mm heat-shrink over the joint and shrink it.

```
   red L_IN flex ──┐
                   ├─── solder joint A   ← "IN node"
   D1 lead #1 ─────┤
   L1 left lead ───┘
```

### Step 1c: Make the OUT-node solder joint
Combining **3 wires**: L1's right lead, C1's lead #1, and the blue `L_OUT` flex wire.

- Strip and tin the blue `L_OUT` flex tip.
- Bend one of C1's leads at 90°.
- Twist these three together: `L1 right lead` + `C1 lead #1` + `blue L_OUT flex tip`.
- Solder, heat-shrink as before.

```
   L1 right lead ──┐
                   ├─── solder joint B   ← "OUT node"
   C1 lead #1 ─────┤
   blue L_OUT flex ┘
```

### Step 1d: Make the channel-GND solder joint
Combining **3 wires**: D1's other lead, C1's other lead, and a bare-wire **ground pigtail** (~5 cm of stripped hookup wire, no insulation needed since this stays inside the spider).

- Cut a 5 cm piece of stripped wire — this is the L-channel ground pigtail.
- Twist together: `D1 lead #2` + `C1 lead #2` + `pigtail end`.
- Solder, heat-shrink.

```
   D1 lead #2 ─────┐
                   ├─── solder joint C   ← "channel-GND node"
   C1 lead #2 ─────┤
   GND pigtail ────┘
```

The L channel is now complete. It looks like this when laid flat:

```
                          L1
        red ──A─────────[███]─────────B── blue
              │                       │
             [D1]                   [C1]
              │                       │
              └───────── C ───────────┘
                         │
                         pigtail (loose)
```

**Repeat 1a–1d for the R channel** (using L2, D2, C2, red `R_IN`, blue `R_OUT`, black pigtail).

**Repeat 1a–1d for the Mic channel** (using R1, D3, C3, red `MIC_IN`, blue `MIC_OUT`, black pigtail). Note that R1 is a *resistor*, not an inductor — same procedure, just a different part shape.

### Step 1e: Continuity check (do this before merging!)

Before going to step 2, test each channel module with a multimeter:

- **IN to OUT:** should read **low resistance** (close to 0 Ω for L channels — the inductor's DC resistance, often <1 Ω; for the mic channel it should read R1's value, e.g. 2.2 kΩ if you went with 2k2).
- **IN to channel-GND pigtail:** should read **high resistance / open** (the TVS doesn't conduct at small voltages; the ceramic cap blocks DC).
- **OUT to channel-GND pigtail:** should also read **high resistance / open**.

If any of these is wrong, fix it before you commit to step 2. Once the spider is assembled, the channels are buried under heat-shrink and harder to debug.

## Step 2 — Merge the three pigtails at the star point

This is the single most important joint in the entire spider. **The whole "star ground" concept lives or dies on this one solder joint.**

Combining **4 wires** at one point: the three channel-GND pigtails (L, R, Mic) and the black `GND` flex wire that goes out to the breadboard.

- Bring the three pigtails together so their ends meet at one spot.
- Strip and tin the black `GND` flex wire's tip; add it to the bundle.
- Twist all four ends tightly into one knot.
- Apply plenty of flux. Heat the joint with the iron and feed solder generously — this joint carries all the return current, so it must be a clean, voluminous, low-resistance joint.
- Cover the entire star point with a 10 mm piece of larger heat-shrink (3 mm or 4 mm).

```
   L-channel pigtail ──┐
   R-channel pigtail ──┤
   Mic-channel pigtail ┼─── ★ STAR GROUND ★
   black GND flex ─────┘
                       │
                       (heat-shrunk)
```

After step 2, the spider is electrically complete. It has 7 flex leads coming out:

- 3 red (`L_IN`, `R_IN`, `MIC_IN`)
- 3 blue (`L_OUT`, `R_OUT`, `MIC_OUT`)
- 1 black (`GND`)

## Step 3 — Terminate the flex leads

Each of the 7 leads needs a way to plug into a breadboard hole. Two options:

**Option A — Tinned tips (cheap, simple):**
Strip 5 mm of insulation from the free end of each lead, twist the strands tight, dip in solder. The stiff tinned tip plugs into a breadboard hole. Risk: tips can bend or fall out of the hole over time.

**Option B — Male pin headers (more reliable):**
Cut single-pin male headers from a strip. Solder one to each lead's tip, slip heat-shrink over the joint. The pin plugs in tightly. Highly recommended.

## Step 4 — Final spider continuity check

With everything assembled, verify with the multimeter:

- **Any signal IN to its corresponding signal OUT:** low resistance (inductor DCR or R1 value)
- **Any signal IN/OUT to GND:** high / open (TVS off, cap blocks DC)
- **Any IN to a different channel's IN/OUT:** high / open (channels are isolated)
- **All four leads at the star side measured to GND lead:** the three channel pigtails should be at 0 Ω from GND (all tied to star)

If any of these fail, the failure is most likely a cold solder joint or a swapped lead at one of the 9 internal joints. Most fixable failure: peel back heat-shrink, redo the joint.

## Final physical arrangement

Once tested, you can either:

- **Lay the spider flat** and zip-tie or hot-glue it into a roughly rectangular shape, ~3×4 cm. Leads exit one edge.
- **Coil it into a ball** and shrink one large piece of heat-shrink around the whole thing — the leads stick out like... well, a spider's legs. This is what gave it the name.

Glue or velcro the finished spider to the underside of your breadboard, with the 7 leads coming up through the gap or wrapping around to plug in from above.

## ⚠️ One last thing before you solder anything

I have to flag this again because it'll be ugly to fix after the spider is built: **R1 + C3 form a low-pass filter on the mic line** with corner frequency `f = 1 / (2π·R1·C3)`. You need this corner well above 15–20 kHz so the mic isn't muffled. With R1 = 2k2 (2200 Ω):

| C3 value | Corner frequency | Verdict |
|---|---|---|
| 100 nF | 720 Hz | ❌ Telephone-quality, do not use |
| 10 nF | 7.2 kHz | ⚠️ Audible high-end roll-off |
| 1 nF | 72 kHz | ✅ Good |
| 470 pF | 154 kHz | ✅ Good |
| 100 pF | 720 kHz | ✅ Excellent for RFI suppression |

**For RFI bypass on a mic line with R1 = 2.2 kΩ, C3 should be roughly 100 pF to 1 nF.** Anything 10 nF or larger and your mic will sound dull. Same calculation applies to L1/C1 and L2/C2 — but with inductors instead of resistors, the math is different and the audio path normally tolerates much larger caps because the inductor is a series element with low impedance at audio frequencies. The mic line is the one where C3 picking goes wrong easily.

Verify your actual cap values before you twist anything together — replacing C3 after the spider is heat-shrunk is genuinely annoying.

Want me to also draw a one-page diagram of the breadboard with the finished spider's leads plugged in (showing exactly which column each of the 7 leads goes into)?