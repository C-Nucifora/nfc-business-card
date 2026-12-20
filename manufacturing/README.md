# Order the NFC card from JLCPCB

Altium Designer 26.12.2 generated the fabrication and placement data from [Main.PcbDoc at 2d8f842](https://github.com/C-Nucifora/nfc-business-card/blob/2d8f842d5b3a58a0c70b743617f0ae3bef46ea27/Main.PcbDoc). The board passed Altium's design rule check with zero violations and zero waivers. A prototype still needs testing.

## Upload the files

1. Upload [NFC-Business-Card-Gerbers.zip](NFC-Business-Card-Gerbers.zip) intact to the [PCB quote page](https://jlcpcb.com/). For bare boards this is the only upload.
2. For assembled cards, enable **PCB Assembly** on the **top side only**. Upload [BOM.csv](BOM.csv) and [CPL.csv](CPL.csv) separately when prompted. Each board uses one U1, one C1, one R1 and one D1. The antenna is etched copper.
3. Select [Confirm Parts Placement](https://jlcpcb.com/help/article/how-to-check-and-confirm-parts-placement-before-assembly) and review the positions below before releasing the order.

| Setting | Selection |
| --- | --- |
| Board | Single PCB, FR-4, two layers, 85 × 53 mm, 3 mm corner radius |
| Copper | 1 oz on both layers |
| Thickness | 1.6 mm |
| Solder mask and legend | Black mask and white silkscreen on both sides |
| Vias | Tented on both sides |
| Assembly and finish | [Economic PCBA](https://jlcpcb.com/capabilities/pcb-assembly-capabilities), top only, lead-free HASL |
| Order number | Remove the order number to keep the QR code and artwork clear |

Check stock and minimum quantities at checkout, particularly for U1. C1 is a CCTC 180 nF, 50 V, X7R capacitor with ±10% tolerance in a 0603 package. D1 is the low-current Kingbright red LED rated at 2 mA. Check brightness at low current before substituting another LED.

## Check the preview

View the component side with **Tap or scan** upright. The CPL uses the lower-left board origin, millimetres and Altium's counterclockwise angles. [JLCPCB's zero angle can differ](https://jlcpcb.com/help/article/pcb-assembly-faqs-part-2). Check the actual pins against the silkscreen.

| Part | JLCPCB part | Position and orientation |
| --- | --- | --- |
| U1 | [C2905792](https://jlcpcb.com/partdetail/NxpSemicon-NT3H2211W0FHKH/C2905792) | Leftmost. Pin 1 (LA) sits at the lower-left corner mark. Pin 7 (VOUT) is upper left. |
| C1 | [C2760543](https://jlcpcb.com/partdetail/CCTC-TCC0603X7R184K500CT/C2760543) | Vertical, between U1 and R1. |
| R1 | [C114877](https://jlcpcb.com/partdetail/RC0402FR-07470RL/C114877) | Horizontal, between C1 and D1. |
| D1 | [C5354976](https://jlcpcb.com/partdetail/Kingbright-APHHS1005LSECK_J3PF/C5354976) | Rightmost. Cathode (pin 1, GND) at the bottom bar. Anode (pin 2) at the top. |

The ZIP includes the outline, both copper layers, both solder masks, both silkscreens, top paste and an Excellon drill file. The outline file is Altium's `Main.GM` renamed to `Main.GM1`. Check for two 0.3048 mm plated holes on the bottom return trace, 14 top paste openings and no bottom mask openings. The name should read normally when viewed from the bottom.

The QR code sits to the right of the prompt. It measures 21.46 mm square, including a 2.32 mm white border on all four sides. The dark squares are black solder mask showing through gaps in the white silkscreen. Keep the whole border clear. The code decoded to `https://christiannucifora.com` from both the Gerber preview and the Altium render.

## Footprint and clearance checks

U1 uses a modified NXP SOT902-3 footprint. Seven copper lands measure 0.25 × 0.43 mm to meet [JLCPCB's minimum pad width](https://jlcpcb.com/capabilities/pcb-capabilities). Pin 1 retains its 0.32 × 0.40 mm land and offset paste opening. All eight paste openings measure 0.27 × 0.45 mm. Leave the centre free of paste.

| Measurement | Verified value |
| --- | --- |
| U1 to C1 nominal body gap | 1.25 mm, above the [1.00 mm recommendation](https://jlcpcb.com/help/article/minimum-spacing-for-smd-components) |
| Minimum copper pad gaps | 0.25 mm at U1 and 0.20 mm at D1 |
| Narrowest solder mask bridge | 0.18 mm |
| U1 corner mark and reference labels | 0.16 mm mark, 1.00 mm text height and 0.15 mm strokes |

The Altium clearance rule for U1 pads against one another and the ground and VOUT tracks is 9.75 mil (about 0.248 mm). The general clearance remains 10 mil (0.254 mm).

## After assembly

Write the [portfolio URL as an NDEF URI](../README.md#how-it-works). On a signed-out phone, scan the printed QR code and tap the card. Check that both open the portfolio before locking any tag. Test the LED, read range and wallet fit before ordering a larger batch.
