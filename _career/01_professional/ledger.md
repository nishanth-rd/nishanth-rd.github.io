# Career Ledger — Professional

Internal log of professional milestones, work outcomes, research, and career progression. Excluded from direct site publishing.

---

## Core Focus & Technical Stack

- **Type:** `professional`
- **Area:** Summary | Skills
- **Status:** `ready`
- **Summary:** Machine Learning Research Scientist combining low-level embedded systems engineering with applied ML research in computer vision, sensor fusion, spatio-temporal analytics, and model optimization. Works through empirical research, systematic failure analysis, benchmarking, Agile collaboration, and technical documentation.
- **Technical stack:** PyTorch, TensorFlow, OpenCV, Scikit-Learn, NumPy, Pandas, Python, SQL, Vision-Language Models (VLMs), model quantization and pruning, data pipelines, edge hardware porting.
- **Portfolio note:** Source material for the About and Focus Areas sections.

## Lytx — Machine Learning Scientist (Hybrid)

- **Type:** `professional`
- **Logged:** 2022-07 to present (Bengaluru, India)
- **Area:** Computer Vision | VLMs | Edge AI | Backend Engineering | Research
- **Status:** `draft`
- **Summary:** Researches, benchmarks, and deploys product-integrated computer vision, multi-modal, backend orchestration, and data engineering pipelines across heterogeneous edge platforms and vehicle telematics systems.
- **Outcomes:** Internal/employer-specific metrics, deployment counts, growth rates, and cost-savings figures were intentionally omitted from this public-repo ledger. Confirm explicitly before adding any quantitative metrics.
- **Portfolio note:** Candidate material for Experience / Applied Research highlights after selecting approved public-safe phrasing.

### Device Health Dashboard — Backend Service Development

- **Logged:** 2026-Q3 to 2026-Q4
- **Area:** Backend Engineering | Data Pipelines | Observability | Reliability
- **Status:** `draft`
- **Summary:** Developed and deployed the backend service application for a production video-safety dashcam health dashboard aimed at surfacing silent field failures (such as non-recording SD cards, degraded or misaligned camera views unsuitable for video analysis, and unnoticed sensor faults) and supporting automated remediation workflows (device reboot, reconfiguration, RMA, physical field support, and stakeholder notifications).
  - **Scope & data flow:** Consumed boolean health-indicator signals built by another team, derived actionable insights, and surfaced summary statistics as Parquet files.
  - **Architecture & orchestration:** Designed the backend application around S3, Redshift, OpenSearch, Redis, and DynamoDB connectors, with internal application state management and sequential stage-wise execution orchestration.
  - **Development workflow:** Applied spec-driven development and used Claude Code to accelerate delivery of this backend service. Optimized the workflow by tuning goals/objectives, logically splitting features into bundles, and iterating on open items during spec building using OpenSpec. Feature development from ideation to delivery took under 4 days, including automated and manual feature validations.
- **Outcomes:** Enabled downstream dashboard workflows and cross-functional teams to accelerate remediation of field production devices and improve product reliability for fleet managers during incidents.
- **Portfolio note:** Candidate material for Applied Research & Systems Case Studies (backend orchestration, observability, and fleet reliability) once approved for publication.

### Zero-Shot Driver Behavior Detection

- **Area:** VLMs | LLMs | Computer Vision | Research
- **Status:** `draft`
- **Summary:** Built an end-to-end safety framework combining open-source VLMs and LLMs to evaluate accelerometer-triggered anomaly events without localized domain fine-tuning, extracting semantic embeddings from pretrained vision encoders to reduce training and annotation overhead.

### Uncertainty & Drift Scoring

- **Area:** VLMs | LLMs | Reliability | Edge AI
- **Status:** `draft`
- **Summary:** Formulated a confidence-scoring method for VLM/LLM inference under open-world data drift to isolate predictive uncertainty at the edge and guard downstream systems against hallucinations.

### Camera Fault & Obstruction Detection

- **Area:** Computer Vision | VLMs | Edge AI | Observability
- **Status:** `draft`
- **Summary:** Designed an edge inference service using VLMs and CSM to detect auxiliary camera lens obstructions and faults with sub-category labels, improving dirt-on-lens classification.

### Video De-Identification Optimization

