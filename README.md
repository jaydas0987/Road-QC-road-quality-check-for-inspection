# RQIS — Road Quality Inspection System

> A tamper-proof, sensor-driven system to verify road construction quality before commissioning — removing dependence on manual inspection by lazy or corrupt officials.

---

## Introduction

India spends lakhs of crores every year constructing roads. A significant portion of this investment is wasted because newly built roads deteriorate within months of construction. The root cause is not always poor materials or poor workmanship — it is the failure of the quality inspection process itself.

Road quality inspections are currently performed manually by government officials. These officials are expected to drive the full length of a newly constructed road, assess its surface quality, conduct physical tests, and submit an honest report. In practice, this rarely happens. Inspectors check only the sections they find convenient — usually the ones that look good — and skip the rest. Contractors know this and exploit it. By the time the public notices that the road is failing, the inspection has already been signed off and the warranty period may have lapsed.

The current system relies entirely on human honesty. That is not a scalable or reliable mechanism.

RQIS is designed to make human dishonesty structurally impossible by replacing manual discretion with automated, randomised, sensor-driven verification.

---

## Our Proposed Idea

The core insight driving RQIS is simple: **if an inspector cannot predict what the system will ask them to do next, they cannot prepare for it or fake it.**

Rather than asking an official to honestly inspect a road, RQIS turns the inspection into a guided, monitored, unpredictable process where the system is always in control — not the inspector.

### How manipulation is eliminated

Every known method of cheating has a specific countermeasure built into the system:

| How they cheat | Our defence |
|---|---|
| Skip sections of the road | GPS tracks every metre — unvisited segments are flagged automatically |
| Drive too fast to collect meaningful data | Speed instructions are enforced — session pauses if the vehicle moves too fast |
| Send someone else | Face scan at login verified against Aadhaar database + device fingerprint |
| Two inspectors collude and share notes | Minimum 2-hour gap enforced between inspectors — each gets a different random sequence |
| Choose the hammer test location | Random GPS trigger — inspector only knows 500m before the stop point |
| Report good quality despite bad road | AI independently analyses raw dashcam footage — inspector report is a secondary input, not the primary one |
| Upload old or fake footage | Dashcam GPS timestamp must match session GPS coordinates in real time |
| Citizen uploads fake photos | GPS must match road location within 100m, gallery access is disabled, live camera only |

### The three verification layers

Every inspection session runs three independent location trackers simultaneously:

1. **Inspector's phone** — GPS, accelerometer, and face-verified session token
2. **Dashcam (hood-mounted)** — GPS-tagged video, every frame timestamped
3. **Car GPS tracker** — hardwired, independent of both phone and dashcam

All three must agree on location within 50 metres at all times. If any two disagree, the session is automatically flagged and the supervisor is notified. This means no single point of failure — even if an inspector tampers with their phone, the dashcam and car tracker tell a different story.

---

## What the End Product Looks Like

The full system consists of five components working together.

### Inspector Mobile App

A government-style mobile application used by field officers. The inspector logs in using their registered government mobile number (OTP sent via SMS), completes an Aadhaar-linked face scan for identity verification, and begins the inspection session.

Once the session starts, the app gives real-time driving instructions — speed band to maintain, which lane to drive in, and when to stop. Instructions are randomised and delivered 500 metres before each action (1 kilometre at high speeds) so the inspector has enough time to respond safely but not enough time to prepare the road.

The session screen shows a live road roughness graph powered by the phone's accelerometer. As the car drives over the road surface, vibration data is recorded and converted into an IRI (International Roughness Index) score per GPS segment. Smoother roads generate lower scores; rough or damaged roads generate higher scores.

### Hammer Test

At random GPS-triggered stops, the inspector is required to perform a physical hammer test. This is a standard civil engineering technique — the inspector strikes the road surface firmly with a rubber hammer and assesses the result by sound, feel, and visual inspection.

A well-compacted road sounds and feels solid on impact. A poorly compacted road or one with subsurface voids sounds hollow. Visible surface deformation, cracking, or dust displacement under the strike indicates weak material or poor compaction.

The test is recorded from two independent angles:

**Dashcam (wide angle from the hood):** Records the entire scene. Proves the inspector was physically present at the GPS location. Captures all strikes from a distance, confirming the inspector did not substitute a different location.

**Inspector's phone camera (close-up, ground level):** The inspector captures the road surface up close — before the strike, during or immediately after each strike, and a final photo showing any visible deformation, cracking, or dust displacement. These photos are GPS-tagged and timestamped automatically.

