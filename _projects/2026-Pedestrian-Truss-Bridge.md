---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 — Statics and Mechanics of Materials
technologies:
featured: false
image: /assets/images/Final%20truss%20layout.jpg
imagealt: Final pedestrian truss bridge layout.
---

## Introduction

This project required me to design a light weight pedestrian bridge across a narrow gorge. I began by researching truss layouts. As my goal was to create a small bridge with low mass, I settled on a Warren truss, which requires minimal materials and is efficient for short spans [1]. Once I had settled on the Warren truss, I evaluated 4-panel, 6-panel, and 8-panel designs, fixing truss height, material, and crossectional shape. I applied an identical load to the 3 designs and calculated the minimum mass each truss would need to be, based off of buckling for members in compression (long thin structural steel members in compression will almost always buckle before reaching yield stress) and yield stress for members in tension. The six-panel design was selected due to being the lightest. I then conducted the same analysis process on 3 6-panel designs, comparing truss heights of 2m, 2.5m, and 3m. The lightest design after these analyses was a 6-panel Warren truss with a height of 2m.

With my overall geometry selected, I researched materials and settled on structural steel due to its high load bearing capacity [2]. For the cross-sectional area I selected a solid circle. Circular cross-sections minimize exposed surface area, thus making truss members more resistant to environmental effects such as ice build-up (a common problem in Ithaca), and leading to a longer lasting bridge [3].

Once my materials and all geometries were selected, I sized each member of the truss independantly, to find the member radii that yielded safety of 3 for each member (buckling for compression members and yield stress for tension members), assuming a maximum and uniformly distributed load of 30kN and a weightless truss. I then calculated the mass of each truss and added the additional load to each of the nodes and did a thourough factor of safety analysis. For each compression member I calculated the yield stress and buckling factor of safey, and for each tension member I calculated the yield stress factor of safety. I then verified that every factor of safety was greater than the minimum factor of safety (2).

Finally, I used the the unit load method to determine the vertical deflection of each node was below the maximum of 25mm.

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

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/4-6-8-panel.png' | relative_url }}" alt="Comparison of four-, six-, and eight-panel Warren truss configurations" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>4-panel Warren: 15 members, 6-panel Warren: 23 members, 8-panel Warren: 31 members</em></figcaption>
</figure>

### Panel Comparison: Fixed Comparison Parameters
| Parameter | Value |
| --- | --- |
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
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2m tall 6-panel Warren truss</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202m%20data.png' | relative_url }}" alt="2 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2m tall 6-panel Warren truss analysis</em></figcaption>
</figure>

#### 2.5 m Truss Height

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202.5m.png' | relative_url }}" alt="2.5 m Warren truss height comparison" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2.5m tall 6-panel Warren truss</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%202.5m%20data.png' | relative_url }}" alt="2.5 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>2.5m tall 6-panel Warren truss analysis</em></figcaption>
</figure>

#### 3 m Truss Height

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%203m.png' | relative_url }}" alt="3 m Warren truss height comparison" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>3m tall 6-panel Warren truss</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/height%20comparison%203m%20data.png' | relative_url }}" alt="3 m Warren truss height comparison data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>3m tall 6-panel Warren truss analysis</em></figcaption>
</figure>

#### Analysis
Based of of this comparison, the 2m tall truss had the lightest weight (156.6kg). Therefore, the final selected geometry for the bridge is a 6-panel Warren bridge with a truss height of 2m.

## Material Selection and Member Sizing

### Material Selection

Structural steel was selected due to its high load bearing capacity [2].

| Property | Value |
| --- | --- |
| Young's modulus | 200 (GPa) |
| Density | 7860 ($$\mathrm{kg/m^3}$$) |
| Yield stress | 250 (MPa) |

### Cross-Sectional Geometry

Solid circular cross sections were chosen to minimize exposed surface area. In an area with harsh weather, such as Ithaca, ice buildup, salt, and other environmental factors are likely to cause wear over time. Minimizing surface area results in a longer lasting bridge [3].

### Sizing Protocol

Members were sized using the same formula's as before. However, a load of 90kN was applied to the bridge in order to size to a factor of safety of 3. Compression members were again sized based off of buckling and tension members were sized based off of yield stress.

### Sizing

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/FS%203%20Ideal%20Sizing.png' | relative_url }}" alt="Truss member sizing for a factor of safety of 3" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Ideal truss load diagram (FOS = 3)</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/FS%203%20Ideal%20Sizing%20Data.png' | relative_url }}" alt="Ideal member sizing data for a factor of safety of 3" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Ideal member sizing data for a factor of safety of 3.</em></figcaption>
</figure>


