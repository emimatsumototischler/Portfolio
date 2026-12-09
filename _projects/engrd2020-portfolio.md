---
layout: project
title: Pedestrian Truss Bridge
description: Analyzed a bridge under certain contraints
technologies:
  - Statics
  - Truss Analysis
  - Method of Joints
  - Buckling
  - Unit-Load Method
featured: True
image: /assets/images/truss-01-initial-design.png
imagealt: Hand-drawn Warren truss with six panels, 12 m span and 2 m height
---

## Executive Summary and Design Objectives

[TODO: 2 to 3 sentences on the final design and result.] The goal was a lightweight pedestrian truss for a 12 m gorge crossing that carries a 30 kN load with a factor of safety of at least 2.0 and no more than 25 mm of deflection.

## Initial Sketch and Proposed Geometry

![Initial truss sketch]({{ '/assets/images/truss-01-initial-design.png' | relative_url }})

*Iteration 1 is a six-panel Warren truss with a 12 m span, 10 m top chord and 2 m height, analyzed as one of two identical side trusses.*

## Dimensioned Engineering Drawing

[TODO: add dimensioned drawing.]

## Free-Body Diagrams

![Loads and reactions]({{ '/assets/images/truss-02-loads-and-reactions.png' | relative_url }})

*The 30 kN load is split between two trusses, so each carries 15 kN, applied as 2.5 kN at each interior bottom pin and 1.25 kN at the end pins.*

![Symmetry half truss]({{ '/assets/images/truss-03-symmetry-half-truss.png' | relative_url }})

*Because the truss and its loading are symmetric, only half of the truss has to be solved.*

## Member-Force Analysis

![Method of joints, pins A to C]({{ '/assets/images/truss-04-forces-joints-A-to-C.png' | relative_url }})

*Method of joints, starting at the pin A support and working across the left half to pin C.*

![Method of joints, pin K]({{ '/assets/images/truss-05-force-joint-K.png' | relative_url }})

*Pin K at midspan gives the largest compressive force, 11.25 kN in member KJ.*

## Material and Cross-Section Selection

![Cross-section shape analysis]({{ '/assets/images/truss-06-cross-section-shape.png' | relative_url }})

*A circle, a square and two rectangles were compared by writing each moment of inertia in terms of area, and the square gives the largest k.*

![Compression material selection]({{ '/assets/images/truss-07-material-compression.png' | relative_url }})

*For members governed by buckling, aluminum has the lowest density-to-stiffness index, and the governing member needs about 1250 mm² as a solid square.*

![Tension material selection]({{ '/assets/images/truss-08-material-tension.png' | relative_url }})

*For tension members, titanium has the lowest density-to-yield-strength index, giving a minimum area of 25.6 mm² for the most heavily loaded member.*

## Vertical Deflection

![Unit-load setup]({{ '/assets/images/truss-09-unit-load-setup.png' | relative_url }})

*In the unit-load method, a 1 kN virtual load is applied at midspan pin D and the member forces are found with the method of joints.*

![Unit-load results]({{ '/assets/images/truss-10-unit-load-results.png' | relative_url }})

*The virtual-load forces for the remaining joints end with a force balance at pin D.*

![Deflection and self-weight]({{ '/assets/images/truss-11-deflection-self-weight.png' | relative_url }})

*Deflection is the sum of F·f·L/(EA) over all members, and the self-weight is added so the tension area can be scaled up to stay within 25 mm.*

## Self-Weight and Design Verification

![Design check with self-weight]({{ '/assets/images/truss-12-design-check-iteration.png' | relative_url }})

*With self-weight included, the design uses 43.99 mm² tension members and 1284.45 mm² compression members, giving 24.8 mm of deflection, a tension factor of safety of 3.25 and a buckling factor of safety of 2.12.*

