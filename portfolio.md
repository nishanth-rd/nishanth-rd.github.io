# Nishanth Sivanandam

**Machine Learning Research Scientist** · Edge AI, Computer Vision & Embedded Systems

This page covers the technical depth behind my work: the systems problems worth solving, how research translates to constrained hardware, and the thread connecting low-level embedded engineering to modern vision-language modeling.

---

## How I Work

I sit at the boundary between applied ML research and production systems engineering. My default workflow starts with framing the real-world failure mode, building a reproducible baseline, and running systematic error analysis before adding model complexity.

- **Empirical iteration:** Prefer controlled experiments, ablation-style comparisons, and failure inspection over intuition when adapting models to open-world data.
- **Edge-first thinking:** Treat memory, latency, thermal envelopes, and pipeline overhead as first-class design constraints rather than deployment afterthoughts.
- **Cross-stack debugging:** Move comfortably from Python notebooks and PyTorch graphs down to GStreamer stages, Linux kernel drivers, and microcontroller firmware.
- **Collaborative delivery:** Pair applied research with clear technical documentation and Agile engineering practices so experiments transition cleanly into product systems.

---

## Applied Research & Systems Case Studies

A look at the problem statements, design trade-offs, and technical approaches from my recent work across applied computer vision, multi-modal inference, backend orchestration, and edge deployment at Lytx.

### Device Health Dashboard — Backend Service Development
- **Problem:** Video-safety dashcam devices can fail or go offline silently—non-recording SD cards, degraded or misaligned camera views unsuitable for analysis, and unnoticed sensor faults—leaving fleet managers exposed during incidents.
- **Approach:** Recently built and deployed the backend service application for a production device health dashboard. Consuming boolean health-indicator signals produced by another team, the service derives insights and surfaces summary statistics as Parquet files. Architected the backend around S3, Redshift, OpenSearch, Redis, and DynamoDB connectors with internal application state management and sequential stage-wise execution orchestration to feed automated remediation workflows (device reboot, reconfiguration, RMA, physical support, and stakeholder notifications). Applied spec-driven development and leveraged Claude Code to accelerate delivery of the backend service.
- **Takeaway:** Turning upstream boolean signals into reliable, stage-orchestrated fleet diagnostics helps cross-functional teams act on silent hardware failures before they affect safety coverage.

### Zero-Shot Driver Behavior Evaluation
- **Problem:** Evaluating accelerometer-triggered anomaly events across varied fleets and regions traditionally depends on costly localized data collection and repeated domain fine-tuning.
- **Approach:** Designed an end-to-end framework combining open-source Vision-Language Models (VLMs) and LLMs with semantic embeddings extracted from pretrained vision encoders to assess events without localized fine-tuning.
- **Takeaway:** Decoupling semantic understanding from per-region annotation overhead makes it practical to explore new event categories and edge cases faster.

### Uncertainty & Drift Scoring at the Edge
- **Problem:** Open-world video and multi-modal inputs shift continuously across lighting, weather, mounting angles, and geography, leaving VLM/LLM pipelines exposed to confident hallucinations.
- **Approach:** Formulated a confidence-scoring method for VLM/LLM inference under data drift to surface predictive uncertainty directly at the edge.
- **Takeaway:** Separating high-confidence predictions from uncertain ones gives downstream systems a principled way to guard against silent failures.

### Auxiliary Camera Fault & Obstruction Detection
- **Problem:** When vehicle cameras are partially blocked, dirty, or otherwise degraded, downstream vision models silently lose reliability.
- **Approach:** Built an edge inference service pairing VLMs and CSM to classify camera lens obstructions and faults into actionable sub-categories, including dirt-on-lens detection.
- **Takeaway:** Treating sensor health as a model-level observability problem protects every perception feature built on top of the camera stream.

### Video De-Identification Pipeline Optimization
- **Problem:** Privacy-preserving license plate masking and de-identification have to keep up with real-world video throughput without blowing up compute budgets.
- **Approach:** Customized the GStreamer processing layer on NVIDIA GPUs and combined model quantization, pruning, and stage-level profiling to remove bottlenecks across both inference and media transport.
- **Takeaway:** End-to-end latency rarely improves from model changes alone; profiling the full media pipeline reveals where real speedups live.

### Lighting-Resilient Cabin Analytics & Representation Reuse
- **Problem:** Interior vehicle cabin video varies drastically across lighting conditions and operating environments, such as transit fleets across Latin America and Africa.
- **Approach:** Developed deep learning models robust to challenging lighting for passenger counting, then adapted the learned embeddings to support downstream tasks including hijacking detection, transit volume modeling, and productivity tracking.
- **Takeaway:** Well-structured intermediate representations amortize research cost across multiple safety and operations use cases.

