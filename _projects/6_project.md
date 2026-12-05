---
layout: project
title: Image-to-STL Converter
description: Turns a single photo into a 3D-printable mesh, entirely on your machine.
tech: Python · FastAPI · React · PyTorch · Hugging Face
img: assets/img/12.jpg
importance: 1
category: computer vision
github: https://github.com/Jithin06/image-to-stl
related_publications: false
---

Upload a photo and download a watertight STL, with no cloud and no API key.

- **Depth:** Depth-Anything-V2 estimates a depth map from one image.
- **Segmentation:** SAM separates the object from its background.
- **Mesh:** simple shapes become clean parametric meshes; anything else becomes a bas-relief tile.
