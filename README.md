# MX_V2i
Independent modular keyboard switch footprints

![Banner](#)

## About
This is a variant of my [MX_V2 keyswitch library](https://github.com/ai03-2725/MX_V2) which focuses on modularity.  
While the regular variant focuses on manual placement with defined outer bounds and stabilizers hardcoded into the footprints, this variant simplifies everything down into just the keyswitch pads and individual stabilizer mounts for use with automated footprint-placers which can support arbitrary keysizes.  

Created for powering the [ai03 Keyboard Planner](https://github.com/ai03-2725/kb-planner)'s built-in PCB generation functions.  

## Supported keyswitch types
- Typical MX
  - Soldered
  - Hotswap
- Alps SKCM/L
  - Soldered
  - MX/SKCM Hybrid
- Kailh Choc V1
  - Soldered
  - Hotswap
- Kailh Choc V2
  - Soldered
  - Hotswap
- Gateron Low-Profile 2.0
  - Soldered, oval pads (datasheet spec)
  - Soldered, round pads
  - Hotswap
- Gateron Low-Profile 3.0
  - Soldered
  - Hotswap
- Omron B3G(-S)
- Hi-Tek 725

## Stabilizer footprints
- MX PCB-mount
- Choc V1
- Choc V2 PCB screw-in
- Choc V2 plate-mount, Variant A (the type sold by Keeb-On and Moimate)
- Choc V2 plate-mount, Variant B (the type sold by Keebio; the type used in the UHK80 and Lofrees)

## Conventions
- Through-hole footprints are switch-side top, solder-side bottom; pads are numbered leftside 1
- SMT footprints are socket-side top, switch-side bottom; pads are numbered rightside 1 (to match the above when flipped to their correct side)
- Switch/stabilizer orientation generally follows datasheet spec or common practice
- Through-hole pads have soldermask covering on the topside to prevent excessive solder creepage to under the switch (and to make the topside mask prettier)

## Credits
- [Keebio-Parts.pretty](https://github.com/keebio/Keebio-Parts.pretty) (MIT License) — Reference dimensions for `Choc-V2-Stabilizer-PlateMountB-Clearance.kicad_mod` and `Gateron-LP-Stabilizer-Clearance.kicad_mod`
- [Salicylic-acid3/KiCAD_FootPrint](https://github.com/Salicylic-acid3/KiCAD_FootPrint) (MIT License) — Reference dimensions for `Choc-V1-Stabilizer-Clearance.kicad_mod`, `Choc-V2-Stabilizer-PCBMount.kicad_mod`, and `Choc-V2-Stabilizer-PlateMountA-Clearance.kicad_mod`

## License
This library is licensed under the [MIT License](LICENSE).  
See [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md) for upstream license notices and attributions.