### Lateral Dynamics for High-Speed Turn Safety
- **Problem:** High-speed turns in long trailer vehicles carry elevated rollover and collision risks that demand reliable, physically grounded detection.
- **Approach:** Modeled lateral G-force signals to flag unsafe turning behavior and support driver coaching workflows.
- **Takeaway:** Not every safety signal requires heavy vision models—aligning the sensing modality with the underlying physics keeps solutions lightweight and interpretable.

---

## From Silicon to Models

Before focusing on machine learning research, I spent six years building embedded software, Linux drivers, and IoT networking stacks. That background shapes how I design ML systems today.

- **Low-power telemetry & field-to-cloud links (RiRo Technologies):** Wrote Embedded C/C++ firmware for STM32L0 microcontrollers alongside Raspberry Pi gateway software for industrial monitoring networks. Ported open-source LoRaWAN stacks to custom hardware and implemented a custom LoRa packet encoder/decoder bridging field devices to LoRa Cloud Server ingestion and dashboard streaming.
- **Industrial IoT gateways & kernel engineering (Altiux Innovation):** Built modular Linux Hardware Abstraction Layers (HALs) supporting WiSUN, IEEE 802.15.4 RF, and Zigbee across Samsung Artik, Intel Galileo, and TI CC2538 platforms. Authored custom Linux kernel character drivers for low-level I2C communication with companion user-space utilities, ported WiSUN stacks to Raspberry Pi for Smart Agriculture data collection, architected Contiki OS smart street lighting applications with TUN/TAP user-space bridging, and integrated OpenThread, LWM2M, and LoRa abstraction layers across cross-compilation toolchains.

**Why it matters for ML:** Working directly with interrupts, memory-constrained microcontrollers, custom drivers, and cross-compilers builds an instinct for resource boundaries, hardware interfaces, and fault tolerance—the exact skills needed when deploying vision and multi-modal models outside ideal cloud environments.

---

## Research Spotlight

### Intrusion Detection System for Bluetooth Mesh Networks using Machine Learning
**IEEE I4Tech 2022** · International Conference on Industry 4.0 Technology, Pune, India (pp. 1–6)  
Reference: [DOI: 10.1109/I4Tech55392.2022.9952758](https://doi.org/10.1109/I4Tech55392.2022.9952758)

High-density Bluetooth Mesh deployments are vulnerable to routing anomalies and attacks, yet their nodes operate under strict compute and power limits. Developed at Amrita University, this work investigates a lightweight network intrusion detection system built with supervised ML classifiers (`Scikit-Learn`, `NumPy`, `Pandas`) to flag routing anomalies without overwhelming mesh infrastructure.

---

## Technical Landscape

| Layer | Technologies & Methods |
| :--- | :--- |
| **ML Research & Modeling** | PyTorch, TensorFlow, Scikit-Learn, OpenCV, NumPy, Pandas, Vision-Language Models (VLMs), LLMs, semantic embeddings, uncertainty & drift scoring, sensor fusion, spatio-temporal analytics |
| **Optimization, Backend & Data Pipelines** | Model quantization, pruning, profiling, GStreamer on NVIDIA GPUs, Python, SQL, Parquet, S3, Redshift, OpenSearch, Redis, DynamoDB, stage-wise orchestration, video de-identification, edge inference services, failure analysis & benchmarking |
| **Embedded & Connectivity** | Embedded C/C++, Linux kernel character drivers, I2C, HAL design, Contiki OS, TUN/TAP bridging, STM32L0, Raspberry Pi, Samsung Artik, Intel Galileo, TI CC2538, LoRaWAN, WiSUN, IEEE 802.15.4, Zigbee, OpenThread, LWM2M |

---

## Academic Foundation

- **M.Tech, Industrial Intelligent Systems** — Amrita University, Coimbatore · Gold Medalist  
  Formalized the transition from embedded engineering into machine learning, robotics, and IoT systems research.
- **PG Diploma, Embedded System Design** — Center for Development of Advanced Computing (CDAC), Bangalore  
  Deepened foundations in Linux kernel architecture, device drivers, RTOS, and hardware–software co-design.
- **B.Tech, Electronics & Communication Engineering** — Amrita University, Coimbatore · First Class  
  Grounded the hardware, signals, and communications intuition carried through every stage since.
