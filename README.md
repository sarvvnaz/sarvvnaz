<h1 align="center">Hi, I’m Sarvenaz 👋</h1>

<p align="center">
  <strong>BSc Computer Engineering · University of Tehran</strong><br>
  Human–computer interaction · Interactive systems · Human-centered AI
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/sarvenaz-salehi-601334285/">LinkedIn</a>
  &nbsp;·&nbsp;
  <a href="mailto:salehisarvenaz@gmail.com">Email</a>
</p>

I’ve worked on AI-supported reading tools, motion-based input, and real-time systems. Outside of tech, I enjoy music, digital painting, and 3D design.

---

## 🔬 Research & thesis

### MoirAI · Future-self reminders for studying

MoirAI started as an HCI research project on whether personalized reminders could help students get back to studying after a distraction. I built two versions:

| Version | What it does |
| --- | --- |
| **[MoirAI Reactive](https://github.com/sarvvnaz/MoirAI-reactive)** | A research prototype that compares reminders based on a guided future-thinking exercise with generic reminders and records how students respond. |
| **[MoirAI Product](https://github.com/sarvvnaz/MoirAI-product)** | A reading companion where readers can bring their own PDFs, choose a personal goal, and use the tool in Persian or English. Browser reminders are optional. |

### ARLP · Adaptive Request-Level Locking Protocol

For my undergraduate thesis, I built a Python simulator for real-time tasks that share resources. My first version chose one way to wait for a lock before the simulation started. In ARLP, I moved that choice to runtime so each blocked request could spin or suspend based on the state of the lock and its queue.

I compared the two versions with published FIFO and LPP baselines and tested how running whole tasks on edge servers affected placement and deadline results.

[Thesis simulator and case study →](https://github.com/sarvvnaz/ARLP)

## 📱 Interaction prototypes

**AirMouse**  
My team built a prototype that lets you move your phone to control a laptop cursor, click, and scroll. It combines readings from the phone’s motion sensors and sends input over UDP to a Python receiver. I used Perfetto to examine its performance during a run.

**Motion input for people with hand tremors** · *In progress*  
I’m exploring calibration and filtering to make motion-based cursor control steadier while keeping it responsive to intentional movement.

## 🛠 Tools I use

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007D72?style=flat-square&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Git](https://img.shields.io/badge/Git-C7472B?style=flat-square&logo=git&logoColor=white)

I also work with Java, JavaScript, Dart, PyTorch, OpenCV, LangChain, Linux, and Figma.
