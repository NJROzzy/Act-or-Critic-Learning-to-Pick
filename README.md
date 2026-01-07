# Act or Critic: Learning to Pick  
**Machine Learning for Robotics (RBE 577) – Project 3**

## 📌 Overview
This project explores **reinforcement learning for robotic manipulation** using **Actor–Critic methods**.  
A **Kuka robotic arm** is trained in **PyBullet** to perform **pick-and-place tasks** in cluttered environments.

Two state-of-the-art continuous control algorithms are implemented **from scratch** and compared:

- **Deep Deterministic Policy Gradient (DDPG)**
- **Asynchronous Advantage Actor–Critic (A3C)**

The project combines **theoretical reinforcement learning** with **practical robotic control** and large-scale training.

Completed as part of **RBE 577: Machine Learning for Robotics** :contentReference[oaicite:0]{index=0}.

---

## 🎯 Problem Statement
Train an autonomous robotic agent to:
- Observe the environment
- Select continuous control actions
- Learn a policy that maximizes cumulative reward
- Successfully **pick objects using a robotic gripper**

The agent interacts with:
- `KukaDiverseObjectEnv`
- `KukaGymEnv`

---

## 🧠 Algorithms Implemented

### 1️⃣ Deep Deterministic Policy Gradient (DDPG)
A model-free, off-policy actor–critic algorithm designed for **continuous action spaces**.

**Key Components:**
- Deterministic actor network
- Critic network estimating Q-values
- Experience replay buffer
- Target networks for training stability
- Exploration via Ornstein–Uhlenbeck noise

**Why DDPG?**
- Efficient learning in continuous control
- Suitable for robotic torque and joint control

---

### 2️⃣ Asynchronous Advantage Actor–Critic (A3C)
An on-policy reinforcement learning method leveraging **parallel workers**.

**Key Components:**
- Multiple agents interacting with independent environments
- Asynchronous gradient updates to a global network
- Advantage-based policy gradients
- Shared actor–critic architecture

**Why A3C?**
- Faster and more stable convergence
- No replay buffer required
- Effective exploration via parallelism

---

## 🧪 Theoretical Component
In addition to implementation, this project includes:
- **Policy Iteration** on a discrete MDP
- Analytical computation of:
  - State-value functions
  - Q-values
  - Policy improvement steps
- Conceptual comparison of **A2C vs A3C**

This bridges **reinforcement learning theory and practice**.

---

## 📊 Evaluation Metrics
- Episode reward over time
- Critic loss
- Actor loss
- Training stability across seeds
- Convergence behavior

Results are visualized using:
- Reward curves
- Loss plots
- Performance comparisons

---

## 🗂️ Project Structure

