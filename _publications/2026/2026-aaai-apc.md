---
title: "Anticipating Physical Consequences: Skill-Conditioned World Tokens for Robotic Manipulation"
date: 2026-10-06 12:00:20 +0800
selected: false
cover: /assets/images/publications/apc-foresight.webp
cover_width: 1215
cover_height: 1240
pub: "AAAI Conference on Artificial Intelligence"
pub_last: ' <span class="badge badge-pill badge-publication badge-primary"><i>AAAI</i> 2027</span>'
abstract: >-
  APC predicts the robot’s next skill and uses world tokens to anticipate how that skill will change the scene. Given the same observation, the tokens capture where to grasp an object, how it will move during a push, or where to release it. During training, APC tracks robot keypoints and uses 3D Gaussians to render future depth in regions affected by the skill. At deployment, the action decoder uses the learned tokens without running either prediction head. Compared with the π0.5 base policy, APC raises average success from 46.2% to 56.2% on RoboCasa and from 72.4% to 80.6% on LIBERO-Plus. On a physical robot, APC completed all 20 pick-and-place trials with objects of varying shapes and sizes, compared with 14 for the base policy.
authors:
- Shuyang Hao
- Shuaijun Liu
- Chenglong Zhang
- Feiyang You
- Ningxin Su
---