## Self-Weight Analysis
The mass of each member was applied equally to its respective nodes, and again method of joints (example already shown) was used to determine the internal loads in each member, and confirm no member had a factor of safety below 2. For compression members yield stress and buckling were used to determine the lowest factor of safety, while for tension members only yield stress was used to evaluate the factor of safety.

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/Self%20included%20loads.png' | relative_url }}" alt="Truss loading with member self-weight included" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Truss loading with self-weight included.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/self%20included%20data.png' | relative_url }}" alt="Truss analysis data with member self-weight included" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Analysis data with self-weight included.</em></figcaption>
</figure>

All members had factors of safety above two, meaning that the design passed the factor of safety design requirement (FOS >= 2.0).

## Vertical Deflection Analysis

The unit-load method was used to calculate the vertical deflection of the truss under pedestrian loading and self-weight.

### Methodology

To determine the deflection at a joint, all existing loads were removed from the simulation and a single 1 kN downward force was applied at that joint. The resulting member forces were divided by the applied load to obtain the virtual force coefficients.

$$
n_i=\frac{N_{v,i}}{P_v}
$$

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/Virtual%20loading%20truss.png' | relative_url }}" alt="Truss model with virtual loading for the vertical deflection analysis" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Virtual loading truss model for the vertical deflection analysis.</em></figcaption>
</figure>

Using these coefficients and the member forces from the combined loading analysis, vertical deflection was calculated using the following formula:

$$
\delta=\sum_{i=1}^{23}\frac{N_i n_i L_i}{E_i A_i}
$$

### Results

The deflection of half of the nodes was calculated and verified to be below the design constrain of 25mm. As the bridge is symetrical, this means all nodes deflect an acceptable amount.

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/Vertical%20deflections.png' | relative_url }}" alt="Vertical deflection results for the truss joints" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Vertical deflection results for the truss joints.</em></figcaption>
</figure>

## Final Design

| Parameter | Value |
| --- | --- |
| Bridge Span | 12 m |
| Truss Mass | 282.7 kg |
| Truss height | 2.0 m |
| Bridge width | 2.0 m |
| Minimum factor of safety | 2.62 |
| Support conditions | Pin and roller |
| Structural configuration | planar, pin-jointed truss |

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/Final%20truss%20layout.jpg' | relative_url }}" alt="Final truss layout" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Final truss layout.</em></figcaption>
</figure>

<figure style="width: 85%; margin: 1.5rem auto;">
  <img src="{{ '/assets/images/final%20member%20data.png' | relative_url }}" alt="Final truss member data" style="display: block; width: 100%; height: auto;">
  <figcaption style="text-align: center; margin-top: 0.5rem;"><em>Final truss member data.</em></figcaption>
</figure>


## Engineering Discussion

A major takeaway from this project was that designing a lightweight bridge involves more than just selecting an efficient truss geometry. I started this project with research and settled on a Warren truss because for many similar scenarios it is the best for weight reduction. However, some of my peers who used different configurations ended up with much lighter designs. While some designs may distribute loads more evenly, they may also require more material due to the length and number of their members. Actually calculating internal loads and required masses for each member provides much more useful guidance. 

There is also room for improvement in the member sizing process. Using an initial factor of safety of 3 provided a conservative way to account for self-weight without having to repeatedly resize members. However, this likely resulted in some members being larger than necessary. An iterative sizing process could help reduce this excess material while still satisfying the design requirements.

If I were to continue developing this design, I would also investigate the use of hollow circular members. Moving material away from the center of the cross section increases buckling resistance for a given amount of material, potentially allowing for significant weight savings in compression members. Additionally, I would consider other base designs beyond a Warren Truss.

## References

[1] Astin, “Which truss bridge is the strongest?,” Evercross Bridge, Jan. 1, 2025. [Online]. Available: https://www.baileybridgesolution.com/which-truss-bridge-is-the-strongest.html. [Accessed: Dec. 9, 2026].

[2] U.S. Bridge, “Advantages of steel truss bridge construction,” Short Span Steel Bridge Alliance. [Online]. Available: https://www.shortspansteelbridges.org/steel-truss-bridge-advantages/. [Accessed: Dec. 9, 2026].

[3] Pratley’s Builders Beams, “Comparing rectangular vs circular hollow sections: Pros, cons & applications,” Pratley’s, Jun. 6, 2025. [Online]. Available: https://pratleys.com/comparing-rectangular-vs-circular-hollow-sections-pros-cons-and-applications/. [Accessed: Dec. 9, 2026].

## AI Disclosure

AI was not used durring the design, analysis, or calculations for this project except to help with explaining how to use the unit loading method with is beyond the scope of MAE 2020. Additionally AI was used to help with formatting parts of the .md file and converting equations into Latex. It was also used during research to find relevant sources.