---
layout: project
title: Footbridge Statics Analysis
description: Class project with statics and mechanics of solids
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/footbridge.jpg
imagealt: Wooden pedestrian truss footbridge spanning a river in Transylvania, Romania.
---

As part of a class project in ENGRD 2020, I analyzed a steel truss footbridge under its own weight and an applied pedestrian load. The design spans 12 m and uses a 2 m wide deck supported by two side trusses. I used equilibrium and the method of joints to determine support reactions and internal member forces, then evaluated deck bending stresses and deflection using beam theory and virtual work.

## Bridge Configuration

| Property | Value |
|:---|---:|
| Total span | 12 m |
| Truss height | 2 m |
| Deck width | 2 m |
| Deck thickness | 15 mm |
| Diagonal member length | 3.606 m |
| Square hollow section outer dimensions | 200 mm x 200 mm |
| Hollow section wall thickness | 5 mm |
| Material | Structural steel |
| Yield strength | 250 MPa |
| Young's modulus | 200 GPa |
| Design factor of safety against yielding | 2.0 |
| Allowable normal stress | 125 MPa |
| Total applied load | 30 kN |

The truss model has lower joints A, B, and C at 0, 6, and 12 m, with upper joints D and E at 3 and 9 m. Self-weight and the applied load are represented as equivalent joint loads for the truss analysis.

## Internal Member Forces

The following values are reported in the calculations PDF for the combined model of the two side trusses.

| Member | Force magnitude (kN) | Loading |
|:---|---:|:---|
| AB | 31.95 | Tension |
| AD | 38.40 | Compression |
| BD | 31.24 | Tension |
| BE | 31.24 | Tension |
| BC | 31.95 | Tension |
| CE | 38.40 | Compression |
| DE | 57.94 | Compression |

Symmetry produces equal vertical support reactions of approximately 38.63 kN at A and C, with no horizontal support reaction under the modeled vertical loading.

## Bending and Deflection Results

| Quantity | Reported result |
|:---|---:|
| Maximum deck bending moment | 24.37 kN m |
| Maximum tensile bending stress | 37.20 MPa |
| Maximum compressive bending stress magnitude | 5.96 MPa |
| Maximum local deck deflection magnitude | 3.764 mm |
| Truss displacement magnitude at B | 0.663 mm |
| Sum of deflection magnitudes | 4.427 mm |
| Specified deflection limit | 25 mm |

## Engineering Summary

The upper chord DE carries the largest compressive force, while the lower chords AB and BC carry tension. The reported axial-force and deck bending checks remain below the allowable values based on a factor of safety of 2 against yielding. The sum of the local deck and truss displacement magnitudes is approximately 4.43 mm, below the specified 25 mm limit. These results summarize the coursework model and its yielding and deflection checks; compression-member buckling and connection design would require additional analysis.

## Calculations PDF

The complete handwritten analysis, including free-body diagrams, member forces, shear and bending-moment diagrams, and displacement calculations, is shown below.

<iframe
    src="{{ '/assets/pdfs/footbridge-statics-calculations.pdf' | relative_url }}"
    width="100%"
    height="850"
    style="border: 1px solid #888; border-radius: 6px;"
    title="Footbridge Statics Analysis Calculations">
</iframe>

[Download calculations (PDF)]({{ '/assets/pdfs/footbridge-statics-calculations.pdf' | relative_url }})

---

*Illustrative image credit: [Wooden pedestrian truss bridge over a river in Transylvania (2025)](https://commons.wikimedia.org/wiki/File:Wooden_pedestrian_truss_bridge_over_a_river_in_Transylvania_(2025).jpg) by [Paul Colin Hennig firstdorsal.eu](https://firstdorsal.eu), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Downloaded at 1280 px resolution. The photograph illustrates a footbridge and does not depict the analyzed design.*
