---
title: "BodyVue"
summary: "A 3D scanner that rebuilds a person's body shape from images and estimates measurements."
weight: 4
---

**August 2023 – August 2024** · Python, PyTorch, computer vision · UC Berkeley

BodyVue estimates body measurements from ordinary images, without calipers or an expensive scanner.

## What I built

- **A survey in code.** I implemented 15 published methods for recovering body shape from images or video, to find out what worked.
- **A new optimization approach.** It fits a 3D body model in PyTorch by comparing the model's silhouette and joint positions with the images.
- **A working prototype** that rebuilds a 3D mesh of a person and predicts measurements such as bicep volume. We tried it out in a local gym.

[Source on GitHub](https://github.com/HJK-X/BodyVue)
