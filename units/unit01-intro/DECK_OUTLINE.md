# Unit 1 — Intro: Robotics & Manufacturing in the GenAI Era
## Deck Rebuild Spec (Session 1 output)

Source deck: `Google Drive/.../1: מבוא + רובוטיקה + חיישנים/מצגת מבוא.pptx` (12 slides, 2024)
Target: ~22 slides | Updated to 2026 | Coherent I4.0 narrative

---

## Slide-by-Slide Plan

### BLOCK A — Opening & Context (Slides 1–5)

**Slide 1 — Title** *(keep, update year)*
- "Robotics & Manufacturing in the AI Era"
- Dr. Aviv Gruber | Bar-Ilan University | 2026–2027
- Change: drop "Preface", update year, update subtitle

---

**Slide 2 — The Four Industrial Revolutions** *(keep structure, update design)*
- Existing content is good (1st steam, 2nd electricity, 3rd IT, 4th cyber-physical)
- Change: update to use cleaner timeline graphic, add "We are here → 4th + AI acceleration"
- Add one line: "Industry 4.0 began as a promise. GenAI is making it real."

---

**Slide 3 — What is Industry 4.0?** *(update source, condense)*
- Keep CPPS / M2M / Smart Factory concept
- Drop outdated Siemens/2015 graphic → replace with a simple definition block
- Definition: "Cyber-Physical Production Systems that are Aware, Connected, Intelligent, and Responsive"
- Source: Schwab, K. (2016). *The Fourth Industrial Revolution.* WEF.

---

**Slide 4 — The Four Pillars: Aware / Connected / Intelligent / Responsive** *(keep Capgemini framework, redesign)*
- This is your core framework slide — make it visually prominent
- Four colored quadrants, each with:
  - Pillar name
  - One-line definition
  - One 2026 example

| Pillar | Definition | 2026 example |
|--------|-----------|--------------|
| **Aware** | Systems that sense and perceive | Robot camera + VLM identifies defects in real time |
| **Connected** | Devices communicate seamlessly | 500 AMRs sharing a warehouse map |
| **Intelligent** | Data becomes decisions | LLM predicts machine failure 3 days early |
| **Responsive** | Systems act on decisions | Automated G-code adjusts print path mid-layer |

- Note for delivery: "AI was always the Intelligence pillar. GenAI is what made it explode."

---

**Slide 5 — Course Roadmap: 12 Units × 4 Pillars** *(NEW)*
- Visual map: 4 pillars as columns, 12 units as rows with dots showing which pillar each unit covers
- Students see the whole course at once and understand every unit's place in the framework

| Unit | A | C | I | R |
|------|---|---|---|---|
| 1 Intro | ● | ● | ● | ● |
| 2 Vision | ● | | | |
| 3 Deep Learning | ● | | ● | |
| 4 Foundation Models | ● | | ● | |
| 5 Mobile Robots | ● | ● | | |
| 6 AM + G-Code | | | | ● |
| 7 Maintenance | | | ● | |
| 8 Smart Maintenance | | | ● | ● |
| 9 SAM + SAM3 | | | ● | ● |
| 10 Agentic AI | | | ● | ● |
| 11 IoT / CPS | | ● | | |
| 12 Future | ● | ● | ● | ● |

---

### BLOCK B — The Intelligence Pillar Story (Slides 6–9)

**Slide 6 — AI in I4.0: The Original Promise (2011–2021)** *(NEW)*
- Narrow AI / ML was the intelligence pillar
- Examples from early I4.0: predictive maintenance with regression, quality inspection with classic CV
- Quote: "AI was listed as a pillar of Industry 4.0 before most engineers had used a neural network."
- Keep honest: the tools existed, but they were narrow, hard to deploy, required specialists

---

**Slide 7 — The GenAI Inflection Point (2022–2026)** *(NEW)*
- Timeline bar: 2022 ChatGPT → 2023 GPT-4 / Claude → 2024 multimodal / VLAs → 2025 Agentic AI → 2026 humanoid robots in factories
- One sentence per milestone, no jargon
- Punchline: "The Intelligence pillar went from 'analytics' to 'reasoning' in 4 years."
- Mention: this course was designed to teach you to work WITH this shift, not be replaced by it

---

**Slide 8 — GenAI Meets Manufacturing: What's Real Today** *(NEW)*
- Three concrete 2026 use cases, one per pillar:
  - **Aware**: Vision-Language Models inspect products without being trained on defect images
  - **Intelligent**: LLMs write G-code from natural language descriptions
  - **Responsive**: AI agents monitor spare parts inventory and trigger reorders automatically
- Each case links to a unit in this course (visual connector)

---

**Slide 9 — The Engineer's New Role** *(NEW)*
- Not "AI will take your job" — that framing is tired and inaccurate
- Real shift: the engineer who understands BOTH the physical system AND the AI layer will design the next generation of factories
- This course teaches you to be that engineer
- Simple visual: Venn diagram — "Domain knowledge (manufacturing)" + "AI literacy" = "2026 engineer"

---

### BLOCK C — 2026 Robot Landscape (Slides 10–14)

