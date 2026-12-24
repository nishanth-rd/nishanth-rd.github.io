# Nishanth Sivanandam

**Machine Learning Research Scientist** · Edge AI, Computer Vision & Embedded Systems

For technical depth and system case studies beyond this CV, see [portfolio.md](./portfolio.md).

---

## Summary

Machine Learning Research Scientist combining low-level embedded systems engineering with applied ML research in computer vision, sensor fusion, spatio-temporal analytics, backend orchestration, and model optimization. Works through empirical research, systematic failure analysis, benchmarking, Agile collaboration, and technical documentation.

---

## Technical Skills

- **ML & AI:** PyTorch, TensorFlow, OpenCV, Scikit-Learn, NumPy, Pandas, Vision-Language Models (VLMs), LLMs, semantic embeddings, uncertainty and drift scoring, sensor fusion, spatio-temporal analytics
- **Optimization & Data:** Model quantization and pruning, profiling, GStreamer on NVIDIA GPUs, Python, SQL, Parquet, data pipelines, edge hardware porting
- **Backend & Cloud Data Stores:** Amazon S3, Redshift, OpenSearch, Redis, DynamoDB, connector design, internal state management, stage-wise execution orchestration
- **Embedded & IoT:** Embedded C/C++, Linux kernel character drivers, I2C, Hardware Abstraction Layers (HAL), Contiki OS, TUN/TAP bridging, STM32L0, Raspberry Pi, Samsung Artik, Intel Galileo, TI CC2538, LoRaWAN, WiSUN, IEEE 802.15.4, Zigbee, OpenThread, LWM2M

---

## Experience

### Lytx — Machine Learning Scientist (Hybrid)
*Bengaluru, India · July 2022 – Present*

Researches, benchmarks, and deploys product-integrated computer vision, multi-modal, backend orchestration, and data engineering pipelines across heterogeneous edge platforms and vehicle telematics systems.

- **Device Health Dashboard — Backend Service Development (Q3–Q4 2026):** Developed and deployed the backend service application for a production video-safety dashcam health dashboard surfacing silent field failures (non-recording SD cards, degraded or misaligned camera views, unnoticed sensor faults) and supporting automated remediation workflows (device reboot, reconfiguration, RMA, physical support, stakeholder notifications). Consumed boolean health-indicator signals produced by another team, derived insights, and output summary statistics as Parquet files; designed connectors for S3, Redshift, OpenSearch, Redis, and DynamoDB with internal application state management and sequential stage-wise execution orchestration. Applied spec-driven development and used Claude Code to accelerate delivery of the backend service.
- **Zero-Shot Driver Behavior Detection:** Built an end-to-end safety framework combining open-source VLMs and LLMs to evaluate accelerometer-triggered anomaly events without localized domain fine-tuning, extracting semantic embeddings from pretrained vision encoders to reduce training and annotation overhead.
- **Uncertainty & Drift Scoring:** Formulated a confidence-scoring method for VLM/LLM inference under open-world data drift to isolate predictive uncertainty at the edge and guard downstream systems against hallucinations.
- **Camera Fault & Obstruction Detection:** Designed an edge inference service using VLMs and CSM to detect auxiliary camera lens obstructions and faults with sub-category labels, improving dirt-on-lens classification.
- **Video De-Identification Optimization:** Customized the GStreamer layer on NVIDIA GPUs and applied quantization, pruning, and profiling to accelerate license plate masking and de-identification pipelines.
- **Cabin Passenger Counting:** Developed lighting-resilient deep learning models for interior vehicle cabin video across LatAm and Africa transit environments; adapted learned embeddings for downstream safety and operations tasks (hijacking detection, transit volume modeling, productivity tracking).
- **Bad Turn Detection:** Handled lateral G-force-based modeling to flag high-speed turns in long trailer vehicles for driver coaching and rollover/collision risk reduction.

### RiRo Technologies — Senior Software Engineer
*Hyderabad, India · October 2018 – September 2020*

- Developed Embedded C/C++ firmware on STM32L0 microcontrollers and companion Raspberry Pi gateway software for real-time industrial monitoring networks.
- Ported open-source LoRaWAN communication stacks to custom hardware platforms.
- Built a custom LoRa packet encoder/decoder utility for LoRa Cloud Server ingestion and dashboard streaming.

### Altiux Innovation Pvt. Ltd. — Senior Software Engineer
*Bangalore, India · September 2014 – October 2018*

- Built the core Linux Hardware Abstraction Layer (HAL) for industrial gateways supporting WiSUN, IEEE 802.15.4 RF, and Zigbee across Samsung Artik, Intel Galileo, and TI CC2538.
- Authored a custom Linux kernel character driver for low-level I2C communication on Samsung IoT gateway boards with companion user-space configuration utilities.
- Developed a custom I2C sensor driver and ported the WiSUN stack to Raspberry Pi for a Smart Agriculture data collection application.
- Architected smart street lighting applications on Contiki OS with IEEE 802.15.4 mesh devices and TUN/TAP user-space bridging.
- Integrated OpenThread, LWM2M, and LoRa abstraction layers and stabilized cross-compilation toolchains across multiple targets.

---

## Publication

- **Intrusion Detection System for Bluetooth Mesh Networks using Machine Learning**  
  *2022 International Conference on Industry 4.0 Technology (I4Tech), Pune, India, pp. 1–6*  
  Developed a lightweight network intrusion detection system at Amrita University using supervised ML classifiers (`Scikit-Learn`, `NumPy`, `Pandas`) to detect routing anomalies and attacks in high-density Bluetooth Mesh networks.  
  Reference: [DOI: 10.1109/I4Tech55392.2022.9952758](https://doi.org/10.1109/I4Tech55392.2022.9952758)

---

## Education

- **M.Tech, Industrial Intelligent Systems** — Amrita University, Coimbatore, India *(September 2020 – July 2022)* · Gold Medalist  
  Coursework across machine learning, robotics, and IoT systems.
- **PG Diploma, Embedded System Design** — Center for Development of Advanced Computing (CDAC), Bangalore, India *(2014)*  
  Linux kernel architecture, device drivers, RTOS, and hardware–software co-design.
- **B.Tech, Electronics & Communication Engineering** — Amrita University, Coimbatore, India *(2009 – 2013)* · First Class
