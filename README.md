<h1 align="center">😄 Hi there, I'm Yanis</h1>

<p align="center"><b>Engineering Student · Data Science &amp; AI · IMT Nord Europe</b></p>

<p align="center">
  <a href="https://www.linkedin.com/in/yanis-ghazi213"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:yanisghazi27@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

I'm an engineering student in **Data Science & Artificial Intelligence** at **IMT Nord Europe**, currently on an exchange semester at **Hohai University** (Nanjing) until January 2027. I love sport, football and basketball especially, and I like using computer vision and machine learning to understand it. Previously a data scientist intern at Ponticelli Frères, where I built an absence forecasting pipeline deployed on Azure.

Currently looking for a **6-month end-of-studies internship in machine learning / computer vision starting February–March 2027**, ideally in sports analytics or player tracking.

---

## 🛠️ Tech Stack

#### Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-5C7C99?style=flat-square) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)

#### Computer Vision

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![Ultralytics YOLO](https://img.shields.io/badge/Ultralytics%20YOLO-111F68?style=flat-square) ![ByteTrack](https://img.shields.io/badge/ByteTrack-555555?style=flat-square) ![scikit-image](https://img.shields.io/badge/scikit--image-4C8CBF?style=flat-square)

#### Data & ML

![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square) ![CatBoost](https://img.shields.io/badge/CatBoost-FFCC00?style=flat-square&logoColor=black&labelColor=FFCC00) ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white) ![statsmodels](https://img.shields.io/badge/statsmodels-4A6FA5?style=flat-square) ![Sentence-Transformers](https://img.shields.io/badge/Sentence--Transformers-6B4FBB?style=flat-square) ![ChromaDB](https://img.shields.io/badge/ChromaDB-E8590C?style=flat-square)

#### Cloud & Infra

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Dagster](https://img.shields.io/badge/Dagster-4F43DD?style=flat-square&logo=dagster&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

#### Visualization & Apps

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![Gradio](https://img.shields.io/badge/Gradio-F97316?style=flat-square) ![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=flat-square&logo=powerbi&logoColor=black) ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=matplotlib&logoColor=white)

#### Human Languages

🇫🇷 French (Native) · 🇬🇧 English (C1, TOEIC 945/990) · 🇸🇦 Arabic (academic) · 🇪🇸 Spanish (academic) · 🇨🇳 Chinese (HSK3)

---

## 🔭 Featured Projects

### 🎥 [ltx-occlusion](https://github.com/yanis-ghazi/ltx-occlusion)

> Python · PyTorch · Diffusers · LTX-Video · Ultralytics YOLO · ByteTrack

Can a video generation model, used as a scene predictor, tell where pedestrians are while a fixed camera is masked for 2 seconds? On the static-camera scenes of MOT17 (13 windows, 319 pedestrians), LTX-Video conditioned on the 2 visible seconds is compared with a frozen last frame and ByteTrack + Kalman extrapolation, using the same detector and Hungarian matching against ground truth, plus a ceiling from the detector on the real video and a VAE-only ceiling. Overall the three methods tie (52%, 50% and 48% of pedestrians found after 2 s, within seed-to-seed variation); LTX-Video leads on walking pedestrians (51% against 44% for Kalman and 26% for the frozen frame) but loses static ones, partly through its autoencoder alone. Thresholds fixed on held-out windows, an automated test that the model never sees the hidden frames, and the limits stated in the README.

### 🎯 [fred-box-propagation](https://github.com/yanis-ghazi/fred-box-propagation)

> Python · PyTorch · SAM 2.1 · DVC · pytest

Box propagation for drone annotation on FRED, a dataset recorded with a Prophesee event camera next to a synchronised RGB camera. SAM 2.1 propagates a single reference box over 10 sequences (3,000 frames) from RGB and three event representations, using a NumPy/Numba port of Prophesee's decoder for the raw event files (mean IoU 0.435 on event frames against 0.163 on RGB). Drift signals computed during propagation flag the failed frames (AUROC 0.865 for the mask confidence), and a simulated annotator with a limited correction budget shows that evenly spaced keyframes beat uncertainty-guided review (mean IoU 0.533 against 0.476 at 8 corrections). Versioned as a DVC pipeline, with the limits stated in the README.

### ⚽ [football-tracking-cv](https://github.com/yanis-ghazi/football-tracking-cv)

> Python · PyTorch · Ultralytics YOLO · OpenCV · ByteTrack

Player detection, tracking, pitch calibration and re-identification from broadcast football video. End-to-end pipeline on broadcast footage: player tracking (YOLOv8x + ByteTrack), team separation, a fine-tuned ball detector, and automatic per-frame pitch calibration from a 32-keypoint pose model with RANSAC (1.3 m mean reprojection error against 22 m for a fixed homography on a high-camera-motion clip). Includes a player re-identification model written in PyTorch, with a batch-hard triplet loss and labels taken from tracker IDs (rank-1 0.72 on 21 held-out tracks).

### 🔎 [rag-scouting](https://github.com/yanis-ghazi/rag-scouting)

> Python · ChromaDB · Sentence-Transformers · Llama 3.3 70B · Gradio

Sports scouting tool with RAG, over NBA and Premier League statistics. Natural-language scouting over 1,047 players ("NBA point guard with 8+ assists and fewer than 3 turnovers"): an LLM turns the question into numeric filters, exact filtering handles the figures that embeddings can't compare reliably, and the answer is generated from the retrieved profiles. Built without LangChain, with a live demo on Hugging Face Spaces.

### 🩻 [pedwri-fracture](https://github.com/yanis-ghazi/pedwri-fracture)

> Python · PyTorch · Ultralytics YOLO · ONNX · FastAPI · Docker

Pediatric wrist fracture detection on radiographs (GRAZPEDWRI-DX, 20,327 images from 6,091 children), evaluated the way a clinician uses it: one decision per exam, a split by patient and thresholds fixed on validation. Exam-level AUC of 0.990 and 97.9% sensitivity at 90% specificity, with bootstrap confidence intervals over patients, an analysis of missed fractures by age and AO type, and a leakage study across patient, exam and image splits. Served by a FastAPI + ONNX Runtime API packaged with Docker.

### 🧠 [irm-dicom-bids](https://github.com/yanis-ghazi/irm-dicom-bids)

> Python · PyTorch · SimpleITK · Qwen2.5-7B · Pydantic · dcm2niix · BIDS

Multi-vendor brain MRI from raw DICOM to BIDS, on the Vestibular Schwannoma MC-RC collection from Imaging Data Commons (487 series, 160 patients, 4 scanner vendors). T1/T2 contrast is recognised by DICOM header rules, an open LLM with JSON output validated by Pydantic, and a 3D CNN, evaluated on unseen vendors with every patient of the test vendor removed from training. A geometry-only control (balanced accuracy 0.95) shows that volume shape alone gives away most of the class; a CNN on a fixed central block with no geometry cue still beats it (0.956 against 0.839 on unseen Siemens). All 487 series are exported to BIDS with dcm2niix (160 subjects, 427 sessions, no conversion error).

### 🛡️ [face-restoration-identity](https://github.com/yanis-ghazi/face-restoration-identity)

> Python · PyTorch · CodeFormer · GFPGAN · RestoreFormer++ · FaceNet · ArcFace

Does generative face restoration preserve identity? LFW faces degraded with blur, downscaling, JPEG, noise and a simulated CCTV chain, restored with CodeFormer (5 fidelity weights), GFPGAN and RestoreFormer++, then verified against a clean reference photo (TAR@FAR=1e-3 on 1,200 official pairs). FaceNet suggests restoration helps on strong degradations (0.27 → 0.47 at CCTV level 2), but ArcFace shows it never improves recognition, and on 32 px faces the restorers produce a convincing face of someone else (TAR 0.17 → 0.06). Also run with the face detected and aligned on the degraded frame, as on real footage.

### 🧑 [biometrie-faciale](https://github.com/yanis-ghazi/biometrie-faciale)

> Python · Scikit-learn · PyTorch · facenet-pytorch

Face recognition: LBPH, Eigenfaces and FaceNet. Comparison of the three approaches on AT&T and LFW (90.0%, 96.25% and 98.61% accuracy), with error analysis, ROC curves and t-SNE of the embeddings, written up as an IEEE-format report.

### 🏆 [worldcup-2026-prediction](https://github.com/yanis-ghazi/worldcup-2026-prediction)

> Python · NumPy · SciPy · Pandas

Monte Carlo prediction of the 2026 World Cup: Elo, Poisson and Dixon-Coles models. Dixon-Coles estimated by maximum likelihood (about 460 parameters), converted into match probabilities and fed into a simulation of the 48-team tournament (10,000 runs), including FIFA's 495-scenario table for the best third-placed teams. Backtested on the 2018 and 2022 World Cups with strict temporal separation (Brier score).


### 🎮 [Game-Mechanics-Classification-Steam](https://github.com/yanis-ghazi/Game-Mechanics-Classification-Steam)

> Python · Scikit-learn · XGBoost · Sentence-Transformers · SQLite

Computational ludology: transforming the noisy tags of more than 126,000 Steam games into a structured gameplay taxonomy. Association rules (FP-Growth), community detection (Louvain), semantic analysis with embeddings and multi-label stacking classification, across 8 documented phases with a Streamlit dashboard.

### 🎵 [spotify-genre-classification](https://github.com/yanis-ghazi/spotify-genre-classification)

> Python · Scikit-learn · XGBoost

Music genre prediction from Spotify audio features, across 23 genres, with Voting and Stacking ensembles, XGBoost and Random Forest, and strategies for class imbalance.

---

## 🌟 Interests

🏀 Basketball (R2 level) · ⚽ Football (playing, following and analysing matches) · 📹 Computer vision · 📊 Probabilistic modelling of sport
