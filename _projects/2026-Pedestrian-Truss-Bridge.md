---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 — Statics and Mechanics of Materials
technologies:
featured: false
image: # Add the project image path under /assets/images/.
imagealt: # Describe the project image once added.
---

## Introduction

This project required me to design a light weight pedestrian bridge across a narrow gorge. I began by researching truss layouts. As my goal was to create a small bridge with low mass, I settled on a Warren truss, which requires minimal materials and is efficient for short spans [1]. Once I had settled on the Warren truss, I evaluated 4-panel, 6-panel, and 8-panel designs, fixing truss height, material, and crossectional shape. I applied an identical load to the 3 designs and calculated the minimum mass each truss would need to be, based off of buckling for members in compression (long thin structural steel members in compression will almost always buckle before reaching yeild stress) and yield stress for members in tension. The six-panel design was selected due to being the lightest. I then conducted the same analysis process on 3 6-panel designs, comparing truss heights of 2m, 2.5m, and 3m. The lightest design after these analyses was a 6-panel Warren truss with a height of 2m.

With my overall geometry selected, I researched materials and settled on structural steel due to its high load bearing capacity [2]. For the cross-sectional area I selected a solid circle. Circular cross-sections minimize exposed surface area, thus making truss members more resistant to environmental effects such as ice build-up (a common problem in Ithaca), and leading to a longer lasting bridge [3].

Once my materials and all geometries were selected, I sized each member of the truss independantly, to find the member radii that yielded safety of 3 for each member (buckling for compression members and yield stress for tension members), assuming a maximum and uniformly distributed load of 30kN and a weightless truss. I then calculated the mass of each truss and added the additional load to each of the nodes and did a thourough factor of safety analysis. For each compression member I calculated the yield stress and buckling factor of safey, and for each tension member I calculated the yield stress factor of safety. I then verified that every factor of safety was greater than the minimum factor of safety (2).

Finally, I used the the unit load method to determine the vertical deflection of each node was below the minimum of 25mm.

## Design Requirements and Assumptions

| Parameter | Requirement |
| --- | --- |
| Bridge Span | 12 m |
| Truss height | 2.0-3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | planar, pin-jointed truss |

### Assumptions:
- Pedestrian load is applied uniformly
- Bridge is supported by two identical longitudinal trusses
- Identical loading on both trusses
- Straight members
- Idealized pin joints

## Initial Design Research

<img src="{{ '/assets/images/pratt-howe-warren.png' | relative_url }}" alt="Comparison of Pratt, Howe, and Warren truss configurations" style="display: block; width: 90%; max-width: 90%; height: auto; margin: 1rem auto;">

After researching different truss designs, I selected the Warren truss for its efficient use of material. Unlike Pratt and Howe trusses, the traditional Warren truss does not require vertical members. Since the goal of this project is to design a small, lightweight bridge, minimizing the complexity and the number of members makes the Warren truss a good starting point. [1]

## Preliminary Design Comparison

Each design was constructed in truzme.com where I could visualize the truss and analyze member lengths.

<img src="{{ '/assets/images/base-6panel-truss.png' | relative_url }}" alt="Base six-panel Warren truss model" style="display: block; width: 85%; max-width: 85%; height: auto; margin: 1rem auto;">

### Evaluated configurations

<img src="{{ '/assets/images/4-6-8-panel.png' | relative_url }}" alt="Comparison of four-, six-, and eight-panel Warren truss configurations" style="display: block; width: 85%; max-width: 85%; height: auto; margin: 1rem auto;">
*4-panel Warren: 15 members, 6-panel Warren: 23 members, 8-panel Warren: 31 members*

### Panel Comparison: Fixed Comparison Parameters
 
| Truss height | 2.5 m |
| Cross-sectional shape | solid circle |
| Vertical load | 30 kN |
| Material | Structural Steel |

### Panel Comparison: Analysis

