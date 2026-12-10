---
layout: project
title: "Torque Wrench Design"
description: "Hand calculations and finite element analysis of an M42 steel torque wrench and a titanium redesign."
permalink: /projects/LastHW/
---

The goal was to design a non-ratcheting, 3/8 in drive torque wrench that deflects at least 1.00 in at 600 in·lbf. I used a 16.0 in lever arm for both designs so I could compare them under the same load. The titanium redesign reached the required deflection, but the drive connection fell short of the required yield and fatigue safety factors.

## 1.

### 1.1

**1.**

The M42 steel handle had a rectangular cross section, 0.450 in wide in the loading direction and 0.500 in thick. I used the same Young’s modulus as the FEM model, $E = 32.9 \times 10^6$ psi. The force required to produce the rated torque was

$$
F = \frac{T}{L} = \frac{600}{16.0} = 37.5\ \mathrm{lbf}.
$$

Treating the handle as a cantilever, the area moment of inertia, maximum bending stress, and load-point deflection were

$$
I = \frac{bh^3}{12}
= \frac{(0.500)(0.450)^3}{12}
= 0.003797\ \mathrm{in^4}.
$$

$$
\sigma_{\max} = \frac{T(h/2)}{I}
= \frac{600(0.225)}{0.003797}
= 35.6\ \mathrm{ksi}.
$$

$$
\delta = \frac{FL^3}{3EI}
= \frac{37.5(16.0)^3}{3(32.9 \times 10^6)(0.003797)}
= 0.410\ \mathrm{in}.
$$

**2.**

| Baseline result | Hand calculation | FEM |
|---|---:|---:|
| Maximum tensile normal stress | 35.6 ksi | 76.8 ksi |
| Load-point deflection | 0.410 in | 0.440 in |

![Baseline maximum principal stress contour]({{ '/assets/images/image(10).png' | relative_url }})

*Figure 1. Tensile stress peaked at 76.8 ksi at the drive-to-handle junction.*

![Baseline X-direction displacement at the loaded end]({{ '/assets/images/image(9).png' | relative_url }})

*Figure 2. The loaded end of the baseline wrench deflected 0.440 in.*

### 1.2

**1.**

The FEM peak was 2.16 times the hand-calculated stress. The hand calculation gives the nominal bending stress in a uniform rectangular beam. The FEM captures the local stress concentration where the handle transfers torque into the square drive.

**2.**

The FEM displacement was 0.030 in greater than the hand calculation, a difference of 7.3%. The hand calculation assumes a perfectly fixed handle root. In the FEM model, the drive and its connection can deform between the handle and the constrained faces.

## 2.

### 2.1

**1.**

I used a solid oval handle with a constant cross section, 0.400 in wide in the loading direction and 0.900 in tall. The 0.375 in square drive projected 0.500 in above the crown of the handle. The overall wrench length was 16.4 in.

![Full-length titanium wrench with dimensions]({{ '/assets/images/image(8).png' | relative_url }})

*Figure 3. The load point is 16.0 in from the drive axis. The handle extends another 0.400 in behind the axis.*

![End view of the oval handle and square drive]({{ '/assets/images/image(7).png' | relative_url }})

*Figure 4. End view showing the 0.400 × 0.900 in oval and the 0.500 in drive projection.*

![Square drive dimensions]({{ '/assets/images/image(6).png' | relative_url }})

*Figure 5. The square drive measures 0.375 in on each side.*

**2.**

I selected annealed Ti-6Al-4V because its lower Young’s modulus helps the wrench reach the required deflection within the 16.0 in lever arm. I used the midpoints of the Granta property ranges.

| Material property | Value |
|---|---:|
| Young’s modulus | 16.7 million psi |
| Poisson’s ratio | 0.340 |
| Density | 0.160 lb/in³ |
| Yield strength | 123 ksi |
| Ultimate tensile strength | 134 ksi |
| Fracture toughness | 86.9 ksi√in |
| Fully reversed fatigue strength at 100,000 cycles | Approximately 69.2 ksi |

For the solid ellipse, the full width in the loading direction is $w = 0.400$ in and the full height is $h = 0.900$ in. The nominal handle stress and load-point deflection were

$$
I = \frac{\pi h w^3}{64}
= \frac{\pi(0.900)(0.400)^3}{64}
= 0.002827\ \mathrm{in^4}.
$$

$$
\sigma_{\max} = \frac{T(w/2)}{I}
= \frac{600(0.200)}{0.002827}
= 42.4\ \mathrm{ksi}.
$$

$$
\delta = \frac{FL^3}{3EI}
= \frac{37.5(16.0)^3}{3(16.7 \times 10^6)(0.002827)}
= 1.08\ \mathrm{in}.
$$

**3.**

