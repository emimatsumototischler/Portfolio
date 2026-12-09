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
image: /assets/images/truss-13-bridge-design.jpg
imagealt: Bridge!
---

## Executive Summary and Design Objectives

The goal for this project was to design a lightweight pedestrian truss under certain conditions, such as a 12 m span to cross the Ithaca gorges,s a 30 kN vertical load, maintaing a factor of safety of at least 2.0, and making usre the deflection does not exceed 25 mm. All of aspects of design were considered, such as what to make the cross section, and what materials to use. 


## Initial Sketch and Proposed Geometry

![Initial truss sketch]({{ '/assets/images/truss-01-initial-design.png' | relative_url }})

*This is my first iteration design. I decided to go with a six-panel Warren truss. I opted for the Warren design due to its simplicty and symmetry. I knew that symmetry was a non-negotiable to tackle this project, and I valued its simplicity to maintain lightness in the truss. Additionally, I chose 6 panels as a good starting point so that each horizontal bar would be 2 meters because 12m / 6 panels = 2 meters of width, which is a good number to work with. And I set the top chord to 10m, the height to 2m, which left me with diagonals of length square-root of 5.*

## Free-Body Diagrams

![Loads and reactions]({{ '/assets/images/truss-02-loads-and-reactions.png' | relative_url }})

*Next I tackled the 30 kN applied load, which is distrubuted equally across the span of the bridge. Since the 30 kN load is split between two trusses since the bridge is in 3D, each truss carries 15 kN, applied as 2.5 kN at each interior bottom pin and 1.25 kN at the end pins, corresponding to 1.25kN per meter of truss that the pin supports.*

![Symmetry half truss]({{ '/assets/images/truss-03-symmetry-half-truss.png' | relative_url }})

*Because the truss and its loading are symmetric, only half of the truss has to be solved.*

## Member-Force Analysis
Next I applied a method of joints analysis to each pin to find the real internal forces applied to each member. 

![Method of joints, pins A to C]({{ '/assets/images/truss-04-forces-joints-A-to-C.png' | relative_url }})

*Method of joints, starting at the pin A support and working across the left half to pin C. Pin C gives the largest tensile force of 10.625 kN in member CD*

![Method of joints, pin K]({{ '/assets/images/truss-05-force-joint-K.png' | relative_url }})

*Pin K at midspan gives the largest compressive force of 11.25 kN in member KJ.*

## Material and Cross-Section Selection

To choose which cross section to use for members in compression, I compared basic shapes of a circle, a square, and rectangles of varying widths. I denoted the ratio between the base and height as r, so that I can put each moment of inertia in tems of its area so that I can copmpare across shapes, and extracted a ratio "k". Since moment of inertia is a quantity that you want to maximize to increase Pcr in the buckling equation, I chose the shape that minimzed k, which was the square. Though buckling only applies to members in compression, I applied the same cross-section for members in tension as well.

![Cross-section shape analysis]({{ '/assets/images/truss-06-cross-section-shape.png' | relative_url }})

![Compression material selection]({{ '/assets/images/truss-07-material-compression.png' | relative_url }})

*For members governed by buckling, aluminum has the lowest density-to-stiffness ratio, and the governing member needs about 1250 mm² as a solid square.*

![Tension material selection]({{ '/assets/images/truss-08-material-tension.png' | relative_url }})

*For tension members, titanium has the lowest density-to-yield-strength ratio, giving a minimum area of 25.6 mm² for the most heavily loaded member.*

Although in theory I could have applied a different cross-section depending on the loading, I opted to applie the area-condition depending on the heaviest loaded member, but split the area and material by compression vs tension. 
## Vertical Deflection

![Unit-load setup]({{ '/assets/images/truss-09-unit-load-setup.png' | relative_url }})
For the unit-load analysis, I applied a 1kN load at the midspan, pin D. I chose this location beacuse of symmetry, and thinking of an elastic curve of a uniformly applied load, the biggest deflection occurs at the midspan, so by applying the 1kN load there finds the greatest deflection we need to account for. 

![Unit-load results]({{ '/assets/images/truss-10-unit-load-results.png' | relative_url }})

Since deflection is the sum of F*f*L / E*A across each member, I created a spreadsheet to complete this calculation. 

![Tension deflection]({{ '/assets/images/tension-deflection.png' | relative_url }})

![Compression deflection]({{ '/assets/images/compression-deflection.png' | relative_url }})

![Total deflection]({{ '/assets/images/total-deflection.png' | relative_url }})

## Self-Weight 
To account for self weight, instead of the defletction being under 25mm, I made it under 23.5mm. I chose this value by calculating what percent of the total load the self weight occupied, and rounding up for that corresponding deflection to be conservative. 
![Self-weight]({{ '/assets/images/truss-11-self-weight.png' | relative_url }})

To calculate self weight, I set up another spreadsheet to multiply by the equation rho * A * L * g for each member. 
![Self-weight-calculations]({{ '/assets/images/self-weight-calculations.png' | relative_url }})


## Design Verification
Next I did a design verification, by first calculating the new area that my members will be, based on the 23.5mm maximum deflection constraint, via the value of x that I calculated previously. Unfortunately, this new area failed under buckling, so I had to increase the area again to meet all design requirements.  

![Design check with self-weight]({{ '/assets/images/truss-12-design-check-iteration.png' | relative_url }})

*With self-weight included, the design uses 43.99 mm² tension members and 1284.45 mm² compression members, giving 24.8 mm of deflection, a tension factor of safety of 3.25 and a buckling factor of safety of 2.12.*

## Final Dimensions:
- **Span** = 12m
- **Top chord length** = 10m
- **Truss height** = 2m
- **Truss self weight** = 851.49N 
- **Compression material** = Aluminum (E = 70 gpa, density = 2710 kg/m^3)
- **Compression cross-section** = solid square, A = 1284.45 mm^2
- **Tension material** = Titanium (E = 115 gpa, yield = 830 MPa, density = 4730 kg/m^3)
- **Tension cross-section** = solid square, A = 43.99 mm^2

[Access the full worked solution (PDF)]({{ "/assets/pdfs/engrd2020-portfolio.pdf" | relative_url }})