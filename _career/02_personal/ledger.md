# Career Ledger — Personal

Internal log of self-directed learning, personal projects, certifications, and growth milestones. Excluded from direct site publishing.

---

## MobileNetV2 Quantization & Real-Time Person Detection on Intel Ultra 5 NPU

- **Type:** `personal`
- **Logged:** 2026-12
- **Area:** Edge AI | Model Quantization | Computer Vision
- **Status:** `draft`
- **Summary:** Ran quantization experiments with a PyTorch MobileNetV2 model on a Google Colab T4 GPU, training on the COCO person dataset with quantization-aware training (QAT), exporting the model to ONNX, and running it via ONNX Runtime on a Windows Intel Ultra 5 NPU for real-time person detection.
- **Outcomes:**
  - Achieved 65+ FPS real-time person detection inference on an Intel Ultra 5 NPU.
  - Reached 79+ accuracy on the COCO test dataset following QAT (exact evaluation metric definition not specified; `(not verified)`).
- **References:** None logged yet.
- **Portfolio note:** Candidate for an independent Edge AI / quantization case study on `portfolio.md` once ready (consider adding repo link, quantization precision, and exact accuracy metric).

## Automated Research Tracking Workflow (ChatGPT Scheduled Task)

- **Type:** `personal`
- **Logged:** 2026-12
- **Area:** AI Workflows | Automation | Research Tracking
- **Status:** `draft`
- **Summary:** Created a scheduled automation using ChatGPT to track frontier lab and research developments and keep a Trello board updated.
- **Outcomes:**
  - Automated multi-step workflow: frontier lab/research topic identification → recent updates and advancements discovery → read existing Trello board list → append new updates.
- **References:** None logged yet.
- **Portfolio note:** Candidate for an independent AI automation / tooling workflow note if curated for `portfolio.md` later.

## Tech & AI Research Hub (Open Knowledge Library)

- **Type:** `personal`
- **Logged:** 2026-12
- **Area:** Research | Knowledge Engineering | AI Tooling
- **Status:** `draft`
- **Summary:** Built and maintained a structured, topic-based Markdown research library (`nishanth-rd/research`) designed for direct GitHub code navigation, capturing 5-year macro trends and concise single-column tile summaries with keyword pills and HTTPS source links rather than year-wise paper dumps.
- **Outcomes:**
  - Organized 10 broad research domains across 39 sub-topic pages (AI & Foundations, Edge & Hardware, Mobility & Robotics, AI Engineering, AI Security & Safety, AI for Science, Open-Source ML Tools, Production Use Cases, Skills & Careers, and Startups & Frontier Bets).
  - Built zero-dependency Node.js validation and freshness scripts (`scripts/validate.js`, `scripts/check_links.js`, `scripts/get_remote_time.js`) checking layout, tile format, timestamps, URLs, Table of Contents coverage, and optional live link/DOI verification.
  - Added agent-friendly maintenance instructions (`AGENTS.md`) and runbooks under `workflows/` for updates, link/freshness audits, and adding/merging topics.
  - Dual-licensed: MIT for software code and CC-BY-4.0 for research notes and syntheses.
- **References:**
  - [nishanth-rd/research](https://github.com/nishanth-rd/research)
- **Portfolio note:** Strong candidate for an open-source / continuous research section on `portfolio.md` once ready.

## Knowledge Index Dashboard (`nishanth-rd/home`)

- **Type:** `personal`
- **Logged:** 2026-12
- **Area:** Knowledge Engineering | Learning Systems | Web Development
- **Status:** `draft`
- **Summary:** Built a minimal, self-contained single-page HTML dashboard (`nishanth-rd/home`) for centralized tracking of learning and research repositories, styled with a dark earth-and-sage palette and Inter typography.
- **Outcomes:**
  - Provides one entry point linking directly to public research indexes (`nishanth-rd/research` and `nishanth-rd/mgmt-tech-research`) alongside private ML engineering reference repositories (model development, model deployment, and model compression).
  - Packaged with a lightweight `nginx:alpine` `Dockerfile`, local preview helper (`run.sh`), and a GitHub Pages deployment workflow (`.github/workflows/deploy.yml`).
- **References:**
  - [nishanth-rd/home](https://github.com/nishanth-rd/home)
- **Portfolio note:** Candidate to pair with `nishanth-rd/research` as part of a continuous learning / knowledge systems highlight.

## Sherlock — Red Rotary Phone (IoTBLR Hobby Collaboration)

- **Type:** `personal`
- **Logged:** 2026-12 (project activity: 2015-09)
- **Area:** IoT | Embedded Systems | Hobby Project
- **Status:** `draft`
- **Summary:** Hobby project and collaboration with the IoTBLR team building a Raspberry Pi-based Red Rotary Phone application (`Sherlock-RaspberryPi`) in Node.js, combining physical hardware interaction, Bluetooth beacons, audio playback, and cloud integration.
- **Outcomes:**
  - Collaborated on the `IoTBLR/Sherlock` repository (forked at `snishanth512/Sherlock`).
  - Integrated Raspberry Pi GPIO (`rpi-gpio`), Bluetooth Low Energy beacon scanning (`bleacon`), audio playback (`omx-manager`), and Cloudant (`cloudant`), along with setup/startup scripts for Raspbian.
- **References:**
  - [snishanth512/Sherlock](https://github.com/snishanth512/Sherlock)
  - [IoTBLR/Sherlock](https://github.com/IoTBLR/Sherlock)
- **Portfolio note:** Optional early-career / hobby IoT mention showing hands-on embedded prototyping outside formal work.
