# DE-9 mechanical interface

Research date: 2026-11-23. This is a desk survey gathered in one pass from
standards and manufacturer drawings; it has not been double-checked and
nothing was measured on a real PC. Items marked "inferred" are reasoning
from the drawings, not dimensions printed on them.

The question: how does a flat PCB with no D-sub connector plug onto the
male DE-9 COM port of a PC, held by the port's two jack-screw standoffs,
with sockets that accept the port's pins?

## Summary

* **A flat board cannot reach the pins with flush or low-profile sockets.**
  The pin tips sit below the rim of the port's D-shaped metal shell, and
  the rim sits at or above the tops of the jack-screw standoffs.
* **The sockets must hang about 5 mm below the board, inside the shell.**
  That is the shape of a female D-sub contact.
* **No true surface-mount single-pin socket was found that does this at
  the DE-9's 2.74 mm pitch.** The part that fits is a turned receptacle
  with a solder tail (Mill-Max 3450), which is through-hole. This conflicts
  with the requirement for surface-mount sockets and needs the user's call.
* **The board needs about 1 mm of spacer on each standoff** so that it
  clears the shell rim (inferred; depends on the machine).
* **Screws are #4-40 UNC**, 24.99 mm apart.

## Sources

* [MIL] MIL-DTL-24308G:
  <https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/5985/mil-dtl-24308.pdf>
* [MIL/24] MIL-DTL-24308/24H (plug, PWB type), figure 1 and table:
  <https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/2587/m24308%2024.pdf>
* [Kycon-K22X] K22X-E9P-N, a right-angle male of the kind fitted to PC
  motherboards: <https://www.kycon.com/Pub_Eng_Draw/K22X-E9P-N.pdf>
* [Kycon-JSX] JSX-1000 hex jack screw:
  <https://www.kycon.com/Pub_Eng_Draw/JSX-1000.pdf>
* [Conec] 163A19249X male right-angle:
  <https://conec.com/catalog/en/download/download/drawing/163A19249X_0.pdf>
* [Amphenol] ICC D-sub brochure, page 8:
  <https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/6257/io_dsub_brochure.pdf>
* [Harting] D-sub catalogue, pages 05.04 and 05.06:
  <https://docs.rs-online.com/7723/A700000014533099.pdf>
* [Mill-Max] receptacle catalogue, page 181:
  <https://www.mill-max.com/sites/default/files/external/catalog/2021-02/153M-201M.pdf>
* [Harwin-S9131]
  <https://content.harwin.com/asset/2b20bf72-0a73-466a-92b3-78da0d061f63/DRG-02703-Technical-Drawing-Datasheet-S9131R-pdf.pdf>
* [Harwin-H3182]
  <https://content.harwin.com/asset/8af3157e-7ccc-40a5-bb09-5374f93edf2d/DRG-00256-Technical-Drawing-Datasheet-H3182-pdf.pdf>
* [Harwin-S9091]
  <https://content.harwin.com/asset/d28f74db-06c6-4226-8fdc-6d6c1e238dad/DRG-02359-Technical-Drawing-Datasheet-S9091R-pdf.pdf>

## Male DE-9 geometry

| Item | Value | Source and drawing label |
|---|---|---|
| Pin diameter | 0.99–1.04 mm | [MIL] fig. B-2 ".041/.039 DIA"; [MIL/24] note 3 "Pin diameter .041/.039 (1.04/0.99 mm)" |
| Pin pitch within a row | 2.743 mm (.108 in) | [MIL] fig. A-1; [Conec] "2,74 ±0,1"; [Harting] "4 x 2.74 = 10.96". [Kycon-K22X] shows "2.77 Typ." |
| Row to row | 2.84 mm (.112 in) | [MIL] fig. A-1 ".112"; [Conec] "2,84 ±0,1" |
| Offset between rows | 1.37 mm (.054 in) | [MIL] fig. A-1; [Conec] "1,37 ±0,1"; [Kycon-K22X] "1.385 Typ." |
| Contact position tolerance | within a 0.13 mm circle | [MIL] A.4.1.1 d: "located on TP within a .005 (0.13 mm) diameter circle" |
| Jack-screw centres | 24.99 mm, on the horizontal centreline | [MIL/24] dim C .979–.989; [Conec] "24,99 +0,13/−0,12"; [Kycon-K22X] "24.99 ±0.25" |
| Shell outside | 16.79–17.04 × 8.23–8.48 mm | [MIL/24] dims B, D; [Conec]; [Kycon-K22X] 16.92 ±0.25 × 8.36 |
| Shell height above flange front | 5.82–6.1 mm | [MIL/24] dim G .229–.238; [Amphenol] "5.90 −0/+0.15"; [Conec] "6 +0,12/−0,18"; [Kycon-K22X] "6.1" |
| Pin tip height | at most 5.59 mm (".220 MAX") | [MIL/24] fig. 1 config. 1. Read from a low-resolution figure; the datum is taken to be the flange front face. **Not confirmed.** |
| Full-diameter pin length | at least 4.04 mm | [MIL/24] note 9: ".159 (4.04 mm) minimum full pin diameter extension (sizes 1 and 2)". Same datum caveat. |
| Mated flange-to-flange spacing | 6.73 ±0.38 mm; DIN 6.4–7.5 mm | [MIL] fig. 2 ".265 ±.015"; [Harting] "Mating conditions as per DIN 41 652: 6,4–7,5" |
| Contact force, size 20 socket | engage at most 5.0 N each (3.3 N average); separate at least 0.19 N | [MIL] table VII |

