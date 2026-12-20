# NFC business card

An 85 × 53 mm PCB business card designed to open [Christian Nucifora’s portfolio](https://christiannucifora.com) when tapped with an NFC phone. The front shows a LiDAR scan from a trackdrive run. The dashed arrow traces the car’s path between the cones.

| Front | Component side |
| --- | --- |
| ![LiDAR point cloud, path and tap cue](docs/front.png) | ![Antenna coil, NFC prompt and components](docs/back.png) |

Both views are Altium renders. The board passed Altium’s design rule check with zero violations and zero waivers. NFC range, LED brightness and silkscreen legibility still need testing on a physical board.

## How it works

The five-turn copper loop connects to an NXP NT3H2211 NFC tag. The tag draws energy from the reader’s field and can power the red indicator LED through a 470 Ω resistor. No battery or separate microcontroller is required.

To set up a built card, write an NDEF URI record containing `https://christiannucifora.com` to the tag. The tap prompt is printed on both sides.

## Open the design

Open [NFC Business Card.PrjPcb](NFC%20Business%20Card.PrjPcb) in Altium Designer. The project was checked in version 26.12.2.

- [Main.SchDoc](Main.SchDoc) contains the schematic.
- [Main.PcbDoc](Main.PcbDoc) contains the two-layer board, rounded outline, antenna and silkscreen. The name and LiDAR artwork are on Bottom Overlay. The components and centred tap prompt are on the top side.
- [Main.SchLib](Main.SchLib) and [Main.PcbLib](Main.PcbLib) contain the local symbols and footprints.

## Fabrication

Specify **black solder mask and white silkscreen on both sides** when ordering. The colours in Altium control the 3D preview. Select the colours separately in the fabricator’s order form and include both silkscreen layers in the fabrication export.

The design uses nominal 1 oz copper on both layers. The smallest pad gap is 0.20 mm at the LED (D1). The closest pads on the NFC tag (U1) are 0.28 mm apart. Both exceed [JLCPCB’s 0.13 mm minimum for a black solder mask bridge on 1 oz copper](https://jlcpcb.com/blog/basic-design-of-solder-mask).

Generate the fabrication files from the PCB document and check the manufacturer’s preview before ordering. Confirm the front lettering reads correctly when viewed from the bottom of the board.