The combination of both cameras creates a complete evidence chain that is extremely difficult to fabricate. The random GPS stop point means the contractor cannot prepare that specific spot in advance.

After the hammer test, the inspector logs their observation — Good, Average, or Poor — based on what they heard and saw. This observation is stored alongside the photos and dashcam clip as a complete record.

### Driver Tablet Screen

A tablet mounted inside the inspection vehicle displays instructions in large format so the driver can safely follow speed and lane commands without the inspector needing to communicate verbally during data collection. Instructions change automatically — maintain speed, reduce speed, change to lane 2, stop for hammer test — and the screen changes colour to indicate urgency (green for normal, orange for change, red for stop).

### Admin Dashboard

A desktop portal for the Superintendent Engineer or PWD administrator. The admin registers new roads by entering GPS start and end points, road length, number of lanes, and inspection parameters including the number of laps, number of hammer tests per lap, and the speed ranges to test. The admin assigns an officer and schedules the inspection with a date and time. After inspection, the admin views AI-generated results with a per-segment road quality map, defect list, and overall pass or fail verdict. Failed inspections automatically notify the contractor.

### Citizen Report Portal

A public-facing mobile portal allowing any citizen to report road defects independently. The portal requires GPS verification — the user must be physically present at the road location. Gallery access is completely disabled; the portal opens the camera directly and only accepts live photos taken in the moment. Citizen reports are cross-referenced with the official inspection data. A road that officially passes but accumulates citizen complaints is automatically flagged for re-inspection.

---

## What We Have Done Currently

This repository contains a complete working frontend prototype of the entire system. Every screen that a judge, official, or citizen would interact with has been built and is navigable. The data behind most screens is mocked, but the user flows, logic, and interactions are fully functional.

### Inspector App (`inspector.html`)

The full inspector journey works end to end in the browser:

**Login flow:** Enter a 10-digit mobile number, receive a simulated OTP, fill in the 6-digit code, complete the face scan simulation (2.5 second mock), and arrive at the logged-in state with officer details.

**Inspection session:** A top-down scrolling road game with a moving car represents the inspection drive. The car moves forward and the instruction engine generates a genuinely randomised sequence of speed bands, lane changes, and stop commands on a random timer — the sequence is never the same twice.

**Hammer test:** Triggered automatically mid-session by the instruction engine. The inspector opens the camera, captures 3 photos of the road surface, taps a button for each hammer strike (3 required), selects their observation, and submits. The modal closes and the session resumes.

**AI results:** A coloured road segment map (green, orange, red per segment), defect list with location and severity, and a pass or fail verdict.

### Admin Dashboard (`admin.html`)

All five pages are fully navigable via both the top navigation bar and the sidebar. Every link and every button routes correctly.

- **Overview:** Stats cards and recent inspections table with working action links
- **Add Road:** Complete form with GPS coordinate inputs and inspection parameter selection
- **Schedule:** Road and officer assignment form with pre-inspection checklist
- **Results:** Scored road list with animated progress bars and a defect detail table
- **Officers:** Officer registry table

### Citizen Portal (`citizen.html`)

Complete 4-step flow: GPS location detection → live camera capture → issue description form → submission with reference number. Gallery access is explicitly disabled in the UI.

### Driver Tablet (`tablet.html`)

Instructions change automatically on a random timer between 15 and 30 seconds. The live speed counter animates realistically. Progress bar and elapsed time update every second. Four instruction types each have distinct colour themes — green, orange, red, blue.

### AI Road Analysis (`ai-analysis.html`)

This is the only screen with genuinely running machine learning. It loads TensorFlow.js and the COCO-SSD model (~2MB) directly in the browser. When a road photo is uploaded:

1. The COCO-SSD neural network runs object detection across the image
2. A custom pixel variance algorithm splits the road surface into a 10×6 grid of cells and computes local texture variance per cell — high variance indicates rough or damaged surface, low variance indicates smooth surface
3. A heatmap is drawn directly on the image — red cells indicate high damage, orange indicates rough patches, green indicates smooth surface
4. A road quality score from 0 to 100 is computed from the defect density and surface roughness
5. A segment quality bar, defect list, and animated score ring are displayed

This computation is real. Upload a photo of a road with potholes and it will score low. Upload a smooth road and it will score higher.

### Accelerometer on Real Devices

Open `inspector.html` on an actual mobile phone and navigate to the inspection session screen. The roughness graph reads the phone's real `DeviceMotionEvent` accelerometer data. Drive over a rough surface and the graph spikes in real time. On desktop, the graph is simulated with a realistic noise pattern that increases with speed.

