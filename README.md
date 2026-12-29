# Flinke Labs Technologies

Independent engineering software publisher developing **offline-first thermofluid and process engineering CAE workstations** with zero telemetry.

[Official Portal](https://flinkelabstechnologies.github.io/) · [Technical Briefs](https://flinkelabstechnologies.github.io/articles/) · [GitHub Benchmarks](https://github.com/flinkelabstechnologies/thermofluid-benchmarks) · [Google Play Store](https://play.google.com/store/apps/details?id=com.flinkelabs.thermofluid) · [LinkedIn](https://www.linkedin.com/company/flinkelabs) · [Privacy Policy](https://flinkelabstechnologies.github.io/privacy-policy.html) · [EULA (v1.1)](https://flinkelabstechnologies.github.io/eula.html)

---

## Flinke Thermofluid Studio v1.0.0 — Foundation Suite

Application ID: `com.flinkelabs.thermofluid` · Language: Scientific British English (`en-GB`) · Platforms: Android (Google Play Store) & Windows Desktop (planned Microsoft Store release).

| Module | Engineering Scope | Core Standards & Formulations |
| :--- | :--- | :--- |
| **MOD-01 · Water & Steam** | Thermodynamic, transport, and academic studio across 28 continuous properties, `T–s` / `h–s` / `log p–h` charts, steam tables, steady-flow equipment calculators, and seeded homework generator | `IAPWS-IF97` Regions 1–5, `R12-08` / `R15-11`, `R11-24` (`pKw`), `ASME PTC 6` / `PTC 6A` (wet-region-only Baumann correction), `ASME PTC 19.1` |
| **MOD-02 · Psychrometrics** | Real-gas moist-air solver (5 carrier gases), Mollier `h–x` / psychrometric chart, AHU coil & mixing processes, `B5` cooling tower mode, Lewis psychrometer lab, and thermal comfort evaluation | `ASHRAE RP-1485`, `ISO 2533`, `VDI 4670`, `ASME PTC 23` / `CTI STD-201`, `ISO 7730`, `ASHRAE 55-2023`, `ASHRAE 62.1-2022` |
| **MOD-03 · Thermodynamic Cycles & Flowsheet CAD** | Ideal and air-standard power/refrigeration cycles (Rankine, Brayton, Otto, Diesel, Dual, Atkinson, Miller, Stirling, Carnot, real-fluid VCRS), Gouy–Stodola exergy auditing, 1D/2D optimisation, and **Mode F** steady-flow ideal flowsheet CAD | `BS ISO 14084-2` / `DIN 2481` PFDs, `ANSI/ISA-5.1-2022` & `DIN 2481` controls, `DIN 2403` media colouring, Format A3 exports |

---

## Published Technical Briefs & Verification Benchmarks

- **[Brief 01 — Wet-Steam Turbine Baumann Benchmark](https://flinkelabstechnologies.github.io/articles/wet-steam-turbine-baumann-benchmark/)**: Three-model `IAPWS-IF97` benchmark comparing constant dry efficiency (+3.00% generator output bias), naive global Baumann (false "safe" exhaust quality), and partitioned wet-region-only expansion (`0.040–0.500 bar`, `α ∈ [0.8, 1.2]`, LP reheat proof).
- **[thermofluid-benchmarks Repository](https://github.com/flinkelabstechnologies/thermofluid-benchmarks)**: Reproducible Markdown & LaTeX verification tables and live captures (documentation only; proprietary application source code is not open-sourced).

---

## Architectural Principles

- **100% Offline Execution:** All thermodynamic solvers, diagram renderers, Studio Handbooks, and document exports run locally on the device. The Android release requests no `android.permission.INTERNET`.
- **Zero Telemetry & Zero Ads:** No analytics beacons, advertising SDKs, account walls, or cloud transmission of engineering inputs.
- **Compiled Offline Computational Kernel:** Core thermophysical tables and verification routines execute strictly locally inside a compiled offline kernel.
- **Multi-System Unit Synchronisation:** Consistent conversion across SI (`ISO 80000`), US Imperial, and British Engineering unit systems.
- **Embedded Offline Handbooks:** Three built-in Studio Handbooks with offline diagrams covering `MOD-01`, `MOD-02`, and `MOD-03` (including Mode F walkthrough guidance).

---

## Contact & Support

- **Technical Errata & Verification Enquiries:** [contact.flinkelabs@gmail.com](mailto:contact.flinkelabs@gmail.com)
- **Publisher Portal:** [https://flinkelabstechnologies.github.io/](https://flinkelabstechnologies.github.io/)
- **Store Channels:** Google Play Store (`com.flinkelabs.thermofluid`)

---

## Analytical Support Notice

Flinke Thermofluid Studio v1.0.0 is provided **"AS IS"** for academic instruction, research, and analytical engineering support only, under [EULA v1.1](https://flinkelabstechnologies.github.io/eula.html). It does not replace professional engineering judgement. Independent code verification by a qualified professional engineer is mandatory prior to detailed design, procurement, or safety-critical use.

© 2026 Flinke Labs Technologies. All rights reserved.
