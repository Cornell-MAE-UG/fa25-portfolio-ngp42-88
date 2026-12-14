---
layout: project
title: MAE 4272 Wind Turbine Blade Design
description: Wind turbine design and experimental testing.
technologies: [MATLAB, Fusion 360, LabVIEW]
image: /assets/images/4272-turbine.png
---

## Project Overview

Working in a team of four, we designed, manufactured, and experimentally evaluated a three-bladed wind turbine to maximize mechanical power output at relatively low wind speeds. Our design targeted an operating condition of 6 m/s and 2,000 RPM while satisfying geometric, structural, and experimental equipment constraints.

## Design Process

Our team selected the SG6043 airfoil for its aerodynamic performance at low Reynolds numbers. We incorporated varying chord lengths, blade twist, and taper to improve aerodynamic efficiency. Using MATLAB and Blade Element Momentum (BEM) theory, we predicted rotor torque, mechanical power, and bending stress. The blade geometry was developed in Fusion 360 and manufactured through 3D printing. Our theoretical model predicted a power output of 4.57 W at the design operating condition.

<img src="{{ '/assets/images/4272-cad.png' | relative_url }}" alt="Blade CAD Model" style="width: 100%; max-width: 500px; height: auto; display: block; margin: 20px auto;"> 

*Figure 1. CAD model of the wind turbine blade.*

## Experimental Testing and Results

We tested the turbine in a controlled wind tunnel using a magnetic particle brake, Pitot tube, rotational speed sensor, and LabVIEW. We collected 46 experimental data points and evaluated mechanical power, torque, power coefficient, and tip-speed ratio. Our turbine achieved a maximum measured power of 1.50 W at 1,998 RPM and a wind speed of 4.91 m/s. This was 4.16 times the maximum measured power of the baseline turbine. The blades maintained their structural integrity throughout testing.

<img src="{{ '/assets/images/4272-power-curve.png' | relative_url }}" alt="Experimental Power Curve" style="width: 100%; max-width: 500px; height: auto; display: block; margin: 20px auto;">

*Figure 2. Experimental power output compared with the baseline turbine.*

## My Contribution

My primary contributions included developing the experimental protocol, establishing data collection procedures, identifying safety considerations, and determining methods for evaluating turbine performance. I also presented our experimental methodology during the design review and authored the Executive Summary and Performance Assessment Approach sections of our final technical report.