---

## Currently Running Functions

The following is a precise list of what is genuinely functional versus what is mocked:

### Genuinely functional

| Feature | Where | Notes |
|---|---|---|
| Randomised instruction engine | `inspector.html` | Generates a different sequence every session, enforces no consecutive hammer tests |
| Scrolling road game | `inspector.html` | Canvas-based animation, car moves, markers trigger instructions |
| Hammer test modal | `inspector.html` | Strike counter, photo capture flow, observation selector, submit |
| All admin navigation | `admin.html` | Top nav and sidebar both wire to all 5 pages correctly |
| Citizen 4-step flow | `citizen.html` | GPS detect → camera → form → submission |
| Driver tablet auto-instructions | `tablet.html` | Random timer, live speed animation, progress tracking |
| TensorFlow.js COCO-SSD model | `ai-analysis.html` | Real neural network running in browser |
| Pixel variance surface analysis | `ai-analysis.html` | Real per-cell computation on uploaded image |
| Heatmap overlay on image | `ai-analysis.html` | Drawn on canvas from real analysis data |
| Road quality score | `ai-analysis.html` | Computed from actual variance and detection results |
| Accelerometer graph (mobile) | `inspector.html` | Reads real `DeviceMotionEvent` on actual phones |
| OTP input flow | `inspector.html` | Full 6-box input with auto-advance and backspace |
| Face scan simulation | `inspector.html` | 2.5s wait, camera permission request |

### Mocked (frontend simulation only)

| Feature | Current state | What it needs in production |
|---|---|---|
| OTP delivery | Any 6 digits accepted | SMS gateway (MSG91 / Twilio) + backend |
| Aadhaar face authentication | Always passes after 2.5s | UIDAI Aadhaar API + face matching |
| GPS coordinates | Hardcoded Surat coordinates | Device GPS API + road polygon matching |
| Dashcam live feed | Not integrated | Hardware dashcam + WebRTC or RTSP stream |
| Inspection data storage | No persistence | PostgreSQL + Node.js/Python backend |
| Admin data | Static, hardcoded | Database-backed REST API |
| Contractor notifications | Alert popup | Email / SMS / push notification service |

---

## Dependencies

### Runtime dependencies (all loaded via CDN — no install needed)

| Dependency | Version | Used in | Purpose |
|---|---|---|---|
| TensorFlow.js | 4.10.0 | `ai-analysis.html` | In-browser ML runtime |
| COCO-SSD model | 2.2.3 | `ai-analysis.html` | Object detection neural network |
| Google Fonts (Noto Sans) | — | All files | Typography |

### No build step required

All HTML files are fully self-contained. Open any file directly in a browser. No `npm install`, no server, no environment setup.

### To run locally

```bash
git clone https://github.com/yourusername/rqis-demo
cd rqis-demo
open index.html        # macOS
# or
start index.html       # Windows
# or just double-click index.html in your file explorer
```

### To deploy on GitHub Pages

1. Push all files to a GitHub repository
2. Go to Settings → Pages
3. Set source to the `main` branch, root folder
4. Your link will be `https://yourusername.github.io/rqis-demo`

The AI analysis page downloads the TensorFlow.js model (~2MB) on first load and then runs entirely offline.

### Planned backend dependencies (production)

| Technology | Purpose |
|---|---|
| Node.js / Python FastAPI | REST API server |
| PostgreSQL | Inspections, GPS logs, road registry, user records |
| Redis | Session state, real-time instruction synchronisation |
| AWS S3 or Google Cloud Storage | Dashcam footage storage |
| PyTorch / TensorFlow | Fine-tuned pothole and defect detection model |
| OpenCV | Video frame extraction and preprocessing |
| MSG91 or Twilio | OTP SMS delivery |
| UIDAI Aadhaar API | Face authentication and mobile number verification |
| Firebase FCM | Push notifications to inspector app |
| Google Maps Platform | Road GPS polygon mapping |
| Blockchain (IPFS or Hyperledger) | Immutable audit log of inspection sessions |

---

## Project Structure

```
rqis-demo/
├── index.html          # Landing page — links to all sections
├── inspector.html      # Inspector mobile app — full flow
├── admin.html          # Admin desktop dashboard
├── citizen.html        # Citizen report portal
├── tablet.html         # Driver tablet display
├── ai-analysis.html    # AI road surface analysis
└── README.md           # This file
```

---

*Roads are built with public money. Their quality should be verified by systems that cannot be bribed.*
