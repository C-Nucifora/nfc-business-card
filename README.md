# NFC business card

An 85 × 53 mm PCB business card designed to open [Christian Nucifora’s portfolio](https://christiannucifora.com) with an NFC tap or a QR scan. The front shows a LiDAR scan from a trackdrive run. The dashed arrow traces the car’s path between the cones.

| Front | Component side |
| --- | --- |
| ![LiDAR point cloud, path and tap cue](docs/front.png) | ![Antenna coil, Tap or scan prompt, portfolio QR code and components](docs/back.png) |

Both views are Altium renders. The board passed Altium’s design rule check with zero violations and zero waivers. NFC range, LED brightness, QR scanning and silkscreen legibility still need testing on a physical board.

## How it works

The five-turn copper loop connects to an NXP NT3H2211 NFC tag. The tag draws energy from the reader’s field and can power the red indicator LED through a 470 Ω resistor. No battery or separate microcontroller is required.

The QR code on the back links directly to `https://christiannucifora.com`. To enable tapping, write the same URL to the NFC tag as an NDEF URI record after assembly.

## Open the design

Open [NFC Business Card.PrjPcb](NFC%20Business%20Card.PrjPcb) in Altium Designer. The project was checked in version 26.12.2.

- [Main.SchDoc](Main.SchDoc) contains the schematic.
- [Main.PcbDoc](Main.PcbDoc) contains the two-layer board, rounded outline, antenna and silkscreen. The name and LiDAR artwork are on Bottom Overlay. Top Overlay carries the “Tap or scan” prompt and QR code on the component side.
- [Main.SchLib](Main.SchLib) and [Main.PcbLib](Main.PcbLib) contain the local symbols and footprints.

## Order from JLCPCB

The [ordering guide](manufacturing/README.md) covers the [Gerber and drill ZIP](manufacturing/NFC-Business-Card-Gerbers.zip), [bill of materials](manufacturing/BOM.csv) and [placement file](manufacturing/CPL.csv). Select 1.6 mm FR-4, black solder mask and white silkscreen on both sides. Assembly goes on the **top** side, opposite the LiDAR artwork.

Check availability for all four parts at checkout. In the placement preview, confirm that U1 pin 1 points towards the lower-left corner mark and the LED cathode sits beside the bottom bar when “Tap or scan” is upright.