Not found on any drawing: the shell's inside dimensions (inferred about
16.1 × 7.5 mm), the height of the plastic insert floor (inferred at or
below the flange face), and the pin tip height on a commercial stamped
connector.

## Jack-screw standoffs

| Item | Value | Source |
|---|---|---|
| Thread | #4-40 UNC on PC ports; M3 is an option on some European industrial parts | [Kycon-K22X] "#4-40 UNC Threaded Inserts"; [Conec] "4-40 UNC"; [Harting] "M3 or 4-40 UNC" |
| Hex across flats | 4.75 mm | [Kycon-JSX] "4.75" |
| Hex height | 4.8 mm | [Kycon-JSX] "4.8" |
| Female thread depth | 2.5 mm minimum | [Kycon-JSX] "2.5 Min." |

* On a PC the standoff seats on the I/O shield, so its top is 4.8 mm plus
  the shield thickness above the flange: about 5.0–5.8 mm (inferred,
  assuming a 0.2–1.0 mm shield).
* Screw: #4-40 UNC pan head, 3/16 in (4.76 mm) long for a 1.6 mm board and
  a 1.0 mm spacer, giving about 2.2 mm of thread engagement. A 1/4 in screw
  may bottom out in a 2.5 mm-deep thread.
* Hole: 3.2–3.3 mm. The sockets locate the board on the pins, so the holes
  must absorb the tolerance on the 24.99 mm spacing.

## Stack-up

Heights are above the front face of the port's flange.

| Feature | Height (mm) | Basis |
|---|---|---|
| Insert floor | about 0 or below | inferred |
| End of full-diameter pin | at least 4.04 | [MIL/24] note 9, datum uncertain |
| Pin tip | at most 5.59 | [MIL/24] ".220 MAX" |
| Standoff top | 5.0–5.8 | [Kycon-JSX] 4.8 plus shield (assumed) |
| Shell rim | 5.82–6.1 | drawings |

* The rim is up to 1.1 mm higher than the standoff tops, so a bare board
  lands on the rim, not on the standoffs. Spacers are needed.
* The pin tips are 0.23 mm to about 1.5 mm below the rim. A socket whose
  entry is at the board surface gets no useful insertion.
* A workable socket has its entry 4.5–5.3 mm below the board, a bore at
  least 4.3 mm deep and a body no wider than about 2.3 mm.

Worked example with the Mill-Max 3450 (5.33 mm body, 4.45 mm bore) and the
board's underside spaced to 6.5 mm:

* Socket entry at 6.5 − 5.33 = 1.17 mm.
* Bore bottom at 6.5 − 0.88 = 5.62 mm, which clears the longest pin.
* Engagement 3.3–4.4 mm, on the full-diameter part of the pin.
* Spacer on each standoff about 0.7–1.5 mm.

## Candidate sockets

Neighbouring pins are 2.74 mm apart in a row and 3.15 mm apart diagonally.

