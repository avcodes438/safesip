# SafeSip — Concept Whitepaper

*Working draft. Not for distribution beyond the project team.*

## Problem statement

Drink spiking is a public-safety issue with measurable prevalence on college campuses and in nightlife venues. Existing consumer-grade detection products (test strips, color-changing coasters, modified straws) suffer from poor sensitivity, slow time-to-result, and a narrow target panel — typically only a handful of substances. None integrate with a digital safety net such as automatic alerts to a trusted contact.

## Proposed solution

A pocket-sized device combining:

1. A miniaturized spectroscopic sensor capable of detecting a target panel of common adulterants in beverages.
2. A bluetooth link to a companion mobile app that interprets sensor readings, displays results, and can optionally alert a trusted contact and/or share location if a positive reading is returned.
3. An on-device ML classifier trained on a labeled spectral dataset to discriminate target signatures from drink matrices (alcoholic and non-alcoholic).

## Target panel (initial)

To be defined in consultation with analytical chemistry experts and based on epidemiological data on drink-adulteration drug use. The panel is intentionally not enumerated in this public document.

## Differentiation

| Existing solution | Limitation | SafeSip approach |
|---|---|---|
| Color-change strips/coasters | Single-substance, slow, ambiguous reading | Multi-substance, faster, deterministic readout |
| Smart cup add-ons | Requires specific drinkware | Works with any drink |
| Forensic lab testing | Slow, expensive, not in-the-moment | Real-time, in-the-moment |

## Risks

- **Regulatory.** Any device making safety claims for human consumption likely falls under FDA oversight in the U.S., or an analogous regulator elsewhere. Path to clearance must be defined before shipping.
- **False reassurance.** A negative reading from any consumer device cannot guarantee a drink is safe. Product communications must be careful not to imply otherwise.
- **Adversarial substances.** A target panel is necessarily finite. Novel substances may evade detection.

## Status

Concept. Validated through pitch competitions but not engineered, manufactured, or clinically validated.
