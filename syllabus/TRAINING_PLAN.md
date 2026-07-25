# 8-Week Course Rebuild & Training Plan
### Dr. Aviv Gruber × Claude | Aug–Sep 2026

Each session = one working meeting. Output = something concrete (slides updated,
notebook written, rehearsal done). Sessions marked [BUILD] produce artifacts;
sessions marked [REHEARSE] are dry runs with feedback.

---

## Week 1 — Foundations & Infrastructure

### Session 1 — Kickoff [BUILD]
Goal: Finalize the course narrative and infrastructure
- Confirm 12-unit syllabus and pillar mapping
- Push `robotics-course` repo to GitHub, confirm structure
- Decide slide template: add "pillar map" header to every deck
- Output: live GitHub repo + updated Unit 1 deck outline

### Session 2 — Unit 1 Face-lift [BUILD]
Goal: Rebuild the intro deck so it carries the entire course's narrative
- Replace old I4.0 stock slides with 2026 data
- Add "AI pillar: 2016 → 2026" timeline slide
- Add 3 robot video embed links (Optimus, Figure-03, Ocado)
- Write `unit01` README with discussion questions for Mentimeter
- Output: revised `מצגת מבוא.pptx` + session facilitation guide

---

## Week 2 — Vision Arc (Units 2 & 3)

### Session 3 — Unit 2 Lab [BUILD]
Goal: Classical vision unit gets a working Python lab
- Write `lab02_edge_detection.ipynb` + `lab02_moments.ipynb`
- Frame classical CV as "what foundation models learned from"
- Output: two runnable notebooks, updated slide outline

### Session 4 — Unit 3 Deep Learning [BUILD]
Goal: Build standalone DL-for-vision unit (split from old Unit 3)
- Write `lab03_cnn_basics.ipynb` (convolution by hand → PyTorch)
- Prepare slide outline: from perceptron to CNN to attention
- Output: notebook + 15-slide deck outline

---

## Week 3 — Foundation Models Unit (Unit 4, NEW)

### Session 5 — Foundation Models Lecture [BUILD]
Goal: Build the new "Foundation Models for Robotics" unit
- Write full 20-slide deck: narrow AI → VLMs → RT-2 → π₀ → VLAs
- Write `lab04_vlm_demo.ipynb` + `lab04_compare_cv_vs_vlm.ipynb`
- Connect to Unit 2: "compare your Sobel result to GPT-4o on the same image"
- Output: complete Unit 4 materials

### Session 6 — Rehearse Units 3 & 4 [REHEARSE]
Goal: Dry run of the two new AI vision units
- You present Unit 4 summary (15 min), I give feedback as a student
- Identify unclear moments, jargon to explain, missing examples
- Test the Hugging Face lab live — does it work in the classroom setup?
- Output: list of revisions + confidence in delivery

---

## Week 4 — Mobile Robots & AM (Units 5 & 6)

### Session 7 — Unit 5 Update [BUILD]
Goal: Update mobile robots with SLAM + real AMR cases
- Write `lab05_odometry.ipynb` (connects directly to exam Q2c)
- Add SLAM concept slide + Ocado/Amazon case study slide
- Output: updated Unit 5 deck + lab notebook

### Session 8 — Unit 6 Tools [BUILD]
Goal: Add coding lab to AM/G-code unit (currently lab-only)
- Write `lab06_gcode_parser.ipynb` — students parse and visualize paths
- Write `demo06_generate_gcode.py` — generate G-code from a simple shape
- Output: two files + demo script for live class

---

## Week 5 — Maintenance-SAM Arc (Units 7, 8, 9)

### Session 9 — The Arc: Narrative & Structure [BUILD]
Goal: Design the 3-unit maintenance-SAM arc as a connected story
- Map the coupling: PM demand → SAM supply → SAM3 local repair decision
- Reframe Units 7, 8, 9 as one narrative: WHY → WHEN → HOW READY
- Write `lab07_lcc.ipynb` + `lab08_predictive_maintenance.ipynb`
- Output: arc narrative document + two labs

