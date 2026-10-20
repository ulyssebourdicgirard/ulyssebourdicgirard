<div align="center">

# Hi, I'm Ulysse Bourdic-Girard 👋

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ulysse%20Bourdic--Girard-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ulysse-bourdic-girard)
[![Email Cranfield](https://img.shields.io/badge/Email-Cranfield%20University-002F6C?style=for-the-badge&logo=microsoftoutlook&logoColor=white)](mailto:U.Bourdic-Girard.618@cranfield.ac.uk)
[![Email Personal](https://img.shields.io/badge/Email-Personal-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ulysse.bourdic.girard@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-ulyssebourdicgirard-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ulyssebourdicgirard)

**Dual-Degree Aerospace Engineering Postgraduate**  
🎓 **MSc in Autonomous Vehicle Dynamics and Control** - *Cranfield University (UK)*  
🎓 **Diplôme d'Ingénieur / MSc in Aerospace Engineering (Avionics & UAS)** - *ENAC (France)*

</div>

---

### 🚀 About Me

I am an aerospace engineer specialising in **Guidance, Navigation, and Control (GNC)**, **Autonomous Unmanned Aerial Systems (UAS)**, and **High-Performance Simulation**. 

My work bridges the gap between **advanced mathematical R&D** (multi-agent bio-inspired drone swarms, state-space flight dynamics, wavelet signal processing) and **critical systems engineering** (high-voltage battery architectures, safety-critical shutdown circuitry, embedded vehicle communications).

* 🛩️ **Technical Lead for Aerodynamics & Stability** @ [UIAS Cranfield](https://www.cranfield.ac.uk) for the **IMechE UAS Challenge 2027**
* 🏎️ **Former Secretary General & Powertrain Scrum Master** @ [TLS'e Racing](https://www.linkedin.com/company/tls-e-racing) (Formula Student electric single-seater)
* 🚒 **Certified Volunteer Firefighter** (First responder & emergency rescue operations, SDIS 81, 2021–2024)
* 🇬🇧 **Bilingual English** (TOEIC: **990/990**, TOEFL: **111/120**)

---

### 🛠️ Engineering Toolkit & Technologies

<table>
  <tr>
    <td width="25%" valign="top"><b>Autonomy, GNC & Dynamics</b></td>
    <td>
      Guidance, Navigation & Control (GNC) • Flight Dynamics & 6-DOF Modelling • Longitudinal & Lateral Stability Analysis • State-Space Control • Extended Kalman Filtering (EKF) • Sensor Fusion (IMU / GNSS) • Motion Planning (RRT / RRT* in C-Space) • Multi-Agent Swarm Autonomy • SORA (Specific Operations Risk Assessment)
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top"><b>Computing, AI & Simulation</b></td>
    <td>
      <b>Languages:</b> Python, Embedded C, Matlab<br>
      <b>Scientific & HPC:</b> PyTorch (Multi-GPU Tensor Engines, <code>torch.no_grad()</code>), NumPy, SciPy, Pandas, MATLAB / Simulink<br>
      <b>Machine Learning:</b> LSTM Recurrent Neural Networks, Genetic Algorithms & Evolutionary Optimisation
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top"><b>Hardware & Embedded Systems</b></td>
    <td>
      High-Voltage Battery Packaging (444V 120s3p Li-ion, Samsung 21700-50S) • Safety Shutdown Interlock Loops • Custom PCB Schematics & Assembly • Microcontroller Interfacing • Oscilloscopes & Laboratory Testbenches
    </td>
  </tr>
  <tr>
    <td width="25%" valign="top"><b>Systems & Developer Tools</b></td>
    <td>
      Linux (Ubuntu, Debian) • Git & GitHub CI/CD • Proxmox Virtual Environment • LaTeX Typesetting • PyQt
    </td>
  </tr>
</table>

---

### 💻 Featured Projects & Research

#### 🛸 [simpleSwarmSim](https://github.com/ulyssebourdicgirard/simpleSwarmSim) - High-Throughput Bio-Inspired Drone Swarm Simulator
*Research project co-developed at ENAC (PIR) exploring collective multi-agent behaviors for Search and Rescue (SAR).*
* **Multi-GPU Tensor Engine:** Architected a vectorised simulation testbed in **PyTorch** running across **dual NVIDIA RTX 3080 GPUs** without gradient graph overhead, evaluating evolutionary populations of **5,000 candidate controllers across 400,000+ flight trials**.
* **Bio-Inspired Flocking Dynamics:** Implemented non-linear social potential fields (*Hemigrammus rhodostomus* fish schooling model) with 3D altitude control and actuator low-pass filtering, emerging robust collective **vortex milling** formations.
* **Decentralised Stigmergic Mapping:** Designed a distributed environmental decay grid (*spoilage grid*) with inverse-square sensor projection. Demonstrated that asynchronous $K$-NN local map sharing ($K=2$) achieves **89.6% spatial SAR coverage**, matching a centralised oracle while slashing bandwidth by **>90%**.

#### 🛩️ Autonomous Fixed-Wing UAV - [IMechE UAS Challenge](https://www.imeche.org/events/challenges/uas-challenge)
*Technical Lead for Aerodynamics & Stability - UIAS Society, Cranfield University (2026 – Present)*
* Spearheading the complete aerodynamic airframe design, airfoil selection, and static/dynamic stability derivatives analysis for a competition-grade autonomous aircraft.
* Conducting mission trade-off studies and flight envelope sizing to optimise payload release accuracy and mission endurance under strict regulatory constraints.

#### 🏎️ High-Voltage Powertrain & Safety Circuitry - TLS'e Racing (Formula Student)
*Secretary General, Scrum Master & Powertrain Systems Engineer (2025 – 2026)*
* **High-Voltage Accumulator:** Sized and engineered a **444V nominal 120s3p Li-ion battery pack** (Samsung INR21700-50S cells, 120A continuous discharge capability) across 5 modular enclosures.
* **Safety & Avionics:** Designed, routed, and validated custom electrical schematics for **2 safety shutdown interlock PCBs** and integration with the Insulation Monitoring Device (IMD).
* **Agile Leadership & Partnerships:** Coordinated 10+ propulsion engineers using Scrum sprints across a 50-member squad, and directly negotiated with 10 industrial suppliers to secure strategic component sponsorships.

#### 🧠 Multi-Centre Electrophysiological Time-Frequency Processing - CNRS CerCo & ENAC
*Research Engineering Internship (Summer 2026)*
* Developed automated detection pipelines in **Python & NumPy** for low-amplitude transient neural biomarkers across **100+ patient recording files** spanning 5 university hospital databases.
* Engineered a multi-scale digital filtering architecture combining **complex Morlet wavelets**, dynamic energy envelope extraction, and selective band-pass filtering.
* Established a **Leave-One-Centre-Out (LOCO) cross-validation protocol** across distributed clinical repositories to ensure deterministic algorithmic generalisation.

#### 📍 Optimal UAV Trajectory Planning & Dynamic Collision Avoidance - ENAC
*Autonomous Motion Planning in Python*
* Programmed **Rapidly-exploring Random Tree (RRT / RRT\*)** path planning algorithms in multidimensional configuration space ($C$-space).

---

### 📊 GitHub Stats

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=ulyssebourdicgirard&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" alt="Ulysse's GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=ulyssebourdicgirard&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />
</div>

---

### 📫 Connect with Me

* **Personal Email:** [ulysse.bourdic.girard@gmail.com](mailto:ulysse.bourdic.girard@gmail.com)
* **University Email:** [U.Bourdic-Girard.618@cranfield.ac.uk](mailto:U.Bourdic-Girard.618@cranfield.ac.uk)
* **LinkedIn:** [linkedin.com/in/ulysse-bourdic-girard](https://www.linkedin.com/in/ulysse-bourdic-girard)
* **Institutions:** [Cranfield University (UK)](https://www.cranfield.ac.uk) | [ENAC (Toulouse, France)](https://www.enac.fr)

<div align="center">
  <sub>Built with passion for aerospace autonomy, high-performance computing, and safety-critical engineering.</sub>
</div>
