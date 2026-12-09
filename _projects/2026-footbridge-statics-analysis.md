---
layout: project
title: Footbridge Statics Design
description: Class project with statics and mechanics of solids
technologies:
featured: false   # change to true to always show this project on your home page
image: /assets/images/footbridge.jpg
imagealt: Wooden pedestrian truss footbridge spanning a river in Transylvania, Romania.
---

As part of a class project in ENGRD 2020, I designed footbridge to cross an Ithaca gorge while supporting an applied pedestrian load. The design spans 12 meters and has a 2 meter wide space to walk. It is supported by trusses on the side of the bridge, and pedestrains walk on a large steel deck. I used equilibrium and the method of joints to determine support reactions and internal member forces, then evaluated deck bending stresses and deflection using beam theory and virtual work.

## Bridge Configuration

| Property | Value |
|:---|---:|
| Total span | 12 m |
| Truss height | 2 m |
| Deck width | 2 m |
| Material | Structural steel |
| Yield strength | 250 MPa |
| Young's modulus | 200 GPa |
| Design factor of safety against yielding | 2.0 |
| Allowable normal stress | 125 MPa |
| Total applied load | 30 kN |


## Internal Member Forces

The following values are reported in the calculations PDF for the combined model of the two side trusses.

| Member | Force magnitude (kN) | Sense |
|:---|---:|:---|
| AB | 31.95 | Tension |
| AD | 38.40 | Compression |
| BD | 31.24 | Tension |
| BE | 31.24 | Tension |
| BC | 31.95 | Tension |
| CE | 38.40 | Compression |
| DE | 57.94 | Compression |

Symmetry produces equal vertical support reactions of approximately 38.63 kN at A and C, with no nonzero horizontal support reaction.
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

The main analysis performed here is one of the truss structure, modeled as two force members connected by ideal pins. Additionally some other design failure modes were analyzed in order to gather information about possible deflection. The design process consisted of picking a reasonably small truss structure without adding unnecesairy two-force members. Then the material was selected to maximize strength. Following that cross sectional shapes were chosen to minimize weight in the design. I also made sure the bridge has space for people to walk on, and included a deck as a differnt kind of two-force member in my analysis.

The total modeled mass of the bridge, including the steel deck and both side trusses, is approximately 4,817 kg. This gives a self-weight of approximately 47.26 kN, which was added to the 30 kN pedestrian load when performing calculations.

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
