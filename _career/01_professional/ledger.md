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
- **Outcomes:** Enabled cross-functional teams to monitor device health across the entire fleet (5K companies and 1M devices) in one place, track past `n`-month increasing/decreasing trends, and accelerate remediation of field production devices. Helped notify fleet managers at the right time about device downtime across vehicle groups so they could manage issues efficiently without losing subscribed service features.
- **Portfolio note:** Candidate material for Applied Research & Systems Case Studies (backend orchestration, observability, and fleet reliability) once approved for publication.

### Zero-Shot Driver Behavior Detection

- **Area:** VLMs | LLMs | Computer Vision | Research
- **Status:** `draft`
- **Summary:** Developed an end-to-end system (MP4 video input → VLM inference → algorithm-based post-processing) to detect an in-cabin driver behavior across varied scenarios (day/night lighting, different vehicle cabin types) without retraining the open-source VLM, aiming to automate manual human labeling for accelerometer-triggered events. Benchmarked overall system accuracy on a labelled in-house dataset. Suppressed false positives from open-source VLM hallucinated results and iteratively fine-tuned the system for high precision using chain-of-thought prompting and evidence-based rule chains.
  - **Core contributions:** Pre- and post-processing algorithm tuning, VLM behavior analysis, and inference-parameter fine-tuning.
- **Outcomes:** Improved system accuracy from 20% to 70%+ on the evaluated dataset through iterative system-level tuning.

### Uncertainty & Drift Scoring

- **Area:** VLMs | LLMs | Reliability | Edge AI
- **Status:** `draft`
- **Summary:** Built a lightweight post-processing classifier over open-source VLM output token confidence scores to classify driver behavior without retraining the VLM. Leveraged the selected VLM's high-confidence summary text predictions to deliver a high-precision system despite limited open-source VLM accuracy on unseen data.

### Camera Fault & Obstruction Detection

- **Area:** Computer Vision | VLMs | Cloud | Observability
- **Status:** `draft`
- **Summary:** Combined OpenCV and VLM-based issue-detection methods (along with CSM for sub-category labels such as dirt-on-lens classification) to detect auxiliary vehicle camera faults caused by weather, dust, water droplets, internal processor/heating issues, and mount/alignment problems. Triggered checks at regular monthly intervals to catch issues early for quick remediation and continuous risk detection for the vehicle, driver, and surrounding vehicles. Iteratively benchmarked and improved detection across obstruction, color distortion, banding issues, and menu-screen faults.
  - **Core contributions:** Designed and developed the detection system; iteratively collected data, benchmarked, and improved system performance.
- **Outcomes:** Achieved 90+ precision in detecting camera issues. Deployed on cloud with monthly interval checks enabled for long trailer truck vehicles.

### Video De-Identification Optimization

- **Area:** Model Optimization | GPU Pipelines | Cloud
- **Status:** `draft`
- **Summary:** Optimized cloud-server NVIDIA GPU video de-identification pipelines (blurring person faces and license plates) using custom GStreamer workflows. Focused on reducing latency, root-causing memory leaks in Python-GStreamer plugins, optimizing pipeline elements, and selecting appropriate encoder/decoder plugins for the decode → frame-level inference → blur/write-back loop. Recompiled OpenCV packages to support custom GStreamer functions. Experimented with model pruning and floating-point (FP) precision reduction with minimal accuracy drop.
- **Outcomes:** Increased pipeline throughput from 5 FPS to 15 FPS through GStreamer element workflow optimization and NVIDIA TensorRT FP16 (`nvidia-tensor-rt-fp16`) conversion, with a minor and acceptable accuracy drop. Resolved the memory leak by identifying the compatible library version through experimentation.

### Cabin Passenger Counting

- **Area:** Computer Vision | Representation Learning | Analytics
- **Status:** `draft`
- **Summary:** Developed an in-cabin person detection system for commercial vehicle interior video (across LatAm and Africa transit environments) to detect fare theft and unauthorized/illegal vehicle use by matching detected passenger counts against the fleet manager's configured count during official trips.
  - **Core contributions:** Model identification and system design, iterative model training on cross-domain datasets, failure root-cause analysis, and continuous model improvement.
  - **Key challenges:** Nighttime detection and multi-row passenger vehicles, with occlusion and partial-visibility association remaining difficult even after adding more training data.
- **Outcomes:** Enabled on 5K+ vehicles, growing by an average of 500 vehicles per month. Extended to additional use cases such as minimum vehicle occupancy.

### Bad Turn Detection

- **Area:** Sensor Analytics | Vehicle Dynamics | Safety
- **Status:** `draft`
- **Summary:** Formulated an initial sensor-based (lateral G-force) detection method to flag bad turns in long trailer trucks navigating tight spaces inside and outside cities, enabling driver coaching on turning behavior and rollover/collision risk reduction.
  - **Core contributions:** Designed the initial sensor-based detection method and built the data pipeline to collect training data for detection modeling.
- **Outcomes:** Enabled the team to establish and iteratively improve bad-turn detection based on the initial model design.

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

