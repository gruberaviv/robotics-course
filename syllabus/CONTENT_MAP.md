# Content Map — What Lives Where

## GitHub (this repo) — code, labs, demos

### Unit 1 — Intro
- `lab/` — empty (no coding lab, demo videos linked in slides)

### Unit 2 — Robot Vision
- `lab/lab02_edge_detection.ipynb` — Sobel, Canny, morphology in Python/OpenCV
- `lab/lab02_moments.ipynb` — orientation via central moments
- `demos/demo02_live_camera.py` — live camera feed + edge detection

### Unit 3 — Deep Learning for Vision
- `lab/lab03_cnn_basics.ipynb` — convolution, pooling, forward pass by hand, then PyTorch
- `lab/lab03_object_detection.ipynb` — YOLO demo on manufacturing images
- `demos/demo03_filter_viz.py` — visualize convolution filters

### Unit 4 — Foundation Models for Robotics
- `lab/lab04_vlm_demo.ipynb` — query GPT-4o / Gemini with robot-scene image
- `lab/lab04_compare_cv_vs_vlm.ipynb` — classical CV pipeline vs VLM on same image
- `demos/demo04_hf_spaces.md` — guided walkthrough of Hugging Face Spaces demo

### Unit 5 — Mobile Robots
- `lab/lab05_odometry.ipynb` — odometry error accumulation, reproduce exam Q2c
- `lab/lab05_slam_intro.ipynb` — 2D SLAM simulation
- `demos/demo05_webot_nav.py` — WeBots navigation script

### Unit 6 — Additive Manufacturing & G-Code
- `lab/lab06_gcode_parser.ipynb` — parse and visualize G-code paths
- `demos/demo06_generate_gcode.py` — generate simple G-code from geometry

### Unit 7 — Maintenance Motivations
- `lab/lab07_lcc.ipynb` — LCC formula calculator, sensitivity analysis

### Unit 8 — Smart Maintenance + Digital Twins
- `lab/lab08_predictive_maintenance.ipynb` — train anomaly detector on sensor data
- `demos/demo08_digital_twin_concept.ipynb` — simple state-machine digital twin

### Unit 9 — SAM + SAM3
- `lab/lab09_sam_formulation.ipynb` — implement SAM objective function, vary parameters
- `lab/lab09_tbnl_demo.ipynb` — run TBNL on SAM3 simulation data (links to TBNL repo)
- `demos/demo09_bayesian_network_viz.ipynb` — visualize learned BN structure, LLM interpretation

### Unit 10 — Agentic AI in Manufacturing
- `lab/lab10_claude_gcode.ipynb` — prompt Claude to generate G-code, evaluate output
- `lab/lab10_maintenance_agent.ipynb` — build a 3-tool maintenance agent (sensor → predict → order)
- `demos/demo10_multi_agent.py` — two-agent loop: planner + executor

### Unit 11 — IoT & CPS
- `lab/lab11_iot_pipeline.ipynb` — simulate sensor → cloud → decision pipeline
- `demos/demo11_raspberry_pi_setup.md` — hardware setup guide

### Unit 12 — Future
- `lab/` — final project template notebook
- `demos/demo12_quantum_teaser.ipynb` — D-Wave QUBO formulation of a simplified SAM problem

---

## Google Drive — slides, documents, exams

```
Google Drive/
  קורס תכן מערכות ייצור ורובוטיקה/
    סילבוס/                    ← syllabus DOCX/PDF
    1: מבוא + רובוטיקה/        ← Unit 1 slides (PPTX)
    2: ראית רובוט/             ← Unit 2 slides
    3: ראיה FM/                ← Unit 3-4 slides
    4: ייצור מתווסף/           ← Unit 6 slides
    5: רובוטים ניידים/         ← Unit 5 slides
    6: מוטיבציות תחזוקה/       ← Unit 7 slides
    7: אחזקה לומדת/            ← Unit 8 slides
    9: הקצאת חלפים/            ← Unit 9 slides
    [NEW] 10: Agentic AI/      ← Unit 10 slides
    [NEW] 11: IoT Edge/        ← Unit 11 slides
    בחינה/                     ← Exam files (private)
    נוכחות/                    ← Attendance
```
