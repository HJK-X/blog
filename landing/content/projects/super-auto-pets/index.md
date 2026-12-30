---
title: "Super Auto Pets AI"
summary: "Reinforcement learning agents that play an auto-battler game by reading the screen."
weight: 7
---

**2022** · Python, TensorFlow, OpenCV

Super Auto Pets is a game about building a team of animals that fight on their own. I wanted to see if an AI could learn to play it.

![The Super Auto Pets shop screen, with the player's team above a row of pets and food for sale](game.png)

## What I built

- **Computer vision** that reads the team, shop and score from the screen, and controls the mouse to play.
- **A deep Q-learning agent** that learns which moves lead to wins. It reached a 60% win rate.
- **Later versions** that evolve neural networks in a simulator, which is much faster than playing the real game.

[Source on GitHub](https://github.com/HJK-X/Super-Auto-Pets)
