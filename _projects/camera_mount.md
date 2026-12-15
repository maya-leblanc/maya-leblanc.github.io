---
layout: page
title: 2-DOF Pan-Tilt Camera System — Mars Rover
description: Solo design of a servo-actuated pan-tilt camera mount for McMaster's Mars Rover, with a custom 1:2 spur gear train for 360° pan and a 608 bearing that fixes the previous mount's gear failure. Passed design review in 2026; its concept carries into the current rover's camera mount.
img: assets/img/projects/2dofcam.png
importance: 3
category: robotics
related_publications: false
---
 
Sole designer of a 2-degree-of-freedom (pan and tilt) camera mount for **McMaster's Mars Rover**, built for the University Rover Challenge (URC). The mount is the rover's primary "eye", giving the operator a steady, aimable view for driving and tasks, with **360° pan and 180° tilt**. It replaced the previous year's mount and was designed around the failure that ended it.
 
<div style="border-left: 4px solid var(--global-theme-color); padding: 0.5rem 1rem; margin: 1.25rem 0;">
<strong>Status: design complete, superseded.</strong> I designed this mount alone as the communications subteam's only member in 2025–26, and it passed design review. After I became Chassis &amp; Communications Lead, the team replaced it with a lighter, more compact design that keeps the same concept: gear-driven 360° pan on a bearing-supported platform. This version was not analyzed in FEA or field-deployed.
</div>
 
<div class="row text-center mt-4 mb-4">
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">360°</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Pan coverage</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">180°</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Tilt coverage</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">1:2</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Gear ratio<br>(servo 180° → 360° pan)</div>
  </div>
  <div class="col-6 col-md-3 mb-3">
    <div style="font-size: 2.2rem; font-weight: 700; color: var(--global-theme-color); line-height: 1;">608</div>
    <div style="font-size: 0.8rem; opacity: 0.8;">Ball bearing<br>(offloads gear loads)</div>
  </div>
</div>
 
<div class="row">
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/ac_1.jpg" title="2-DOF Pan-Tilt Camera System" class="img-fluid rounded z-depth-1" %}
    </div>
    <div class="col-sm mt-3 mt-md-0">
        {% include figure.liquid loading="eager" path="assets/img/projects/ac_2.jpg" title="Front view" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Left: isometric SolidWorks render. Right: front view showing the U-frame yoke, tilt servo and pan gear train.
</div>
 
## Requirements
 
The mount had to hold a Logitech camera **steady enough for the operator to drive and aim reliably**, and cover the field of view the rover's tasks need: a full 360° around the rover to find markers and targets, and 180° of tilt from the ground to the horizon. The camera is light, so payload mass was not a design driver. The real challenges were range of motion and durability under constant rover vibration.
 
| Parameter | Detail |
|---|---|
| Degrees of freedom | 2 (pan + tilt) |
| Pan range | 360° (via 1:2 gear train) |
| Tilt range | 180° |
| Actuators | 2 × TowerPro SG90 servo |
| Pan bearing | 608 ball bearing |
| Camera | Logitech webcam |
| Structure | FDM 3D-printed PLA, U-frame yoke |
 
## Key design decisions
 
**A 1:2 gear train for 360° pan.** An SG90 servo sweeps only 180°, but the rover needs a full 360° view. A custom 1:2 spur-gear stage rotates the camera platform twice as far as the servo turns. The trade-off is that it roughly halves the torque at the platform and halves the angular resolution, so aiming is coarser. Both were acceptable here: the camera is light, and a driving view doesn't need fine positioning. These trade-offs were predicted, not measured, because the design was superseded before testing.
 
**A 608 bearing to fix the previous mount's failure.** Last year's mount failed at the gears: the servo's plastic gears had to rotate the camera *and* carry its weight and side loads. A 608 ball bearing now supports the rotating platform directly, so the bearing carries the structural load and the servo gears only transmit motion. This change targets the previous failure mode directly.
 
**Proven servos.** The SG90s are hobby-grade, but they had held up in the team's previous competitions. With a light camera and the bearing offloading the gears, there was no need to over-build, and reusing a part with a competition record reduced risk.
 
**U-frame yoke.** The camera sits in a two-sided yoke instead of hanging off one side, which keeps it stable and resists sag and twist under vibration.
 
## Outcome and lessons
 
The design passed design review and set the concept for the rover's current camera mount: gear-driven 360° pan on a bearing-supported platform. The redesign under my lead made the mount lighter and more compact, a reminder to optimize size and mass early, not just function.
 
<div style="border-left: 4px solid var(--global-theme-color); padding: 0.5rem 1rem; margin: 1.5rem 0;">
<strong>My role: sole designer.</strong> As the subteam's only member, I designed this mount end to end: requirements, the gear-train and bearing scheme, and the full SolidWorks CAD.
</div>
 
---
 
**Key design decisions:** 1:2 gear train for 360° pan from a 180° servo · 608 bearing for load isolation (fixing the previous mount's gear failure) · U-frame yoke for two-sided camera support · competition-proven SG90 servos to reduce risk.
 
**Context:** McMaster Mars Rover Team · designed as the communications subteam's sole member (2025–26) · concept carried into the URC 2028 rover.
 
**Engineering skills:** mechanical design · SolidWorks CAD · gear-train design · bearing and load-path design · failure analysis and redesign · design for additive manufacturing (FDM/PLA) · servo actuation.
 
