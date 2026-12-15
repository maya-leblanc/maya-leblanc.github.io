---
layout: page
title: Dual-GPS Antenna Mast — Mars Rover
description: Solo mechanical and materials design of a dual-GPS antenna mast for McMaster's Mars Rover, with PLA brackets on a hollow carbon-fibre mast carrying four antennas at a 1 m baseline, analyzed with modal FEA. Passed design review in 2026; the dual-antenna concept carries into the current mast.
img: assets/img/projects/dual.png
importance: 2
category: robotics
related_publications: false
---
 
A solo mechanical and materials-engineering project for the **McMaster Mars Rover Team (MMRT)**. I designed a dual-GPS antenna mast, with a primary and a secondary mount set **about 1 m apart** on the rover, to carry four antennas rigidly over rough terrain while staying within the rover's mass and height limits. As the only member of the communications subteam, I modeled every part from scratch in SolidWorks and analyzed the structure with modal (natural-frequency) FEA.
 
<div style="border-left: 4px solid var(--global-theme-color); padding: 0.5rem 1rem; margin: 1.25rem 0;">
<strong>Status: design complete, superseded.</strong> I designed and analyzed this mast alone in 2025–26, and it passed design review. As Chassis &amp; Communications Lead, I now guide the team's redesigned mast, which keeps the dual-antenna concept with a stiffer layout and a full vibration study (static, modal and harmonic FEA, with an orthotropic carbon-fibre model). This version was not built or field-tested.
</div>
 
<div class="row text-center mt-4 mb-4">
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">1 m</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Antenna baseline<br>separation</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">48.7 Hz</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">First-mode resonance<br>(modal FEA)</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">200 mm</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Ground-plane Ø<br>(best of 5 tested)</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">4</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Antennas carried<br>across both mounts</div>
  </div>
</div>
 
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/prim_1.jpg" title="Primary GPS antenna mount" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/sec_1.jpg" title="Secondary GPS antenna mount" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: primary antenna mount (GPS, LoRa and Rocket M2). Right: secondary GPS mount. Both modeled in SolidWorks, to be 3D-printed in PLA on a carbon-fibre mast.
</div>
 
## Why two GPS antennas
 
Two GPS antennas about a metre apart do two jobs. First, **spatial diversity**: if one antenna receives a reflected, degraded signal (common in rocky terrain), the other is likely receiving a cleaner one, so the rover keeps a reliable fix. Second, a fixed, known spacing between the two antennas gives the rover a **heading reference**, so it knows which way it is pointing, not just where it is. Both matter for autonomous navigation on a course with no landmarks.
 
## Requirements and constraints
 
| Parameter | Detail |
|---|---|
| Primary mount payload | u-blox GPS antenna (on a ground plane) + LoRa antenna + Rocket M2 radio |
| Secondary mount payload | u-blox GPS antenna |
| Baseline separation | ~1 m (primary to secondary) |
| Ground plane | 3 mm thick, 200 mm diameter metal disc (best of 5 diameters tested) |
| Mast | Hollow carbon-fibre rod |
| Brackets | FDM 3D-printed PLA, lightweighted |
| Height adjustment | Clamp + clevis pin, 3 positions |
| Mass budget | ~5 kg |
| Height limit | Under the rover's 1 m maximum (URC rule) |
 
The mount had to survive **vibration and shock over rough terrain**, hold the antennas **rigidly pointed** (wobble can cause GPS dropouts or heading error), and fit under the height limit, all within the mass budget.
 
## Design and materials
 
The core decision was **assigning materials by job**. The brackets and antenna holders are **3D-printed PLA**: they are geometrically complex, carry light antennas, and PLA is cheap and quick to iterate on a first build. The load-bearing mast is a **hollow carbon-fibre rod**, chosen for its high stiffness-to-weight ratio; making it hollow removes material near the centre, which adds little stiffness, to save more mass.
 
PLA is the weakest material in the assembly. I chose it for prototyping speed and cost, and flagged it as a candidate to upgrade for a competition build.
 
Other details:
 
- **Lightweighting:** cut-outs through the bottom of the main holder remove mass where the structure doesn't need it.
- **Adjustability:** three holes at the base of the carbon-fibre rod, with a clamp and clevis pin, set the mast to one of three heights. The pin passes through both clamp walls for a secure, symmetric hold.
- **Ground plane:** the GPS antenna sits on a metal disc, which shapes its reception pattern and suppresses reflected signals. Too small hurts reception; too large wastes mass and space. Of five diameters tested, 200 mm was the best balance.
- **Vibration damping:** a dampener at the base clamp joint isolates vibration at the mount.
 
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/prim_2.jpg" title="Primary GPS mount close-up" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/sec_2.jpg" title="Secondary GPS mount close-up" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
 
## Analysis
 
**Modal FEA.** Every structure has natural frequencies. If the rover shakes the mount at one of them, the mount amplifies the shaking, which can break the GPS lock or fatigue-crack the PLA. The goal is to keep those frequencies away from the vibration the rover produces. The analysis put the **first natural frequency at 48.7 Hz**, with the next modes at 58, 62, 74 and 83 Hz, all well spaced.
 
**Bolted-joint check.** At a 3 N·m tightening torque, each of the four counterbore screws carries about **2,350 N of preload**. One screw sees about **116 N of shear, roughly 5× the others**. Because PLA is far weaker than the metal parts (about 50 MPa tensile, versus 310 MPa or more for the aluminum and steel), that screw location is the assembly's predicted weak point, and the first place to reinforce.
 
**Limits of the analysis.** The static stress and displacement results were unreliable because of boundary-condition issues, so I relied only on the modal frequencies and the hand-calculated bolt loads.
 
## Outcome and lessons
 
The mast passed design review, and its dual-antenna concept carries into the current rover. The redesign under my lead built on three lessons from this version:
 
- stiffen the base clamp;
- keep heavy hardware low on the mast;
- get the FEA boundary conditions right, so static results can be trusted.
 
<div style="border-left: 4px solid var(--global-theme-color); padding: 0.5rem 1rem; margin: 1.5rem 0;">
<strong>My role: sole designer.</strong> As the communications subteam's only member, I owned this project end to end: requirements, CAD, material selection, FEA and validation, all modeled from scratch. Senior mechanical and software leads gave feedback at design review.
</div>
 
---
 
**Context:** McMaster Mars Rover Team · designed as the communications subteam's sole member (2025–26) · concept carried into the URC 2028 rover.
 
**Engineering skills:** mechanical design · SolidWorks CAD · design for additive manufacturing (FDM/PLA) · material selection (PLA vs. carbon fibre) · modal FEA · bolted-joint and preload analysis · GPS antenna integration and ground-plane design · design for serviceability.
 
