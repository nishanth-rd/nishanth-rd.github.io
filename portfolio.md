# Nishanth Sivanandam

**Machine Learning Research Scientist** · Applied Computer Vision, VLMs, Backend Orchestration & Embedded Systems

I design and ship production ML systems across vision-language modeling, GPU media pipelines, backend orchestration, and resource-constrained hardware—bridging empirical research with embedded engineering discipline.

---

## Selected Work (Lytx)

Recent applied research and production engineering across fleet video-safety and telematics.

- **Device Health Dashboard — Backend Service:** Built and deployed the backend service consuming upstream boolean health indicators, deriving insights, and writing Parquet summary stats to surface silent dashcam failures (non-recording SD cards, misaligned cameras, sensor faults). Designed connectors for S3, Redshift, OpenSearch, Redis, and DynamoDB with internal state management and stage-wise execution orchestration to drive automated remediation and trend visibility. Used spec-driven development and Claude Code to accelerate delivery.
- **Zero-Shot Driver Behavior Detection:** Built an end-to-end MP4-to-VLM inference and post-processing pipeline to detect in-cabin driver behavior across day/night lighting and varied cabin types without retraining the open-source VLM. Benchmarked system accuracy on a labelled in-house dataset and suppressed VLM hallucinations via chain-of-thought prompting, evidence-based rule chains, and pre-/post-processing tuning.
- **Uncertainty & Drift Scoring:** Developed a lightweight post-processing classifier over open-source VLM output token confidence scores to classify driver behavior with high precision—leveraging high-confidence summary predictions without retraining the VLM.
- **Camera Fault & Obstruction Detection:** Designed and deployed a cloud-based OpenCV and VLM detection system (with CSM sub-category labeling) to catch auxiliary camera faults—obstruction, color distortion, banding, and menu-screen issues—on a recurring monthly schedule for long trailer trucks.
- **Video De-Identification Optimization:** Optimized cloud NVIDIA GPU video de-identification pipelines (face and license plate blurring) via custom GStreamer workflows, recompiled OpenCV packages, memory-leak resolution, pruning, and TensorRT FP16 conversion—substantially increasing frame throughput with minimal accuracy impact.
- **Cabin Passenger Counting:** Designed and iteratively trained in-cabin person detection models on cross-domain transit video (LatAm and Africa) to flag unauthorized vehicle use and fare theft against configured trip counts, tackling nighttime and multi-row occlusion challenges. Extended the system to minimum-occupancy use cases.
- **Bad Turn Detection:** Formulated the initial lateral G-force sensor detection method and data collection pipeline for bad turns in long trailer trucks, enabling driver coaching and establishing the baseline for team iteration.

---

## Independent Projects & Open Knowledge

- **MobileNetV2 Quantization on Intel Ultra 5 NPU:** Trained PyTorch MobileNetV2 with quantization-aware training (QAT) on a Google Colab T4 GPU (COCO person dataset), exported to ONNX, and deployed via ONNX Runtime on a Windows Intel Ultra 5 NPU at **65+ FPS** real-time inference.
- **Tech & AI Research Hub:** Structured Markdown research library spanning 10 domains and 39 sub-topics, backed by zero-dependency Node.js validation scripts and agent-friendly maintenance runbooks (MIT / CC-BY-4.0). [nishanth-rd/research](https://github.com/nishanth-rd/research)
- **Knowledge Index Dashboard:** Self-contained single-page HTML portal centralizing learning and research repositories, packaged with Docker and GitHub Pages deployment. [nishanth-rd/home](https://github.com/nishanth-rd/home)
- **Research Tracking Automation:** Scheduled ChatGPT workflow automating frontier lab discovery, Trello board inspection, and incremental update logging.
- **Sherlock — Red Rotary Phone (IoTBLR Collaboration):** Hobby Raspberry Pi Node.js IoT project integrating GPIO, Bluetooth beacons, audio playback, and Cloudant. [snishanth512/Sherlock](https://github.com/snishanth512/Sherlock)

---

## Embedded Engineering Background

Prior to machine learning research, I spent six years building production embedded software and IoT systems.

- **RiRo Technologies:** Embedded C/C++ firmware on STM32L0 microcontrollers, companion Raspberry Pi gateway software, LoRaWAN stack porting, and custom LoRa packet encoding/decoding for cloud ingestion.
- **Altiux Innovation:** Linux Hardware Abstraction Layers (WiSUN, IEEE 802.15.4, Zigbee) across Samsung Artik, Intel Galileo, and TI CC2538; custom Linux kernel I2C character drivers; Raspberry Pi Smart Agriculture sensor porting; Contiki OS smart street lighting with TUN/TAP bridging; OpenThread, LWM2M, and LoRa integration.

---

## Publication

**Intrusion Detection System for Bluetooth Mesh Networks using Machine Learning**  
*IEEE I4Tech 2022* · International Conference on Industry 4.0 Technology, Pune, India (pp. 1–6)  
Lightweight supervised ML classifiers (`Scikit-Learn`, `NumPy`, `Pandas`) detecting routing anomalies in high-density Bluetooth Mesh networks. [DOI: 10.1109/I4Tech55392.2022.9952758](https://doi.org/10.1109/I4Tech55392.2022.9952758)

---

## Technical Stack

| Layer | Technologies |
| :--- | :--- |
| **ML & AI** | PyTorch, TensorFlow, Scikit-Learn, OpenCV, NumPy, Pandas, VLMs, LLMs, QAT, uncertainty & drift scoring, sensor fusion |
| **Optimization & Backend** | TensorRT FP16, ONNX Runtime, Intel NPU, pruning, GStreamer, Python, SQL, Parquet, S3, Redshift, OpenSearch, Redis, DynamoDB |
| **Embedded & IoT** | Embedded C/C++, Linux kernel drivers, I2C, HAL design, Contiki OS, TUN/TAP, STM32L0, Raspberry Pi, LoRaWAN, WiSUN, Zigbee, OpenThread, LWM2M |

---

## Education

- **M.Tech, Industrial Intelligent Systems** — Amrita University, Coimbatore · Gold Medalist
- **PG Diploma, Embedded System Design** — CDAC, Bangalore
- **B.Tech, Electronics & Communication Engineering** — Amrita University, Coimbatore · First Class