**Slide 10 — Humanoid Robots Are Here** *(NEW)*
- Tesla Optimus Gen 3: sorting battery cells at Gigafactory (real deployment)
- Figure-03 / Agility Digit: Amazon warehouse trials
- Boston Dynamics Atlas (electric): general manipulation
- Key message: humanoids are no longer research — they are in production environments
- One image per robot, no fluff
- Source: company announcements, 2025–2026

---

**Slide 11 — Collaborative Robots (Cobots): The Quiet Revolution** *(NEW)*
- Universal Robots: >80,000 cobots deployed globally
- FANUC CRX, ABB YuMi: human-robot shared workspaces
- Cobot ≠ industrial arm: designed to work next to humans, no cage
- Key message: the human-robot collaboration that I4.0 promised is now mainstream
- One real factory photo (UR/FANUC website has royalty-free images)

---

**Slide 12 — Autonomous Mobile Robots in Logistics** *(NEW)*
- Ocado: 1,100 robots on a grid, 50,000 orders/week
- Amazon Proteus/Sequoia: mixed-fleet warehouse management
- DHL, Zalando: last-mile automation
- Key message: AMRs are the "Connected" pillar made physical
- Connect forward: "In Unit 5 you will build the math behind how these navigate."

---

**Slide 13 — 3D Printing at Production Scale** *(UPDATE from existing)*
- Airbus: AM structural parts in A350
- GE Aerospace: LEAP engine fuel nozzles (AM, 25% lighter)
- Key message: additive manufacturing left the prototyping lab
- Connect forward: "Unit 6 — you will program a 3D printer using G-code."

---

**Slide 14 — Predictive Maintenance: The Intelligence Pillar in Action** *(UPDATE)*
- Siemens MindSphere: 300,000 connected machines
- GE Digital: predicted $1.5B in avoided downtime (2024)
- SAM3 mention (1 line): "In Unit 9 we look at how AI optimizes not just maintenance timing but parts allocation across the whole supply chain — this course's own research contribution."
- Students see the instructor's research embedded in the curriculum

---

### BLOCK D — Course Practicalities (Slides 15–17)

**Slide 15 — How This Course Works** *(UPDATE existing content)*
- 12 lectures + 12 labs (paired)
- Labs: Arduino, WeBots, Python/Colab, Hugging Face, Claude API
- Assessment: 40% exam, 40% final project, 20% lab attendance
- Tools you will use: listed with logos (Python, WeBots, GitHub, Colab, Claude)

---

**Slide 16 — Your GitHub Repo** *(NEW — practical)*
- Link to `github.com/gruberaviv/robotics-course`
- What's there: all lab notebooks, demo scripts, starter code
- What to do now: clone or fork the repo
- Command on screen:
  ```
  git clone https://github.com/gruberaviv/robotics-course
  pip install -r requirements.txt
  ```

---

**Slide 17 — Live Sessions vs Recordings** *(NEW — addresses student behavior)*
- University policy: all sessions recorded and available
- Recording = the content. Live session = the experience.
- Live gives you: real-time polls, live demos with unpredictable outputs, Q&A that shapes the session
- Honest: "Students who attend consistently outperform those who only watch recordings — not because of the content, but because of the calibration."

---

### BLOCK E — Unit 1 Technical Content (Slides 18–22)

*(These come from `Robotics.pptx` — the DoF, robot types, classification section)*
*(Keep most of this content, just update the design to match the new template)*

**Slide 18 — Robot Definition: What Makes a Robot?**
- Keep existing definition structure
- Add: "A robot is autonomous when it can perceive, decide, and act without human input for that specific task"
- Update: add 2026 example of each type

**Slide 19 — Degrees of Freedom (DoF)**
- Keep existing — this content is solid and exam-relevant

**Slide 20 — Robot Types: Manipulators**
- Keep existing kinematics content (Cartesian, polar, cylindrical, SCARA, articulated)
- Update images to 2026 equivalents

**Slide 21 — Robot Types: Mobile Robots**
- Add: differential drive vs omnidirectional → connects to Unit 5
- Add: AMR vs AGV distinction (AMR navigates dynamically; AGV follows fixed path)

**Slide 22 — Unit Summary + What's Next**
- Three takeaways from Unit 1
- Preview of Unit 2: "Next: we teach the robot to see"
- Mentimeter exit ticket prompt (see MENTIMETER_GUIDE.md)

---

## What to Keep from the Old Deck
- Slides 5 (history of 4 revolutions) → becomes Slide 2
- Slide 7 (Capgemini four pillars) → becomes Slide 4
- Slide 9 (Smart Objects definition) → merge into Slide 15 (course tools)
- Slides 10–11 (Smart Factory CPPS) → keep 1 slide, update source

## What to Drop
- Slides 2, 8 (Shamos 2015 EBUSINESS slides) — outdated source, poor design
- Slide 12 (Smart Buildings / Cisco) — not relevant to this course's scope
- Slide 4 (Industry Jobs table) — too busy, replace with Slide 9 (Engineer's new role)
- Slide 6 (Siemens I4.0 image) — the Capgemini four-pillar slide is better

## Design Notes
- Every slide: add top-left colored badge showing which pillar(s) it covers
- Font: Arial (already used) — keep
- Color palette: 4 colors for 4 pillars — suggest blue (Aware), green (Connected), orange (Intelligent), red (Responsive)
- Avoid walls of text — max 5 bullet points per slide, prefer visuals
