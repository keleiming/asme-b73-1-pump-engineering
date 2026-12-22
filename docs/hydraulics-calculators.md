# Centrifugal Pump Hydraulic Equations & Online Engineering Calculators

This chapter documents the governing engineering equations implemented inside the **[5 Zero-Login Online Centrifugal Pump Engineering Calculators](https://ysmpumps.com/tools/)** hosted on `ysmpumps.com`. All equations follow Hydraulic Institute (ANSI/HI 1.3 & 9.6.1) and ASME B73.1 conventions.

---

## 1. Centrifugal Pump Affinity Laws & Impeller Diameter Trimming

For a constant-speed centrifugal pump undergoing radial lathe trimming from original impeller diameter `D1` to trimmed diameter `D2` (or variable frequency drive speed scaling from `N1` to `N2`), flow `Q`, total dynamic head `H`, and brake horsepower `P` scale ideally as:

```text
Flow Scaling:   Q2 = Q1 * (N2 / N1) * (D2 / D1)
Head Scaling:   H2 = H1 * (N2 / N1)^2 * (D2 / D1)^2
Power Scaling:  P2 = P1 * (N2 / N1)^3 * (D2 / D1)^3
```

### Practical Foundry Lathe-Trim Correction (Specific Speed & Exit Vane Angle)
In real open (`G196`) and reverse-vane (`D Mark III`) chemical impellers, trimming reduces the vane overlap and alters the exit velocity triangle. Consequently, actual head drops slightly faster than `(D2/D1)^2` for trims exceeding 5%:

- **Recommended Maximum Trim Floor**: Never trim below **`0.75 * D_max`** (or the minimum casing cutwater clearance limit specified on the pump curve), as excessive gap between vane tips and the volute tongue increases internal recirculation, radial thrust, and seal-face shaft deflection.
- **Interactive Tool**: Run real-time curve projections and print engineering trim sheets on the **[Pump Affinity Laws & Impeller Diameter Trim Calculator](https://ysmpumps.com/tools/pump-affinity-laws-impeller-trim-calculator/)** (background theory: [Pump Affinity Laws Guide](https://ysmpumps.com/resources/pump-affinity-laws/)).

---

## 2. Altitude-Corrected Net Positive Suction Head Available (NPSHa)

Plants operating at high elevations (such as copper SX-EW and lithium brine operations at `1,500–4,200 m` in Chile, Peru, Mexico, and the US Intermountain West) suffer severe atmospheric pressure reduction that triggers premature impeller eye cavitation if sea-level `10.33 m (33.9 ft)` barometric pressure is mistakenly assumed.

```text
P_atm(z) [kPa] = 101.325 * (1 - 2.25577e-5 * z)^5.25588     (for elevation z in meters)
H_atm [m]      = (P_atm * 1000) / (rho * g)
H_vp  [m]      = (P_vapor * 1000) / (rho * g)
NPSHa [m]      = H_atm + H_static - H_vp - H_friction
```

### Minimum Cavitation Safety Margin Criteria
- **Standard Clean Chemical Liquids**: Require `NPSHa - NPSH3 >= max(1.0 m [3.3 ft], 0.15 * NPSH3)`.
- **High-Energy / Slurry / Boiling Acid Duties**: Require `NPSHa / NPSH3 >= 1.25 to 1.35` to suppress incipient cavitation pitting on passive oxide films (`CF8M`, `CN7M`, `CD4MCu`).
- **Interactive Tool**: Compute barometric derating, vapor pressure head, and cavitation margin ratios on the **[NPSHa Altitude, Vapor Pressure & Cavitation Margin Calculator](https://ysmpumps.com/tools/npsha-cavitation-margin-calculator/)** (see also [NPSH and Cavitation Engineering Guide](https://ysmpumps.com/resources/npsh-and-cavitation/)).

---

## 3. Viscous & Slurry Hydraulic Derating (ANSI/HI 9.6.7)

When pumping viscous fluids (`> 20 cSt`, such as cold sulfuric acid, crude glycerin, FAME biodiesel, or polymer solutions) or high-specific-gravity mineral slurries:

1. **Brake Power Scales Linearly with Specific Gravity (`SG`)**: A pump moving `98% H2SO4 (SG = 1.84)` or `35% gypsum phosphoric slurry (SG = 1.52)` requires `1.84×` or `1.52×` the water-curve shaft power—always size the motor and verify bearing frame shaft torque limits (`STX` vs `MTX` vs `LTX`).
2. **Viscosity Correction Factors (`C_Q`, `C_H`, `C_eta`)**: Above `20 cSt`, viscous boundary drag reduces head and flow while sharply lowering hydraulic efficiency `eta`. Refer to **[Viscosity and Slurry Pump Selection](https://ysmpumps.com/resources/viscosity-and-slurry-selection/)**.

---

## 4. Direct Links to All 5 Browser-Based Engineering Workbenches

| Interactive Engineering Tool | Governing Standard / Dataset | Launch Tool |
| :--- | :--- | :--- |
| **NPSHa Altitude & Cavitation Margin Calculator** | Barometric altitude + vapor pressure + ANSI/HI margin | [Open NPSHa Calculator](https://ysmpumps.com/tools/npsha-cavitation-margin-calculator/) |
| **Pump Affinity Laws & Impeller Trim Calculator** | Speed/diameter scaling + dynamic SVG Q-H curve | [Open Affinity Calculator](https://ysmpumps.com/tools/pump-affinity-laws-impeller-trim-calculator/) |
| **ASTM Cast Alloy Chemical Corrosion Selector** | 10 ASTM foundry alloys × 40 acid/halide/slurry windows | [Open Corrosion Selector](https://ysmpumps.com/tools/chemical-pump-alloy-corrosion-selector/) |
| **ASME B73.1 Envelope & Frame Matcher** | 75 size codes (`AA`–`A120`) & cross-brand drop-in audit | [Open Envelope Matcher](https://ysmpumps.com/tools/ansi-b73-1-dimensional-envelope-frame-matcher/) |
| **223-SKU OEM Part Cross-Reference & BOM Builder** | 104 Goulds 3196 + 119 Durco Mark 3 hyphenated SKUs | [Open 223-SKU BOM Builder](https://ysmpumps.com/tools/ansi-b73-1-oem-part-cross-reference-bom-builder/) |