| Part | Accepts | Mounting | Fits? | Availability |
|---|---|---|---|---|
| **Mill-Max 3450-0-15-XX-18-XX-04-0** | 0.94–1.09 mm | Solder tail (through-hole) in a 1.09 mm hole; body 1.68 mm, shoulder 2.18 mm, 5.33 mm tall | **Yes.** 0.56 mm between shoulders. Rated 1000 cycles. | Not confirmed at LCSC. About US$0.6–1.3 each (cached listings); DigiKey ED1195-ND |
| Mill-Max 1313-0-15-XX-18-XX-04-0 | 0.94–1.09 mm | Press-fit in a 1.42 mm hole; 1.65 mm head | Probably; seating height unclear from the catalogue | not checked |
| Mill-Max 4401-0-15-XX-18-XX-04-0 | 0.94–1.09 mm | Press-fit in a 2.01 mm hole | Tight: 0.38 mm gap, 0.73 mm web between holes | not checked |
| Mill-Max flush types (0331, 7406, 9354, 3520, 8331, 0332) | 0.94–1.09 mm | Solder in hole, entry at the board surface | No: the pins do not reach | n/a |
| Mill-Max 6628 | 0.94–1.09 mm | Surface-mount, pin parallel to the board | No: only for a board edge-on to the port | not checked |
| Harwin Sycamore S9131-45R / S9141-45R | 0.8–1.3 mm | Surface-mount tabs, barrel in a 2.60 mm hole. 500 cycles; insert at most 3–6 N | No: 0.14 mm web between holes, tabs hit the other row, barrel too short | LCSC C17261809 (S9141-45R), about US$0.78 |
| Harwin H3182-01 | 0.90–1.05 mm | Solder in a 2.00 mm hole | No: 0.07–0.2 mm flange gap, entry only 2.1 mm below the board | LCSC C17597391, about US$0.77 |
| Harwin S9091-46R | 0.8–1.5 mm | Surface-mount, 5.75 × 2.0 mm | No: far too large | not checked |
| TE 1-208778-0 (loose D-sub socket contact with PCB post) | size 20 pin | PCB post | Should fit by design; drawing not retrieved | not checked |

Preci-Dip, Keystone and Chinese equivalents were not covered.

## Alternatives

* **A standard straight female DE-9 PCB connector.** Cheap, stocked at
  LCSC and certain to work, but the board sits 11–12.5 mm from the PC
  instead of about 6.5 mm.
* **A solder-cup female DE-9 straddling the board edge.** The usual dongle
  construction; the board sticks straight out of the port.
* **A board tongue between the pin rows.** The gap is 1.84 mm and the pins
  are too stiff to act as springs. Not recommended.
* **Plated holes with spring fingers.** Fails for the same reason as flush
  sockets.

## Prior art

None found: searches returned only breakout boards that use a real D-sub
connector. This is a negative search result, not proof.

## Not verified

1. Pin tip height and its datum on a real PC connector.
2. Insert floor height and the shell's inside dimensions.
3. Standoff top height on the target machines (sets the spacer thickness).
4. Thread depth of the fitted standoffs (sets the screw length).
5. Mill-Max insertion force; nine contacts could total up to about 45 N at
   the MIL ceiling.
6. LCSC/JLCPCB stock of the 3450, and whether JLCPCB will fit a 5.3 mm
   tailed pin (expect through-hole hand assembly).
7. TE 1-208778-0 dimensions.

Items 1–4 can be settled with calipers on one target machine.

## Surface-mount contacts (second pass, 2026-11-24)

The user ruled out through-hole sockets (2026-11-24) because they make one
side of the board unusable. A second desk search looked for contacts that
are surface-mount only, on the PC-facing side. Same caveats: one pass, not
double-checked, nothing measured. Stock and prices are from LCSC/JLCPCB on
2026-11-24.

### Result

* **The only approach found that is surface-mount only is nine
  spring-loaded (pogo) pins pressing on the pin tips**, with the two jack
  screws providing the clamping force.