### Session 10 — SAM3 as Anchor [BUILD]
Goal: Build Unit 9 materials with SAM3 as the AI-in-supply-chain anchor
- Write `lab09_sam_formulation.ipynb` + `lab09_tbnl_demo.ipynb`
- Write `demo09_bayesian_network_viz.ipynb` with LLM interpretation demo
- Bridge slide: "TBNL learned this structure — now watch Claude explain it"
- Output: Unit 9 complete, bridge to Unit 10 ready

---

## Week 6 — Agentic AI Unit (Unit 10, NEW)

### Session 11 — Agentic AI Lecture [BUILD]
Goal: Build the new "Agentic AI in Manufacturing" unit
- Write full 20-slide deck: what is an agent → Code as Policies → multi-agent manufacturing
- Write `lab10_claude_gcode.ipynb` (prompt Claude to generate G-code, critique it)
- Write `lab10_maintenance_agent.ipynb` (3-tool agent: sensor → predict → order)
- Output: complete Unit 10 materials

### Session 12 — Rehearse the SAM3 → Agentic AI Bridge [REHEARSE]
Goal: Rehearse the handoff from Unit 9 to Unit 10 — the course's strongest moment
- Dry run: you present the SAM3 → agent bridge (10 min), I give feedback
- Test `lab10_claude_gcode.ipynb` live — Claude output is unpredictable, prepare responses
- Output: polished transition, confident delivery of the LLM-in-manufacturing story

---

## Week 7 — IoT, Future & Quantum (Units 11 & 12)

### Session 13 — Units 11 & 12 [BUILD]
Goal: Complete the last two units
- Update Unit 11: tighten IoT content, add cyber-physical framing
- Build Unit 12: student project guidelines + quantum teaser (25 min segment)
- Write `demo12_quantum_teaser.ipynb` — D-Wave QUBO on simplified SAM problem
- Connect quantum to your Nuclear Engineering background in the slide notes
- Output: Units 11 + 12 complete

---

## Week 8 — Full Rehearsal & Polish

### Session 14 — Full Run: Units 1 + 4 [REHEARSE]
Goal: Full dry run of the two most important new sessions
- You deliver Unit 1 (intro + I4.0 narrative, 30 min), Unit 4 (Foundation Models, 30 min)
- I play critical student + give structured feedback
- Output: final revisions list

### Session 15 — Full Run: Units 9 + 10 [REHEARSE]
Goal: Full dry run of the maintenance-SAM-Agentic arc
- You deliver the SAM3 anchor (20 min) + Agentic AI intro (20 min)
- Test all live demos end-to-end (TBNL, Claude API, BN visualization)
- Output: everything demo-ready, contingency plans for API failures

### Session 16 — Wrap & Open Issues [REHEARSE]
Goal: Final calibration before semester starts
- Review all 12 unit readiness (slide, lab, demo)
- Confirm GitHub repo is student-ready
- Set up Mentimeter templates for first 3 sessions
- Agree on Discord/WhatsApp channel setup for async Q&A
- Output: course launch checklist — green across the board

---

## Summary Timeline

| Week | Sessions | Focus |
|------|----------|-------|
| 1 | 1, 2 | Infrastructure + Unit 1 |
| 2 | 3, 4 | Vision arc labs |
| 3 | 5, 6 | Foundation Models (build + rehearse) |
| 4 | 7, 8 | Mobile Robots + AM labs |
| 5 | 9, 10 | Maintenance-SAM arc |
| 6 | 11, 12 | Agentic AI (build + rehearse) |
| 7 | 13 | Units 11 + 12 |
| 8 | 14, 15, 16 | Full rehearsals |

**Total: 16 sessions over 8 weeks (~2/week)**
