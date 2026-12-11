# Venkatesh Mishra

**B.Tech Mechanical Engineering, Indian Institute of Technology Patna, 2023–2027**

Applied work in computer vision, speech, edge AI, and LLM inference: medical imaging, industrial inspection, on-device wake words, and cost-aware model routing.

[LinkedIn](https://www.linkedin.com/in/venkatesh-mishra-399317288) · venkateshmishra1410@gmail.com

## Projects

### [NeuroRoute](https://github.com/Venkatesh1410/Neuroroute) · Dec 2026
Adaptive LLM inference planner. Scores 8 paths and routes each query across Ministral 3B, Qwen3 30B-A3B, and Kimi K2.6, with BM25 retrieval and a whitelisted tool. A live OpenRouter run reached 97.6% accuracy at 35% of the cost and 55% of the median latency of a fixed heavy pipeline. A 500-question held-out study matched that pipeline at about a quarter of the reference cost. Gemma 4 checks escalate or abstain when evidence is weak or the risk is high.

Python, FastAPI, scikit-learn, OpenRouter, SQLite · [demo](https://youtu.be/RpKueBiyBvw)

### [SteelVision AI](https://github.com/Venkatesh1410/SteelVision-AI) · May 2026 – Jun 2026
Fine-tuned ResNet18 on the NEU surface-defect set, 1,800 images and 6 classes. Validation accuracy 98.61%, macro F1 98.60%. Grad-CAM maps the defect region. The Streamlit app rejects an invalid image.

Python, PyTorch, OpenCV, Streamlit, Grad-CAM

### [AI Tissue Image Analysis](https://github.com/Venkatesh1410/AI-Tissue-Image-Analysis) · Feb 2026 – present
Histopathology pipeline with Dr. Abhishek Raj (IIT Patna) and Dr. Shreekant Bharti (AIIMS Patna). Classifiers on GLCM, LBP, colour, and structural features from 385+ patches, about 90% accuracy, with heatmaps for review. Patent in preparation. The public repo is the method and results; code and weights stay private while the patent is prepared.

Python, OpenCV, scikit-learn

### [WigglyWoosh](https://github.com/Venkatesh1410/WigglyWoosh-activity-detection) · Jun 2026
Pretrained YOLOv8n localizes a dog in video. Activity is Active or Static from motion inside the box plus a collar IMU. Detection drops are handled by holding the last box and falling back to the full frame.

Python, YOLOv8, OpenCV

### [Smart Bill](https://github.com/Venkatesh1410/Smart-Bill-) · Aug 2025 – Oct 2025
Itemized invoices with tax and discounts, and a transaction record for small shops.

### [SQL–Tableau Employee Dashboard](https://github.com/Venkatesh1410/SQL-TABLEAU-Employee-Dashboard) · Sep 2025 – Oct 2025
HR dashboard for performance, attrition, and department results. SQL views feed the reports.

### [Amazon ML Challenge](https://github.com/Venkatesh1410/amazon-ml-challenge) · Jan 2025 – Feb 2025
Product classification with text features, vectorization, and ensemble tuning.

## Experience

**Aeonix Research & Innovations LLP** — AI Sales Engineer Intern, Kolkata · May 2026 – Jul 2026

Prototyped an offline personalised wake-word detector on an NVIDIA Jetson with few-shot keyword spotting. Built the speech path: microphone streaming, Silero VAD, preprocessing, and embedding-based phrase matching.

**Groflo Media** — Founder, Kolkata / Patna · Dec 2024 – present

Studio for restaurant and retail clients, with reporting in Google Analytics and Meta Insights, plus chatbot and feedback workflows.

## Education

**Indian Institute of Technology Patna** — B.Tech, Mechanical Engineering, 2023–2027

GD Goenka Public School, North Kolkata — Senior Secondary (CBSE), 88%, 2022

Delhi Public School, North Kolkata — Secondary (CBSE), 91%, 2020

## Skills

Python, SQL, NumPy, Pandas, SciPy, PyTorch, scikit-learn, CNNs, transfer learning, LLM inference, BM25, OpenCV, Grad-CAM, OCR, Silero VAD, faster-Whisper, NVIDIA Jetson, FastAPI, Streamlit, SQLite, Git
