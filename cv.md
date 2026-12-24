# Nishanth Sivanandam

**Machine Learning Research Scientist** · Edge AI, Computer Vision & Embedded Systems

For technical depth and system case studies beyond this CV, see [portfolio.md](./portfolio.md).

---

## Summary

Machine Learning Research Scientist combining low-level embedded systems engineering with applied ML research in computer vision, sensor fusion, spatio-temporal analytics, backend orchestration, and model optimization. Works through empirical research, systematic failure analysis, benchmarking, Agile collaboration, and technical documentation.

---

## Technical Skills

- **ML & AI:** PyTorch, TensorFlow, OpenCV, Scikit-Learn, NumPy, Pandas, Vision-Language Models (VLMs), LLMs, semantic embeddings, uncertainty and drift scoring, sensor fusion, spatio-temporal analytics
- **Optimization & Data:** Model quantization (QAT) and pruning, TensorRT FP16 (`nvidia-tensor-rt-fp16`), ONNX / ONNX Runtime, Intel NPU deployment, profiling, GStreamer on NVIDIA GPUs, Python, SQL, Parquet, data pipelines, edge hardware porting
- **Backend & Cloud Data Stores:** Amazon S3, Redshift, OpenSearch, Redis, DynamoDB, connector design, internal state management, stage-wise execution orchestration
- **Embedded & IoT:** Embedded C/C++, Linux kernel character drivers, I2C, Hardware Abstraction Layers (HAL), Contiki OS, TUN/TAP bridging, STM32L0, Raspberry Pi, Samsung Artik, Intel Galileo, TI CC2538, LoRaWAN, WiSUN, IEEE 802.15.4, Zigbee, OpenThread, LWM2M

---

## Experience

### Lytx — Machine Learning Scientist (Hybrid)
*Bengaluru, India · July 2022 – Present*

Researches, benchmarks, and deploys product-integrated computer vision, multi-modal, backend orchestration, and data engineering pipelines across heterogeneous edge platforms and vehicle telematics systems.

- **Device Health Dashboard — Backend Service Development (Q3–Q4 2026):** Developed and deployed the backend service application for a production video-safety dashcam health dashboard surfacing silent field failures (non-recording SD cards, degraded or misaligned camera views, unnoticed sensor faults) and supporting automated remediation workflows (device reboot, reconfiguration, RMA, physical support, stakeholder notifications). Consumed boolean health-indicator signals produced by another team, derived insights, and output summary statistics as Parquet files; designed connectors for S3, Redshift, OpenSearch, Redis, and DynamoDB with internal application state management and sequential stage-wise execution orchestration. Applied spec-driven development and used Claude Code to accelerate delivery. Enabled cross-functional fleet-wide health monitoring across 5K companies and 1M devices with past `n`-month trend tracking and timely downtime notifications.
- **Zero-Shot Driver Behavior Detection:** Developed an end-to-end system (MP4 video → VLM inference → algorithm-based post-processing) to detect in-cabin driver behavior across varied conditions (day/night, vehicle cabin types) without retraining the open-source VLM, aiming to automate manual human labeling for accelerometer-triggered events. Benchmarked system accuracy on a labelled in-house dataset and suppressed false positives from VLM hallucinations using chain-of-thought prompting, evidence-based rule chains, and pre-/post-processing and inference-parameter tuning—improving accuracy from 20% to 70%+.
- **Uncertainty & Drift Scoring:** Built a lightweight post-processing classifier over open-source VLM output token confidence scores to classify driver behavior without retraining the VLM, leveraging high-confidence summary text predictions for high precision despite limited open-source VLM accuracy on unseen data.
- **Camera Fault & Obstruction Detection:** Designed and developed a cloud-deployed hybrid OpenCV and VLM detection system (with CSM for sub-category labels such as dirt-on-lens) to catch auxiliary vehicle camera faults (obstruction, color distortion, banding, menu-screen issues) caused by weather, dust, water droplets, processor/heating issues, and mount/alignment faults. Iteratively collected data, benchmarked, and tuned performance to achieve 90+ precision; enabled monthly interval checks for long trailer truck vehicles.
- **Video De-Identification Optimization:** Optimized cloud-server NVIDIA GPU video de-identification pipelines (face and license plate blurring) using custom GStreamer workflows and recompiled OpenCV packages. Resolved Python-GStreamer memory leaks through library-version experimentation, tuned encoder/decoder plugin selection, and applied pruning and `nvidia-tensor-rt-fp16` conversion—increasing throughput from 5 FPS to 15 FPS with minor, acceptable accuracy drop.
- **Cabin Passenger Counting:** Designed and iteratively trained in-cabin person detection models across cross-domain datasets (LatAm and Africa transit environments) to detect fare theft and unauthorized vehicle use by matching passenger counts to fleet-manager-configured limits during official trips. Addressed nighttime and multi-row occlusion challenges via failure root-cause analysis. Enabled on 5K+ vehicles (~500/month average growth) and extended to minimum-occupancy use cases.
- **Bad Turn Detection:** Formulated the initial sensor-based (lateral G-force) detection method and data collection pipeline for bad turns in long trailer trucks navigating tight urban and non-urban spaces, enabling driver coaching and establishing the foundation for iterative team improvements.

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

## Selected Personal & Open-Source Projects

- **MobileNetV2 Quantization on Intel Ultra 5 NPU (Dec 2026):** Trained a PyTorch MobileNetV2 model on a Google Colab T4 GPU with quantization-aware training (QAT) on the COCO person dataset, exported to ONNX, and deployed via ONNX Runtime on a Windows Intel Ultra 5 NPU at 65+ FPS real-time inference (79+ accuracy on COCO test dataset; exact metric definition not verified).
- **Tech & AI Research Hub (`nishanth-rd/research`):** Topic-based Markdown knowledge library across 10 domains and 39 sub-topics with zero-dependency Node.js validation scripts and agent-friendly maintenance runbooks (MIT / CC-BY-4.0). [GitHub](https://github.com/nishanth-rd/research)
- **Knowledge Index Dashboard (`nishanth-rd/home`):** Minimal self-contained HTML dashboard centralizing learning and research repository navigation, with Docker (`nginx:alpine`) preview and GitHub Pages deployment. [GitHub](https://github.com/nishanth-rd/home)
- **Automated Research Tracking Workflow:** ChatGPT scheduled task automating frontier lab/research discovery, Trello board inspection, and incremental update appending.
- **Sherlock — Red Rotary Phone (IoTBLR Hobby Collaboration, 2015):** Node.js Raspberry Pi IoT application using GPIO, Bluetooth beacons (`bleacon`), audio playback (`omx-manager`), and Cloudant in collaboration with the IoTBLR team. [GitHub](https://github.com/snishanth512/Sherlock)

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
