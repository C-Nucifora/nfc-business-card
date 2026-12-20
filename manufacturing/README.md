# Order the NFC card from JLCPCB

These files come from [Main.PcbDoc at c426dc4](https://github.com/C-Nucifora/nfc-business-card/blob/c426dc4aa9752364393953982b00bd0162533f1d/Main.PcbDoc) in Altium Designer 26.12.2. The PCB passed its Altium rules with zero violations and zero waivers. JLCPCB has yet to review the design.

## Before paying

Ask JLCPCB to review U1 and C1. Seven U1 lands measure 0.22 × 0.40 mm. The narrow dimension falls below the [published 0.25 × 0.25 mm minimum SMD pad size](https://jlcpcb.com/capabilities/pcb-capabilities). The nominal gap between the U1 and C1 bodies is 0.90 mm. JLCPCB [recommends 1.00 mm between QFN and 0603 parts](https://jlcpcb.com/help/article/minimum-spacing-for-smd-components).

### Note to send to JLCPCB

> Please confirm you can fabricate and assemble U1 (SOT902-3) with seven 0.22 × 0.40 mm lands and 0.90 mm nominal body clearance to C1. Keep the offset pin 1 paste aperture and leave the centre free of paste. U1 pin 1 faces the lower left and D1 cathode faces the bottom edge when “Tap to open” reads upright. Please confirm before changing the footprint or stencil.

Check stock and minimum quantities for [C1](https://jlcpcb.com/partdetail/749198-GRM188R71E184KA88D/C710926) and [D1](https://jlcpcb.com/partdetail/Kingbright-APHHS1005LSECK_J3PF/C5354976) first. Both may need advance sourcing. If either is short, check [JLCPCB’s sourcing options](https://jlcpcb.com/help/article/how-to-use-jlcpcb-global-sourcing-parts-service) before accepting a substitute or leaving a part off the board.

## Upload the files

1. Upload [NFC-Business-Card-Gerbers.zip](NFC-Business-Card-Gerbers.zip) intact to the [PCB quote page](https://jlcpcb.com/). For bare boards this is the only upload.
2. For assembled cards, enable **PCB Assembly** on the **top side only**. Upload [BOM.csv](BOM.csv) and [CPL.csv](CPL.csv) separately when prompted. Each board uses one U1, one C1, one R1 and one D1. The antenna is etched copper.
3. Select [Confirm Parts Placement](https://jlcpcb.com/help/article/how-to-check-and-confirm-parts-placement-before-assembly) and review the positions below before releasing the order.

| Setting | Selection |
| --- | --- |
| Board | Single PCB, FR-4, two layers, 85 × 53 mm, 3 mm corner radius |
| Copper | 1 oz on both layers |
| Thickness | 1.6 mm for a regular-thickness prototype |
| Solder mask and legend | Black mask and white silkscreen on both sides |
| Vias | Tented on both sides |
| Assembly and finish | Economic PCBA, top only, lead-free HASL, subject to U1 approval |
| Order number | Choose removal to keep the artwork clear |

**Thickness matters.** The Altium stack models about 0.4 mm including copper and mask. The Gerbers specify the planar geometry. Select thickness in the quote. The suggested 1.6 mm build suits [JLCPCB’s black two-layer Economic assembly options](https://jlcpcb.com/capabilities/pcb-assembly-capabilities) and differs from the model. Check NFC range and wallet fit on a prototype before a larger run.

## Check the preview

View the component side with **Tap to open** upright. The CPL uses the lower-left board origin, millimetres and Altium’s counterclockwise angles. [JLCPCB’s zero angle can differ](https://jlcpcb.com/help/article/pcb-assembly-faqs-part-2). Check the actual pins against the silkscreen.

| Part | JLCPCB part | Position and orientation |
| --- | --- | --- |
| U1 | [C2905792](https://jlcpcb.com/partdetail/NxpSemicon-NT3H2211W0FHKH/C2905792) | Leftmost. Pin 1 (LA) sits at the lower-left corner mark. Pin 7 (VOUT) is upper left. |
| C1 | [C710926](https://jlcpcb.com/partdetail/749198-GRM188R71E184KA88D/C710926) | Vertical, between U1 and R1. |
| R1 | [C114877](https://jlcpcb.com/partdetail/RC0402FR-07470RL/C114877) | Horizontal, between C1 and D1. |
| D1 | [C5354976](https://jlcpcb.com/partdetail/Kingbright-APHHS1005LSECK_J3PF/C5354976) | Rightmost. Cathode (pin 1, GND) at the bottom bar. Anode (pin 2) at the top. |

The nearest copper pads are 0.20 mm apart on D1 and 0.28 mm apart on U1. Both exceed the [0.13 mm minimum pad spacing for black mask bridges on 1 oz copper](https://jlcpcb.com/capabilities/pcb-capabilities). The narrowest gap between the exported mask openings is 0.18 mm.

The ZIP contains one closed outline (`Main.GM1`, renamed from Altium’s `Main.GM`), both copper, mask and silkscreen layers, top paste and an Excellon drill file. Check for two 0.3048 mm plated holes aligned with the bottom return trace, 14 top paste openings and no bottom mask openings. The name should read normally when viewed from the bottom. The 0.14 mm U1 corner mark and small reference labels are near or below [JLCPCB’s legend limits](https://jlcpcb.com/capabilities/pcb-capabilities) and may lose detail.

After assembly, write the [portfolio URL as an NDEF URI](../README.md#how-it-works). Verify the destination opens on a signed-out phone before locking any tag. Test the LED and read range on a physical card.
