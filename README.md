# Smile & Heart Station: Fibre vs Wi‑Fi Simulation
 
An interactive, single-file simulation that shows what a village dental and blood-pressure screening station needs from its internet connection. It runs the same visit over **fibre** and over **shared Wi‑Fi**, side by side, and includes a **remote robotic cleaning** mode built around a prototype two-link arm.
 
Built for the "Clean Teeth, Strong Hearts" pitch for Cyprus villages.
 
> **Illustrative only.** This is a teaching and pitching tool, not a medical device and not clinical guidance. The Wi‑Fi figures are assumptions, not measurements. See [Assumptions](#assumptions-and-limits).
 

## What it shows
 
The page has four tabs.
 
1. **Simulation.** Two cards, fibre and Wi‑Fi, run the same visit. You can see live video quality, packets travelling to the cloud (lost packets turn red), latency, jitter, upload speed, dropped frames and guidance delay, plus the seven visit steps. Choose 1–4 stations running at once.
2. **Comparison matrix.** Every difference between fibre and Wi‑Fi, side by side.
3. **Research.** Delay limits from telesurgery studies, EU academic work, and Cyprus internet speeds.
4. **Robotic arm.** Details of the prototype arm, an interactive pose explorer, the Raspberry Pi + Arduino control hardware, and a delay budget.
### Diagnostic mode and robotic mode
 
- **Diagnostic mode:** camera and blood-pressure station with remote dentist guidance.
- **Remote robotic cleaning mode:** adds a side view of the arm. The arm follows a moving tooth through a delayed command. A dashed red arm shows where it would be with no safety cutoff, and the tip error is shown in millimetres. If delay goes above 50 ms, or the link drops, the real arm retracts from the tooth.
## Hardware concept (robot mode)
 
```
Operator ⇄ internet (fibre) ⇄ router ⇄ Ethernet ⇄ Raspberry Pi ⇄ serial ⇄ Arduino ⇄ motors
```
 
- The **Raspberry Pi** is wired by **Ethernet**. It receives commands, sends HD video, and sends a regular heartbeat.
- The **Arduino** runs in real time. It drives the stepper motors and the DC motor, reads limit switches, and stops and retracts if commands stop arriving.
- Assumed motor split: two steppers for the joints (shoulder, elbow) and one DC motor for the tool.
## Robotic arm model
 
`dental_arm.sc` is the prototype arm, made in SolidCraft. The simulation uses its dimensions only, not the 3D mesh.
 
| Property | Value |
|---|---|
| Link lengths | L1 = L2 = 100 mm |
| Maximum reach | 200 mm |
| Shoulder height | 85 mm |
| Base | Ø90 × 35 mm |
| Joints | 2 (shoulder, elbow) plus the tool motor |
 
## Run it locally
 
No build step. Open the HTML file in a browser.
 
It loads Tailwind CSS and the Inter and JetBrains Mono fonts from public CDNs, so you need an internet connection for the styling to appear.
 
## Repository contents
 
| File | What it is |
|---|---|
| `smile_heart_station_simulation.html` | The simulation (single file) |
| `dental_arm.sc` | Prototype arm model (SolidCraft) |
| `README.md` | This file |
 
 
## Assumptions and limits
 
- Wi‑Fi latency, jitter, upload speed and dropouts are invented to look plausible for a shared village network. They worsen as you add stations.
- The tooth sweep speed (about 47 mm/s), the 15 ms motor lag and the tooth width (8–10 mm) used in the arm panels are assumptions.
- Tip force is simulated. The arm model has no force sensor or encoders.
- The prototype has two joints in one plane, so it cannot tilt the tool. Cleaning all tooth surfaces would need more degrees of freedom.
- Video camera, encode and decode can cost more delay than the network itself. The 50 ms cutoff should apply to the command heartbeat, not to the whole video loop.
- Rows marked "Assumed" in the arm tab's delay table are estimates, not measurements.
## Sources
 
- Telesurgery delay limits: *Surgical Endoscopy* (2014), [PubMed 24671353](https://pubmed.ncbi.nlm.nih.gov/24671353/); *PLOS ONE* (2022), [PMC9536636](https://pmc.ncbi.nlm.nih.gov/articles/PMC9536636/)
- Force feedback and the Tactile Internet: [arXiv 2503.14066](https://arxiv.org/pdf/2503.14066); [TU Delft thesis](https://repository.tudelft.nl/record/uuid:5c977d98-2c74-4f5d-bb18-b77aa6b7d825)
- Dental teleoperation: [Naples Federico II, arXiv 2503.21288](https://arxiv.org/abs/2503.21288)
- Greek 5G telesurgery study: [IJCARS 2023](https://link.springer.com/article/10.1007/s11548-023-02913-2)
- Video latency on Raspberry Pi: [WebRTC latency analysis](https://discourse.openrobotics.org/t/where-does-latency-in-webrtc-video-streaming-come-from-an-analysis/54566); [OctoPrint forum](https://community.octoprint.org/t/low-latency-h264-streaming-support-w-webrtc/36996/42)
- Cyprus internet speeds: [index.cy](https://index.cy/articles/internet-in-cyprus-guide/)

 
## Author
 
Michalis Michael
