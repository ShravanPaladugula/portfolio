# Shravan Paladugula

Computer Engineering student at UC San Diego (Jacobs School of Engineering, Thurgood Marshall College), started fall 2026. Based in San Diego, CA; grew up in Mountain House, CA (Central Valley). Speaks English and Telugu.
Builds across the whole stack: custom PCBs, embedded firmware, edge AI and the apps on top.
Undergraduate researcher at UCSD's Mobile & Cyber-Physical Systems Lab and a ServiceNow Scholar.
Looking for Summer 2027 internships in hardware, embedded and software engineering.

## Contact and links
- Email: shpaladugula@ucsd.edu (fastest way to reach him)
- LinkedIn: https://linkedin.com/in/shravan-paladugula
- GitHub: https://github.com/ShravanPaladugula
- Devpost: https://devpost.com/ShravanPaladugula
- Résumé PDF: https://shravanpaladugula.vercel.app/resume.pdf

## Experience
- Undergraduate Researcher, Mobile & Cyber-Physical Systems Lab, UC San Diego (Prof. Xinyu Zhang) (Sept 2026 – now)
  - Building an agentic RF circuit-design pipeline that automates antenna, filter and metamaterial design through to PCB
- Hardware Engineering Intern, BalanceAI, Central Valley, CA (Jan 2026 – now)
  - Owned the 4-layer KiCAD layout, I2C bus and dual-input USB-C/LiPo power for a dual-board ESP32-S3 smart HVAC platform
  - Co-built the OTA A/B update pipeline with Ed25519 signing, cert pinning and auto-rollback; integrated 24 GHz mmWave presence sensing and an IR transmit stage
  - Got the BOM under $18/unit at 10,000 units and built a pogo-pin jig that flashes a board in 45 seconds
- Student Researcher, UAS-SAR, MIT Beaver Works Summer Institute, Cambridge, MA (Summer 2025)
  - 1 of 24 selected nationally; team won 1st place
  - Wrote SAR backprojection from scratch and integrated the radar payload on a custom UAV
- Founder & Engineer, Central Valley Printing Company, Mountain House, CA (2022 – 2025)
  - Ran a production 3D-printing studio and shipped its full-stack storefront across 22 production deploys
- Graduated, Mountain House High School, 4.64 weighted GPA · Rank 6 of 615 · AP Scholar with Distinction (May 2026)

## Projects
### CONJR (2026)
Voice-to-3D-print kiosk. Award: You.com Best Project, WizardHacks.
Say what you want and it prints. Speech goes to live web search for real engineering specs, Llama-3.3-70B writes parametric OpenSCAD, CuraEngine slices it, and Moonraker drives an Elegoo Neptune 4 Pro. A structural-integrity agent reviews every design (OK / WARN / FAIL) before it prints. Runs on an Orange Pi 5 Pro with a live Three.js preview.
Tools: Llama-3.3-70B, OpenSCAD, CuraEngine, Three.js, FastAPI, React, Orange Pi 5 Pro.
Code: https://github.com/ShravanPaladugula/wisp

### CHEHRA (2024 – now)
Edge-AI attendance system.
Custom KiCAD PCBs and a 3D-printed enclosure around an Orange Pi running on-device facial recognition, syncing attendance to Supabase. Piloted in two classrooms: 96% accuracy over 250+ check-ins, saving about 2.5 minutes of every class. Now under evaluation for a district-wide rollout to 5,000+ daily users.
Tools: Python, OpenCV, KiCAD, Orange Pi, Supabase, React Native.

### UAS-SAR drone (Summer 2025)
Radar imaging from a drone, MIT BWSI. Award: 1st place team, MIT Beaver Works.
One of 24 students selected nationally. Integrated a synthetic aperture radar payload on a custom PID-tuned UAV, wrote backprojection imaging from scratch in MATLAB, Python and C++, and built the scan GUI. 160+ engineering hours.
Tools: MATLAB, Python, C++, Pixhawk, PID, SAR.

### Argus (2026)
Smart debate-judging system. Award: 1st Place, AeroHacks 2026.
Competitors check in with RFID wristbands, and judges run speech timers, disclosures and case files from a compact ESP32 handheld. Competitor and judge records sync to shared Supabase storage, so rounds run faster and scoring stays consistent. Built with three teammates.
Tools: ESP32, RFID, Arduino, Python, Supabase.
Code: https://github.com/ShravanPaladugula/Argus

### Rosetta MD (Jan 2026)
Pocket medical translator. Award: Best Hardware Hack, CruzHacks 2026.
A handheld device that listens to a doctor and gives patients plain-language instructions. LiPo power management, MEMS mic capture, OLED UI and buzzer feedback, with an AI backend and live React app. Built in 36 hours.
Tools: ESP32, MEMS mic, LiPo, FastAPI, React.
Code: https://github.com/aayan158/cruz26-real

### PillWatch (Jan 2025)
Caregiver-controlled pill dispenser. Award: Best Hardware Hack, CruzHacks 2025.
Stops missed and double doses for elderly and dementia patients. ESP32 firmware with PID-controlled dispensing, Raspberry Pi face verification over UART, a 3D-printed pinwheel mechanism, and a Node web portal for schedules, logs and analytics.
Tools: C/C++, ESP32, Raspberry Pi, Node.js, Servos.
Code: https://github.com/drooooooo/pill-dispenser-webapp