I applied a 37.5 lbf force in the global X direction to the end face, 16.0 in from the drive axis. This produced 600 in·lbf of torque. I constrained the selected drive faces in all three translation directions to represent engagement with the socket.

![Lateral force applied to the titanium wrench]({{ '/assets/images/image(20261210-043408).png' | relative_url }})

*Figure 6. The 37.5 lbf force acts across the width of the handle at the free end.*

![Constrained faces of the square drive]({{ '/assets/images/image(20261210-043150).png' | relative_url }})

*Figure 7. The highlighted drive faces have zero displacement in X, Y, and Z.*

**4.**

![Maximum principal stress contour for the titanium wrench]({{ '/assets/images/image(20261210-043529).png' | relative_url }})

*Figure 8. The maximum principal stress was 82.9 ksi near the drive-to-handle junction.*

**5.**

| Titanium wrench result | Hand calculation | FEM |
|---|---:|---:|
| Maximum tensile normal stress | 42.4 ksi | 82.9 ksi |
| Load-point deflection | 1.08 in | 1.19 in |

The loaded end deflected 1.19 in, exceeding the 1.00 in requirement. The highest stress occurred at the drive connection, where the nominal beam calculation underpredicted the local stress.

![X-direction displacement at the loaded end of the titanium wrench]({{ '/assets/images/image(20261210-043552).png' | relative_url }})

*Figure 9. The average displacement of the loaded end was 0.098934 ft, or 1.19 in.*

![Equivalent elastic strain at the titanium drive connection]({{ '/assets/images/image(20261210-044508).png' | relative_url }})

*Figure 10. Equivalent elastic strain peaked at 0.00479 in/in at the drive-to-handle junction.*

For the yield and fatigue checks, I estimated the equivalent stress from the peak equivalent elastic strain in the linear-elastic model:

$$
\sigma_{\mathrm{eq}} = E\varepsilon_{\mathrm{eq}}
= (16{,}700\ \mathrm{ksi})(0.0047937)
= 80.1\ \mathrm{ksi}.
$$

For fatigue, the torque cycles between +600 and −600 in·lbf, giving zero mean stress. For fracture, I used the peak tensile stress of 82.9 ksi, the specified crack depth of 0.040 in, and the baseline edge-crack factor of 1.12.

| Design check | Calculation | Required | Result |
|---|---|---:|---|
| Load-point deflection | $0.098934(12) = 1.19$ in | ≥ 1.00 in | Pass |
| Yield safety factor | $123/80.1 = 1.54$ | ≥ 2.00 | Fail |
| Fracture safety factor | $86.9/[1.12(82.9)\sqrt{\pi(0.040)}] = 2.64$ | ≥ 2.00 | Pass |
| Fatigue stress safety factor | $69.2/80.1 = 0.864$ | ≥ 1.50 | Fail |

The redesign met the deflection requirement and passed the approximate fracture check. The drive connection limited the design. I would revise the junction and check the peak stress with a locally refined mesh before accepting the design.

**6.**

The modeled volume was 0.0027365 ft³, or 4.72867 in³. Using the Granta density and midpoint material price gives

$$
m = (4.72867\ \mathrm{in^3})(0.160\ \mathrm{lb/in^3})
= 0.757\ \mathrm{lb}.
$$

$$
C = (0.7566\ \mathrm{lb})(11.6\ \mathrm{USD/lb})
= 8.78\ \mathrm{USD}.
$$

The wrench weighs **0.757 lb** and contains **$8.78 of titanium** before machining and stock losses. The alloy is recyclable and has excellent freshwater corrosion resistance. Granta lists a machining speed of 38.2 surface ft/min.

### 2.2

**1.**

I would bevel sharp edges, round the ends, and test a tapered handle for a more comfortable grip. I would redesign the joint so the drive and handle fit together consistently for welding. Making the parts separately could reduce stock waste and machining time across a production run.

**2.**

I would need more experience with CNC machining and welding to plan production. I would compare supplier lead times, material prices, and costs at different production volumes. I would also assess customer demand, identify applicable tool safety standards, and determine the alloy’s forging temperature if forging were part of the process.

**3.**

I would start with an engineering library for standards and technical references. At a larger firm, I would consult internal documentation and ask colleagues who have worked on similar problems. Engineering forums can offer a starting point, but I would verify any proposed solution before using it.

**4.**

Engineering standards change as research and experience reveal new safety concerns. Even in a familiar field, I expect to encounter problems outside my experience. I would follow revisions to the standards I use and regularly work through unfamiliar problems to keep my ability to learn and adapt sharp.

## References

- Cornell University, MAE 3270. *Fall 2026 Last Homework: Design Project*.
- Ansys Granta EduPack. *Tool steel, molybdenum alloy, AISI M42 (high speed)*.
- Ansys Granta EduPack. *Titanium, alpha-beta alloy, Ti-6Al-4V, annealed*.
