# Hi, I'm Vishnu R 👋

**Senior Vision Application Engineer** · Chennai, India

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=c%2B%2B&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-27338e?style=flat&logo=OpenCV&logoColor=white)
![Reinforcement Learning](https://img.shields.io/badge/Reinforcement_Learning-8B3A8B?style=flat)
![Robotics](https://img.shields.io/badge/Industrial_Robotics-FF6F00?style=flat)

---

## 👋 About me

I build intelligent vision systems that see, reason, and act. Specialising in computer vision, applied AI, and reinforcement learning — I bridge the gap between machine vision and industrial robot control, turning raw camera feeds into adaptive decision-making pipelines.

---

## 🚀 Featured Project

### Vision-Guided Robotic Bin Picking with RL (SAC)

> End-to-end robotic pick-and-place system integrating 3D machine vision, Soft Actor-Critic RL, and industrial robot simulation.

**System:**
- 🤖 Robot: ABB IRB 4600 (6-axis industrial manipulator)
- 👁️ Vision: Mech-Mind Mech-Vision (3D pose estimation via TCP/IP)
- 🧠 AI: Soft Actor-Critic (SAC) — continuous control RL
- 🛠️ Simulation: RoboDK · Language: Python

**What the RL agent learns:**
| Input (State) | Output (Action) |
|---|---|
| Object position (x, y, z) | Approach angle adjustment |
| From Mech-Vision 6D pose | Position offsets (dx, dy) |

**Key engineering features:**
- ✅ Real-time TCP communication with vision system
- ✅ RL-based adaptive motion planning (continuous control)
- ✅ Bin-aware safety constraints with geometry margins
- ✅ Collision detection via RoboDK simulation
- ✅ Fail-safe logic for invalid/unreachable targets
- ✅ Structured cycle: Home → Trigger → Vision → RL Pick → Home

**Reward design:** +10 successful pick · -10 collision · -5 unreachable pose

---

## 🔧 Tech Stack

| Area | Tools |
|---|---|
| Vision | OpenCV, Mech-Mind Mech-Vision, PIL |
| AI / ML | PyTorch, TensorFlow, scikit-learn |
| Reinforcement Learning | Stable-Baselines3 (SAC, PPO), OpenAI Gym |
| Robotics | RoboDK, ABB IRB 4600, TCP/IP control |
| Languages | Python, C / C++ |

---

## 📈 GitHub Stats

![Vishnu's GitHub stats](https://github-readme-stats.vercel.app/api?username=Vishnu071102&show_icons=true&theme=default&hide_border=true)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Vishnu071102&layout=compact&hide_border=true)

---

## 🌱 Currently

- 🔭 Extending bin picking toward real robot deployment
- 🧠 Exploring sim-to-real transfer and advanced grasp strategies
- 🤝 Open to collaborating on CV + RL or industrial automation projects

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vishnu-ramu)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)](https://github.com/Vishnu071102)
