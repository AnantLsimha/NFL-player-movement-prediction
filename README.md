# NFL-player-movement-prediction
Predicts NFL player movements using sequence and graph based deep learning models 
# NFL Player Movement Prediction System

##  Project Overview
This project predicts **NFL player movements**, estimates **injury risk**, and provides **substitution recommendations** using deep learning and data analytics.  
It is built as part of a full-stack analytics system combining **LSTM models**, **pseudo-labeled injury prediction**, and **rule-based substitution logic**.

---

##  Modules Included

###  Trajectory Prediction (Core)
- Uses **LSTM** to model player motion (`x, y, s, a, dir, o`) over time.  
- Predicts **future positions** of players during plays.
- Forms the foundation for all downstream analytics.

###  Injury Risk Estimation
- Uses **derived features** such as jerk, acceleration, and direction changes.  
- Generates **pseudo injury labels** based on fatigue and motion instability.
- Predicts an **injury risk score (0–1)** for every player.

###  Substitution Suggestion
- Integrates **injury risk + fatigue + performance** metrics.  
- Suggests the **best replacement player** using rule-based ranking:
