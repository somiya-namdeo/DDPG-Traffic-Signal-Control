# DDPG-Based Traffic Signal Control

## Overview
This project implements an adaptive traffic signal control system using Deep Deterministic Policy Gradient (DDPG), a reinforcement learning algorithm designed for continuous action spaces.

The system dynamically adjusts traffic signal timing based on real-time traffic conditions to minimize congestion.

---

## Objective
To design an intelligent traffic management system that:
- Observes traffic density in multiple lanes
- Adjusts green signal duration dynamically
- Reduces overall waiting time

---

## Key Concepts

### Reinforcement Learning
Reinforcement Learning is a machine learning technique where an agent interacts with an environment and learns optimal actions through rewards.

### Deep Deterministic Policy Gradient (DDPG)
- Actor-Critic architecture
- Suitable for continuous action spaces
- Uses replay buffer for experience learning
- Uses target networks for stable training

---

## System Design

### State
Number of cars in each lane:  
[state = lane1, lane2, lane3, lane4]

### Action
Continuous green signal duration:  
5 ≤ action ≤ 60 seconds

### Reward
The reward is designed to minimize congestion:  
Reward = - (total cars + penalty for most congested lane)

---

## Components

- Traffic Environment – Simulates traffic flow at an intersection  
- Actor Network – Predicts optimal signal timing  
- Critic Network – Evaluates the action using Q-values  
- Replay Buffer – Stores past experiences for training  
- Training Loop – Improves the model over episodes  

---

## Results

### Reward Graph
Shows the learning trend of the agent over multiple episodes.

![Reward Graph](images/reward_graph.png)

---

### Congestion Graph
Displays the average number of waiting vehicles, representing traffic efficiency.

![Congestion Graph](images/congestion_graph.png)

---

### Simulation
Visual representation of traffic conditions:
- Bar graph shows number of cars in each lane  
- Colors indicate traffic levels:  
  - Red → High traffic  
  - Orange → Medium traffic  
  - Green → Low traffic  

![Simulation](images/simulation.png)

---

## Simulation Description
The agent identifies the most congested lane and dynamically adjusts signal timing to reduce overall congestion.

---

## Technologies Used

- Python  
- NumPy  
- PyTorch  
- Matplotlib  

---

## File Structure

DDPG_Traffic_Control.ipynb  
README.md  
images/  

---

## Conclusion
This project demonstrates how reinforcement learning can be used to replace traditional fixed traffic signal systems with adaptive, intelligent decision-making models.

---

## Author

Somiya Namdeo  