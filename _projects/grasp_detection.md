---
layout: page
title: Autonomous Fruit-Picking Robot — Perception and Grasp Planning
description: Sole developer of an autonomous fruit-picking robot, a rover with an arm, depth camera and gripper that finds fruit, plans a grasp and picks it. Supervised by Dr. Gary Bone, McMaster Robotics and Manufacturing Automation Lab. ROS 2, Gazebo, MATLAB. In progress; paper in preparation.
img: assets/img/projects/grasp_plan.png
importance: 1
category: robotics
related_publications: false
---
 
An autonomous robot for selective fruit harvesting: a four-wheel rover carrying a multi-joint arm, a gripper-mounted depth camera and a collection basket. It drives along a crop row, finds each fruit, works out where and how to grip it, and picks it. I am the sole developer of the project, supervised by **Dr. Gary Bone** in McMaster's Robotics and Manufacturing Automation Laboratory.
 
<div style="border-left: 4px solid var(--global-theme-color); padding: 0.5rem 1rem; margin: 1.25rem 0;">
<strong>In progress.</strong> A paper is in preparation, so this page describes the project at a high level. Methods and results will be added after publication.
</div>
 
<div class="row justify-content-sm-center">
    <div class="col-sm-8 mt-3 mt-md-0">
        {% include figure.liquid path="assets/img/projects/grasp_plan.png" title="Grasp planning on a 3D fruit model" class="img-fluid rounded z-depth-1" %}
    </div>
</div>
<div class="caption">
    Identifying graspable regions on a 3D fruit model.
</div>
 
## The problem
 
Fruit harvesting still depends heavily on hand labour, and selective picking remains one of the hardest tasks to automate. A harvesting robot has to grip fruit it has never seen before, from a single camera view that shows only part of the fruit, without bruising it. Each crop also differs in size, shape and softness, so a method tuned for one fruit rarely transfers to another.
 
## What the robot does
 
1. **Perceives** the fruit with a depth camera on the gripper and estimates its size and 3D shape.
2. **Plans** a grasp: where to grip the fruit, from which direction, and what gripper opening it needs.
3. **Executes** the pick with the arm and places the fruit in the basket.
 
The work covers five fruits: apple, pear, peach, orange and strawberry. Everything is developed and tested in simulation first, then carried over to a physical robot.
 
## My role
 
As sole developer, I own every part of the project, with guidance from Dr. Bone at regular meetings:
 
- the grasp-planning algorithm;
- the perception pipeline that turns depth-camera data into a fruit model the planner can use;
- the robot model, simulated environments and test campaigns;
- the mechanical design of the grippers and robot parts in SolidWorks.
 
## Skills and tools
 
- **Robotics software:** ROS 2 (Jazzy), Gazebo Harmonic, MoveIt 2, URDF/Xacro, RViz
- **Perception:** depth-camera simulation, point-cloud processing (Open3D), segmentation, geometric fitting, 3D surface reconstruction
- **Planning and analysis:** MATLAB, computational geometry, grasp planning, Python (NumPy, SciPy), statistical testing of results
- **Mechanical design:** SolidWorks, gripper design and material selection
- **Engineering practice:** experiment design, systematic debugging and validation, technical reporting
 
## Status
 
- **Done:** grasp planning and perception developed and validated in simulation.
- **Next:** a full rover-and-arm simulation with pick-and-place, followed by a physical build.
 
---
 
**Context:** McMaster University · Robotics and Manufacturing Automation Laboratory · supervised by Dr. Gary Bone · Aug 2025 – present.
 
