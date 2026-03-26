# 📡 SyntheticRAN

**An AI-Driven, Open-Source 4G/5G Self-Organizing Network (SON) Simulator & Digital Twin Builder**

Welcome to **SyntheticRAN**, a research and development project dedicated to advancing modern telecommunications through Artificial Intelligence and Synthetic Data. 

This project addresses a major bottleneck in telecom research: the lack of open, large-scale, and standardized network configuration data. SyntheticRAN procedurally generates 3GPP-compliant Synthetic Configuration Management (CM) and Performance Management (PM) datasets. By integrating geospatial data and advanced physical-layer simulators, it creates a sandbox for autonomous network optimization.

## 🚀 Vision & Advanced Features

* **Procedural 3GPP Data Generation:** Generates statistically realistic 4G (LTE) and 5G (NR) cell parameters strictly adhering to 3GPP TS 28.541 Network Resource Models.
* **Geospatial & Topological Mapping:** Integrates with OpenStreetMap (OSMnx) and Geopy to place synthetic cells into real-world geographic locations, calculating realistic azimuths, distances, and topological relationships.
* **NVIDIA Sionna Integration:** Bridges synthetic network data with NVIDIA's Sionna library to create Digital Twins, enabling ray-tracing and 5G physical-layer simulations in dense urban environments.
* **Comprehensive SON Algorithms:** Acts as a testbed for modern Self-Organizing Network features:
  * **PCI & RSI Planning:** Autonomous Mod-3 rule applications and collision avoidance.
  * **CCO (Coverage and Capacity Optimization):** AI-driven Tx Power and Electrical Tilt (RET) adjustments.
  * **MRO (Mobility Robustness Optimization):** Handover parameter tuning to reduce drop rates and ping-pong handovers.
  * **RCA (Root Cause Analysis):** Machine learning models to detect anomalies like Overshoot, Cross-Feeder, and Capacity Bottlenecks.

## 🛠️ Tech Stack
* **Language:** Python
* **Data Synthesis & ML:** Scikit-learn, SDV (CTGAN), Pandas
* **Simulation & Digital Twin:** NVIDIA Sionna, TensorFlow
* **Geospace & Topology:** OSMnx, NetworkX, Geopy

## 📂 Project Structure
*(Repository structure is actively being built. Modules and synthetic datasets will be pushed in phases.)*

## 📬 Contact
This project is being developed independently to explore the intersections of AI, Synthetic Data, and Telecommunications. 

If you have any questions, ideas, or would like to discuss the project, feel free to reach out:
**Email:** berkozkursun@gmail.com

## 📄 License
This project is licensed under the MIT License.