* No vertical surface-mount receptacle that fits was found. Mill-Max's
  only surface-mount part for this pin size is horizontal; the 4064 is
  3.96 mm wide (".156 DIA.",
  <https://www.mill-max.com/sites/default/files/external/catalog/2020-09/187.pdf>).
  Preci-Dip, Keystone, TE and Würth catalogues were searched but not read
  page by page.
* 2.54 mm socket strips do not work: the pitch error is 0.203 mm per pin,
  ±0.41 mm at the ends of the five-pin row.
* The one vertical surface-mount female DE-9 found, Harting
  09 55 115 6612 741 (JLCPCB C17341138, stock 0, US$7.30), needs two
  1.8 mm board holes and has captive nuts, so a screw cannot pass through
  to the PC's standoffs. Mated, the board sits about 13.1 mm from the PC's
  flange.
  <https://b2b.harting.com/files/download/PRD/PDF_DS/PDF_DS_09551156612741_EN.pdf>

### Pogo pin candidates

All have a 2.0 mm flat base, 1.5 mm barrel and a 0.9 mm domed plunger.

| Part | LCSC | Stock / price | Free length | Working height (stroke) | Force |
|---|---|---|---|---|---|
| YIYUAN YTC1P-4020-01 | C5221284 | about 3260 / US$0.16 | 6.0 mm | 4.6 mm (1.4) | 100 ±20 g |
| YIYUAN YTC1P-5025-01 | C5221291 | about 3705 / US$0.17 | 7.5 mm | 5.6 mm (1.9) | 100 ±20 g |
| YIYUAN YTC1P-6030-01 | C5221285 | about 2995 / US$0.17 | 9.0 mm | 7.5 mm (1.5) | 100 ±20 g |
| BAT Wireless BWCD-L3W2.0H1.0 | C2988082 | 75100 / US$0.077 | 3.0 mm | not stated (1.0 protrusion) | 100 ±15 g |

* YIYUAN datasheet: "Spring force: 100g±20g at normal working height",
  "Durability: 10,000 cycles(minimum)", "DC 12V; 1.5A Max", "Contact
  resistance: 100 mohm maximum".
  <https://datasheet.lcsc.com/datasheet/pdf/463d33d6e2f9c02c90bffbcde6f8fb06.pdf>
* BAT Wireless datasheet: rated 36 V.
  <https://datasheet.lcsc.com/datasheet/pdf/be88efae0c4d9a11bb29ede94bb9fa40.pdf>
* Spacing: a 2.0 mm base on an assumed 2.2 mm pad leaves 0.54 mm in a row
  and 0.95 mm diagonally. No datasheet gives a recommended pad.
* Clamp force: nine pins is 7–11 N in total.

### Risks

* **Height tolerance.** The gap a pogo pin must bridge varies with
  (standoff height − pin tip height). From the figures above that is a
  1.89 mm spread, which uses the whole stroke of the YTC1P-5025 with no
  margin (inferred; maximum travel is not on the datasheet). The short
  BWCD-L3 covers only about 0.6 mm of spread.
* **Board distance.** The pins with enough stroke put the board 10.8–12.6 mm
  from the PC's flange, no closer than a standard female DE-9. Only the
  short pin gets it to about 7.7 mm.
* **Tip shape.** Stocked parts have domed plungers. Test-fixture practice
  uses concave tips for connector pins (Peak Test: "Concave - 90 degree
  concave tip for probing wire-wrap terminals, connector pins",
  <https://www.peaktest.co.uk/about/product-guides/headstyles>). A dome on
  a rounded pin tip does not self-centre; estimated to hold by friction up
  to about 0.25 mm of misalignment and to slip beyond about 0.4 mm
  (estimate). A concave surface-mount plunger would be a custom order.
* **Voltage rating.** The YIYUAN parts are rated 12 V; legacy ports reach
  ±15 V.
* No published example of pogo pins contacting D-sub pins was found.

### What to measure on real ports

1. Pin tip height and standoff top height on the same port, over several
   machines. Their difference sets the stroke needed.
2. How level the nine tips are within one connector, and the tip shape.
3. Pin position relative to the jack-screw axes.
4. On sample pogo pins: true travel, side play, and contact resistance on
   a real pin with 0.3 mm of deliberate misalignment.

## Pogo pin supply survey (third pass, 2026-12-11)

Two web searches, run 2026-12-10 to 2026-12-11: one over LCSC / JLCPCB, one
over NextPCB / HQ Online and pogo pin makers. Dimensions are in mm and come
from datasheet drawings unless marked. Stock and prices for LCSC parts come
from the jlcsearch.tscircuit.com mirror of the JLCPCB parts database, whose
snapshot date is unknown; treat them as indicative.

### Which pins need a contact

Only five of the nine: 2 (RXD), 3 (TXD), 4 (DTR), 5 (GND), 7 (RTS). Pins 1
(DCD), 6 (DSR) and 8 (CTS) are optional (flow control, or a DTR loop-back for
software that waits for them). Pin 9 (RI) is unused. Pins 2 to 5 are still
four neighbours in one row, so the 2.743 pitch limit on contact width stays.

### Cup, crown or concave tips

A cup tip wider than the 1.0 port pin would centre itself on the pin. None was
found as a stock surface-mount part.

- LCSC / JLCPCB: about 380 single-pin datasheet drawings opened, out of about
  620 pogo parts enumerated (LCSC reports 1,763 in the category, which also
  holds non-pogo pressure contacts). All domed apart from three flat-topped
  parts. The remainder of the category was not reachable.
- Mill-Max, Harwin P70, Same Sky CPG, Cnomax catalogues: domed, flat or
  pointed only on surface-mount spring pins. Mill-Max concave faces are on
  fixed targets, not plungers.
- Mouser's contact probe category has a "Head Type" filter (concave, crown)
  that could not be run; this is the main gap in the search.
- Made to order: Johoty lists "Dome, Flat, Cup, Crown" for surface-mount pins;
  samples from 5 pieces, production minimum 500 to 3,000 per model depending
  on the page, first sample in about 10 days. No price published.
  <https://www.johotypro.com/product/short-pogo-pins/>,
  <https://www.johotypro.com/product/pogo-pin-surface-mounting/>
- Mill-Max custom spring pins: 1,000 piece minimum; a new machined part or
  spring can carry an NRE charge.
  <https://www.mill-max.com/engineering-notebooks/custom-capabilities/faqs>

### Flat or wide plungers in stock

| Part | Source | Tip | Plunger | Base | Free / working / limit | Max travel | Rating | Notes |
|---|---|---|---|---|---|---|---|---|
| Xinyangze YZR0057-24045-03 | LCSC C7429455 | flat top, R0.30 corners | 1.20 | 2.40 | 4.50 / 3.70 / 3.20 | 1.3 | 12 V, 1 A, 70 g | stock 31; 0.34 between bases at 2.743 pitch |
| Mill-Max 2900-1-15-20-75-14-11-0 | Digi-Key | flat, chamfered | 1.06 | 1.83 | 4.50 free (5.00, 5.51, 5.99 variants) | 1.4 | voltage not stated | 877 in stock at Digi-Key China |
| Cnomax CN79315045G | direct | dome | 1.30 | 2.00 | 4.50 free | not stated | 1 A | catalogue table only, no price |
| Cnomax CN107225068G | direct | dome | 1.50 | 2.50 | 6.80 free | not stated | 1 A | catalogue table only, no price |

Two other flat-topped Xinyangze parts (C54799716, C5157217) have 2.9 to 3.0
bases and do not fit the pitch.

### Longest-travel domed pins, base 2.0 or less

| Part | Source | Plunger | Base | Free / working / limit | Travel to working / max | Force | Rating |
|---|---|---|---|---|---|---|---|
| Xinyangze YZ206015080R-01 | LCSC C54930037 | 1.00 | 2.00 | 8.00 / 6.00 / 5.60 | 2.0 / 2.4 | not read | 12 V |
| Xinyangze YZ01815090R-01 | LCSC C5157414 | 0.90 | 2.00 | 9.00 / 7.00 / 6.50 | 2.0 / 2.5 | 100 g | 12 V |
| Xinyangze YZ02515120R-02 | LCSC C54799707 | 0.90 | 2.00 | 12.00 / 10.00 / 9.50 | 2.0 / 2.5 | 120 g | 12 V |
| Xinyangze YZ01715085R-03 | LCSC C54799705 | 0.90 | 2.00 | 8.50 / 6.80 / 6.30 | 1.7 / 2.2 | 120 g | 12 V |
| YIYUAN YTC1P-5025-01 | LCSC C5221291 | 0.90 | 2.00 | 7.5 / 5.6 | 1.9 to working | 100 g | 12 V |
| Mill-Max 0913-0-15-20-77-14-11-0 | Digi-Key | 1.07 | 1.83 | 7.32 free | 1.14 mid / 2.29 max | 60 gf mid | voltage not stated |

The Mill-Max 0913 dimensions were read from a low-resolution catalogue image
and need checking against the drawing. Xinyangze lists surface-mount pins with
a 2.0 base at free heights from 2.0 to 13.0; the full list is in the session
notes, not reproduced here.

### Voltage rating

Xinyangze, YIYUAN, CHIN-BAN, Kinghelm and nearly all Same Sky CPG pins are
rated 12 V DC. Stated higher: BAT Wireless BWCD series (30 V on the drawing,
36 V in the spec table of C2988082; L3.5 to L6.5 are LCSC C2826546 to
C2826552, working heights not stated) and Same Sky CPG-01-SMT-TR (36 V, 1.0
full stroke). Mill-Max, Harwin and Cnomax publish no voltage in the pages read.

### NextPCB sourcing

NextPCB turnkey assembly sources "via HQ Online and global distributors
(Digi-Key, Mouser, Element14)"; customer-supplied parts are accepted.
<https://www.nextpcb.com/pcb-assembly-capabilities>. HQ Online's own search
returned no usable pogo pins, so for a NextPCB build the pins would be a
distributor part number (Mill-Max, Harwin, Same Sky) or bought direct and
consigned. Whether NextPCB machine-places loose pogo pins was not established.

### Not verified

- Live LCSC stock and price for every part above.
- Roughly two thirds of the LCSC category, and Mouser's head-type filter.
- Stroke for Cnomax and Johoty pins; tip shape of Johoty's listed parts.
- Maker sites not reached: Xinyangze (expired certificate), Top-Link, XKB,
  Preci-dip, Smiths Interconnect, INGUN, Feinmetall.
