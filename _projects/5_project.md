---
layout: project
title: Robot Perception & Control
description: Software that lets industrial robot arms plan, run and see in real time.
tech: Python · RoboDK · Vision Transformers · Rhino/Grasshopper
img: assets/img/7.jpg
importance: 1
category: robotics
related_publications: false
---

Ongoing work at the USC Baum Family Maker Space's Advanced Fabrication Lab, on a **Stäubli TX60** and a **KUKA KR100P-2**.

- **Simulate first:** offline toolpaths in Rhino, Grasshopper and RoboDK catch collisions and singularities before anything moves.
- **Real-time control:** Python layers drive the controllers directly, in a closed loop.
- **Perception:** Vision Transformer models on live camera feeds let the arm see its workspace.
- **Automation:** scripts that automate 3D-printing work orders across four machines.