An evenly distributed load of 15kN was applied to the trusses by placing a load on each node corresponding to the amount of the bridge that node supports. This is why the two nodes on the end have half the load of the central nodes.

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/prelimnary%20loaded%204panel.png' | relative_url }}" alt="Preliminary four-panel Warren truss with applied nodal loads" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Four-panel Warren truss with preliminary loading.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/preliminary%20loaded%206panel.png' | relative_url }}" alt="Preliminary six-panel Warren truss with applied nodal loads" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Six-panel Warren truss with preliminary loading.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/preliminary%20loaded%208panel.png' | relative_url }}" alt="Preliminary eight-panel Warren truss with applied nodal loads" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Eight-panel Warren truss with preliminary loading.</em></figcaption>
</figure>

Using this software I was able to find the internal loads and reaction forces for all members in the 3 trusses. This could be manualy solved using force and moment balancing and the method of joints (example below).

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/sample%20method%20of%20joints-5.jpg' | relative_url }}" alt="Sample method-of-joints calculation for the truss" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Sample method-of-joints calculation.</em></figcaption>
</figure>

I selected a circular solid member cross-section and structural steel member material to fix material properties in my comparison. Using member length, member load, and the properties of solid circular structural steel members, I was able to calculate the minimum volume and mass that each member would have to be to support the 15kN load. For members in compression this was determined based on buckling, while for members in tension this was determined based on yield stress.
- Required volume for compression members was calculated using the formula $$V_{\min} = \pi L\sqrt{\frac{4PL^2}{\pi^3 E}}$$
- Required volume for tension members was calculated using the formula $$V_{\min} = \frac{\lvert P \rvert L}{\sigma_y}$$
- Required mass was calculated using the formula $$m = \rho V$$

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/prelim%204%20panel%20analysis.png' | relative_url }}" alt="Preliminary analysis of the four-panel Warren truss" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Four-panel Warren truss preliminary analysis.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/prelim%206%20panel%20analysis.png' | relative_url }}" alt="Preliminary analysis of the six-panel Warren truss" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Six-panel Warren truss preliminary analysis.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/prelim%208%20panel%20analysis.png' | relative_url }}" alt="Preliminary analysis of the eight-panel Warren truss" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Eight-panel Warren truss preliminary analysis.</em></figcaption>
</figure>

With all other parameters fixed, a 6-panel truss is the lightest design, and it thus selected for this project.

### Height Comparison: Analysis

The same analysis was performed with panel count fixed to 6, and truss heights of 2m, 2.5m, and 3m were compared.

#### 2 m Truss Height

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202m.png' | relative_url }}" alt="2 m Warren truss height comparison" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2 m truss height — comparison model.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202m%20data.png' | relative_url }}" alt="2 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2 m truss height — analysis data.</em></figcaption>
</figure>

#### 2.5 m Truss Height

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202.5m.png' | relative_url }}" alt="2.5 m Warren truss height comparison" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2.5 m truss height — comparison model.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202.5m%20data.png' | relative_url }}" alt="2.5 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2.5 m truss height — analysis data.</em></figcaption>
</figure>

#### 3 m Truss Height

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%203m.png' | relative_url }}" alt="3 m Warren truss height comparison" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>3 m truss height — comparison model.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%203m%20data.png' | relative_url }}" alt="3 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>3 m truss height — analysis data.</em></figcaption>
</figure>

## Detailed Truss Geometry and Loading Analysis

[Add the dimensioned geometry, joint and member labels, loading diagram, support reactions, and member forces. Include a representative method-of-joints hand calculation.]

<!-- Figure format used by this portfolio:
![Description of figure]({{ '/assets/images/filename.png' | relative_url }})

*Figure 1. Figure caption.*
-->

## Material Selection and Member Sizing

[Document the selected material properties, cross sections, member dimensions, and yielding and buckling checks.]

## Self-Weight Analysis

[Calculate structural mass, distribute member weights to the joints, and present updated member forces and factors of safety.]

## Vertical Deflection Analysis

[Document the deflection calculation and verify the maximum vertical deflection against the allowable limit.]

## Final Design

[Add the final drawing, member sizes, total mass of both longitudinal trusses, and verification of the design requirements.]

## Engineering Discussion

[Discuss design tradeoffs, refinements, limitations, and recommendations.]

## References

[List the sources used for research, material properties, and analysis.]