- **Area:** Model Optimization | GPU Pipelines | Edge AI
- **Status:** `draft`
- **Summary:** Customized the GStreamer layer on NVIDIA GPUs and applied quantization, pruning, and profiling to accelerate license plate masking and de-identification pipelines.

### Cabin Passenger Counting

- **Area:** Computer Vision | Representation Learning | Analytics
- **Status:** `draft`
- **Summary:** Developed lighting-resilient deep learning models for interior vehicle cabin video across LatAm and Africa transit environments; adapted learned embeddings for downstream safety and operations tasks (hijacking detection, transit volume modeling, productivity tracking).

### Bad Turn Detection

- **Area:** Sensor Analytics | Vehicle Dynamics | Safety
- **Status:** `draft`
- **Summary:** Handled lateral G-force-based modeling to flag high-speed turns in long trailer vehicles for driver coaching and rollover/collision risk reduction.

## RiRo Technologies — Senior Software Engineer

- **Type:** `professional`
- **Logged:** 2018-10 to 2020-09 (Hyderabad, India)
- **Area:** Embedded Systems | IoT Networking
- **Status:** `ready`
- **Summary:** Designed and deployed low-power industrial telemetry firmware and gateway software connecting field hardware to cloud routing infrastructure.
  - Developed Embedded C/C++ firmware on STM32L0 microcontrollers and companion Raspberry Pi gateway software for real-time industrial monitoring networks.
  - Ported open-source LoRaWAN communication stacks to custom hardware platforms.
  - Built a custom LoRa packet encoder/decoder utility for LoRa Cloud Server ingestion and dashboard streaming.
- **Portfolio note:** Candidate material for Experience / Embedded Systems background.

## Altiux Innovation Pvt. Ltd. — Senior Software Engineer

- **Type:** `professional`
- **Logged:** 2014-09 to 2018-10 (Bangalore, India)
- **Area:** Embedded Systems | Linux Drivers | IoT Networking
- **Status:** `ready`
- **Summary:** Engineered modular Linux device drivers, Hardware Abstraction Layers (HAL), and cross-compilation environments for industrial IoT gateway frameworks across ARM and Intel silicon.
  - Built the core Linux HAL for industrial gateways supporting WiSUN, IEEE 802.15.4 RF, and Zigbee across Samsung Artik, Intel Galileo, and TI CC2538.
  - Authored a custom Linux kernel character driver for low-level I2C communication on Samsung IoT gateway boards with companion user-space configuration utilities.
  - Developed a custom I2C sensor driver and ported the WiSUN stack to Raspberry Pi for a Smart Agriculture data collection application.
  - Architected smart street lighting applications on Contiki OS with IEEE 802.15.4 mesh devices and TUN/TAP user-space bridging.
  - Integrated OpenThread, LWM2M, and LoRa abstraction layers and stabilized cross-compilation toolchains across multiple targets.
- **Portfolio note:** Candidate material for Experience / Embedded Systems background.

## IEEE I4Tech Publication — Bluetooth Mesh Intrusion Detection

- **Type:** `professional`
- **Logged:** 2022
- **Area:** Publication | Academic Research
- **Status:** `ready`
- **Summary:** Developed a lightweight network intrusion detection system (IDS) at Amrita University using supervised ML classifiers (Scikit-Learn, NumPy, Pandas) to detect routing anomalies and attacks in high-density Bluetooth Mesh networks. Published at the 2022 International Conference on Industry 4.0 Technology (I4Tech), Pune, India, pp. 1–6.
- **References:**
  - [DOI: 10.1109/I4Tech55392.2022.9952758](https://doi.org/10.1109/I4Tech55392.2022.9952758)
- **Portfolio note:** Already listed in `README.md` under Publication.

## Academic Qualifications

- **Type:** `professional`
- **Logged:** 2009 to 2022
- **Area:** Education
- **Status:** `ready`
- **Summary:**
  - **M.Tech, Industrial Intelligent Systems** — Amrita University, Coimbatore, India (September 2020 – July 2022). Gold Medalist; coursework across ML, robotics, and IoT systems.
  - **PG Diploma, Embedded System Design** — Center for Development of Advanced Computing (CDAC), Bangalore, India (2014). Linux kernel architecture, device drivers, RTOS, and hardware-software co-design.
  - **B.Tech, Electronics & Communication Engineering** — Amrita University, Coimbatore, India (2009 – 2013). First Class.
- **Portfolio note:** Already summarized in `README.md` under Background.