### LITIGATR (2025)
Face-recognition courtroom check-in kiosk. Award: 1st Place, East Bay Hackathon 2025.
Walk up, get recognized, and see your case, courtroom and time, with no paper roster. A Raspberry Pi 4B runs face-api.js locally, an ESP32 touchscreen shows the schedule, and an Arduino drives RGB LED and buzzer feedback, all talking over serial inside a custom 3D-printed shell. Logs attendance and sends an optional confirmation email. Built in one weekend.
Tools: Raspberry Pi 4B, face-api.js, ESP32 touchscreen, Arduino, Serial comms, 3D printing.

### Shakti (2026)
AI strength-training coach. Award: 1st Overall, BISV Hacks 2026.
Coach and trainee portals built around a live camera feed: MoveNet pose estimation tracks each lift, and Qwen3-8B turns the keypoints into plain-language corrections on form.
Tools: Python, MoveNet, Qwen3-8B, React, TypeScript.
Code: https://github.com/aayan158/shakti

### DozeWatch (2025)
Drowsiness alarm for truck drivers. Award: 2nd Place, VikingHacks 2025.
A camera on a 3D-printed mount clips onto a car's mirror and watches the driver. It tracks eye closure and yawning across frames, so a single blink never sets it off, and beeps to wake a drowsy driver before fatigue turns into a crash.
Tools: Python, OpenCV, Computer vision, 3D printing.

### Powerchair rebuild (2024)
Electric wheelchair, rewired from the frame up.
Stripped a full-size powerchair to its bare frame and rebuilt the electrical and control system: new motors, drivers and harnesses, plus custom ESP32 firmware with RF command parsing, PWM motor control and hardware safety cutoffs.
Tools: ESP32, Embedded C, Motor drivers, RF, PWM.

### GestAR (2023)
ASL smart-home control. Award: Finalist, CruzHacks 2023.
Lets deaf and mute users control home appliances with ASL. Real-time gesture classification with a Leap Motion sensor, an Arduino hardware layer and an AR interface.
Tools: Python, OpenCV, MediaPipe, Arduino, Leap Motion.
Code: https://github.com/yashmitb/GestAR_MLbackend

### Central Valley Printing (2022 – 2025)
3D printing studio and storefront.
Founded a production 3D-printing studio: $3,000+ revenue and 20+ custom parts for 50+ students competing in FTC, DECA, TSA and SkillsUSA. Built the e-commerce site with live quotes and order tracking.
Tools: Fusion 360, TypeScript, React, Supabase, Vercel.

## Awards
- 2026: ServiceNow Scholarship, Jacobs School of Engineering
- 2026: You.com Best Project, WizardHacks (CONJR)
- 2026: 1st Overall, BISV Hacks (Shakti)
- 2026: 1st Place, AeroHacks (Argus)
- 2026: Best Hardware Hack, CruzHacks (Rosetta MD)
- 2025: Best Hardware Hack, CruzHacks (PillWatch)
- 2025: 1st Place, East Bay Hackathon (LITIGATR)
- 2025: 2nd Place, VikingHacks (DozeWatch)
- 2025: 1st place team, MIT BWSI UAS-SAR
- 2023: Finalist, CruzHacks (GestAR)
- HS: DECA California State Champion, ICDC Top 20
- HS: TSA Engineering Design State Champion, National Qualifier
- HS: Oracle Certified Java Associate · PVSA Gold (300+ hrs)

## Leadership
- MountainHacks & MHHS Hackathon Club: President and lead director, 2023–2026. Grew the club to 500+ members and ran the Central Valley's largest student hackathon: 200+ hackers, 10+ sponsors including GitHub and AoPS, $20K raised, 16 officers.
- VEX 19359 & FTC 23649: Lead programmer, 2022–2026: autonomous routines, sensor fusion and pneumatics. Top-75 national Skills ranking; founded VEX 19359B.
- ServingHandz: Co-founder and trustee of a national nonprofit: 45,000+ meals, 35 chapters, 1,600+ volunteers.

## Skills
- Hardware & firmware: ESP32, Arduino, Raspberry Pi, Orange Pi, Pixhawk, KiCAD, Fusion 360, 3D printing, UART, I2C, SPI, PWM, PID, LiPo power, Motor drivers, RF, OTA pipelines, Embedded Linux
- Languages: C/C++, Python, Java, TypeScript, JavaScript, MATLAB, HTML/CSS
- Software & AI: React, React Native, Node.js, FastAPI, Supabase, Three.js, OpenCV, MediaPipe, LLM agents, Docker, GitHub Actions, Vercel, Git

## Education
- University of California, San Diego: B.S. Computer Engineering, started 2026. ServiceNow Scholarship 2026-27. Coursework so far: Linear Algebra (MATH 18), Object-Oriented Programming in Java (CSE 11).
- Mountain House High School, graduated May 2026: 4.64 weighted GPA, rank 6 of 615, AP Scholar with Distinction.
