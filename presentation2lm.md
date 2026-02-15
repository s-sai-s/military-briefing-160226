# Presentation: "Anatomy of a Weapon: How Malware is Built & Defeated"

## Presentation Context

This is the second of two back-to-back cybersecurity presentations for 120 military personnel, hosted by the Central Detective Training Institute (CDTI), India. The presenter is a Senior Data Scientist. The tone is an intelligence briefing combined with a Red Team / Blue Team approach. Duration: 80 minutes. Total slides: 45. This presentation directly follows Session 1 ("The Device in Your Pocket: A Threat Assessment") and should maintain visual and thematic continuity.

## Design Specifications

- **Background:** Dark navy / black (#0a0e1a)
- **Primary text:** White (#FFFFFF)
- **Threat accent color:** Red (#E63946) — used for attack content, Red Team sections, warnings
- **Defense accent color:** Green (#2EC4B6) — used for defense content, Blue Team sections, checklists
- **Case study accent color:** Amber (#F4A261) — used for case study sections
- **Font:** Clean sans-serif (Inter, Roboto, or Segoe UI)
- **Style:** Military-clean. Minimal text per slide. No stock photos, no clip art, no decorative elements. No animations. Clean transitions only.
- **Continuity:** Same template as Presentation 1 — one cohesive operation.

---

## Slide 1 — Title Slide

**Layout:** Title centered in large white bold text. Thin red horizontal line separating title from subtitle. CDTI logo bottom-left, presenter name bottom-right. Same layout template as Presentation 1 for visual continuity.

**Text:**
- Title: ANATOMY OF A WEAPON
- Subtitle: How Malware is Built & Defeated
- Bottom: [Presenter Name] | Senior Data Scientist | Central Detective Training Institute

---

## Slide 2 — Bridge from Session 1

**Layout:** Single statement. Large font. Clean. White text on dark background.

**Text:**
- In the last session, you saw a phone get compromised through six different attack vectors.
- Now let's look under the hood — **how are these weapons actually built?**

---

## Slide 3 — Malware as a Weapon

**Layout:** Left side: a military weapon schematic silhouette (missile or ordnance blueprint-style). Right side: a code snippet silhouette (blurred, not readable — purely visual). An equals sign or double-arrow connecting them. Three attributes listed below.

**Text:**
- Title: MALWARE IS A WEAPON
- Like any weapon, it is:
- **Engineered** — designed for a specific target and mission
- **Deployed** — delivered through a calculated vector
- **Mission-driven** — reconnaissance, sabotage, or exfiltration

---

## Slide 4 — Malware Taxonomy

**Layout:** Six icons in a 2x3 grid layout. Each with a type name and a one-line description. Clean, visual, scannable.

**Text:**
- Title: THREAT TAXONOMY — KNOW THE ARSENAL
- Trojan — Disguised as legitimate software. Opens a backdoor.
- Ransomware — Encrypts your files. Demands payment for the key.
- Spyware — Silently monitors everything — keystrokes, screen, files.
- RAT — Remote Access Trojan. Full remote control. (Session 1 concept)
- Worm — Self-replicating. Spreads across networks without user action.
- Keylogger — Records every keystroke — passwords, messages, searches.

---

## Slide 5 — Session Frame

**Layout:** Bold text centered. Same format as Presentation 1's session frame slide.

**Text:**
- Title: TODAY'S BRIEFING
- I will walk you through how an attacker builds malware — step by step.
- Not to teach you to do it.
- To teach you to **recognize it, understand it, and stop it.**

---

## Slide 6 — Section Title: Red Team — Malware Construction

**Layout:** Full-screen dark background. Red accent bar at top. Red label "[ RED TEAM ]". Title below.

**Text:**
- [ RED TEAM ]
- Malware Construction — The Attacker's Workflow

---

## Slide 7 — The 5-Phase Workflow

**Layout:** Horizontal pipeline/flowchart. 5 boxes connected by arrows, left to right. Each box numbered and labeled. Red gradient. One-line description below each box.

**Text:**
- Title: THE ATTACKER'S WORKFLOW
- **1. OBJECTIVE** → **2. PAYLOAD** → **3. OBFUSCATION** → **4. PACKAGING** → **5. DELIVERY**
- Define the mission → Build the weapon → Hide from scanners → Wrap in trust → Get it to the target

---

## Slide 8 — Phase 1: Objective

**Layout:** Crosshair/target icon centered. Three mission types listed below with distinct icons for each.

**Text:**
- Title: PHASE 1: DEFINE THE OBJECTIVE
- What does the attacker want?
- **Reconnaissance** — Steal data: documents, credentials, communications
- **Sabotage** — Destroy or disrupt: encrypt files, crash systems, wipe data
- **Persistence** — Maintain long-term access: backdoor for future operations

---

## Slide 9 — Phase 2: Payload Creation

**Layout:** Terminal/console aesthetic on the left side with simplified pseudocode (not real exploit code — conceptual only). Explanation of three payload types on the right.

**Text:**
- Title: PHASE 2: BUILD THE PAYLOAD
- A payload is the core malicious code — the part that executes the mission.
- **Reverse shell:** Victim's machine connects back to attacker — bypasses firewalls
- **Downloader:** Small initial program that fetches the full malware after execution
- **Dropper:** Extracts and installs a hidden payload from within itself
- *Frameworks like Metasploit can generate payloads in minutes.*

---

## Slide 10 — Reverse Shell: How It Bypasses Firewalls

**Layout:** Diagram showing the reverse shell flow. Left: "Victim Machine" inside a corporate network behind a firewall. Right: "Attacker Machine" outside. Red arrow blocked going inbound (labeled "Blocked — firewall stops incoming connections"). Green arrow going outbound from victim through firewall to attacker (labeled "Allowed — looks like normal outbound traffic").

**Text:**
- Title: REVERSE SHELL — WHY IT WORKS
- Firewall blocks incoming connections (attacker → victim) ✗
- But allows outgoing connections (victim → attacker) ✓
- The malware makes *your machine* call *the attacker*.
- The firewall sees normal outbound traffic.

---

## Slide 11 — Phase 3: Obfuscation

**Layout:** Left side: a file icon with a red "DETECTED" stamp. Right side: same file with green "UNDETECTED" stamp. A transformation layer between them showing four obfuscation techniques as process steps.

**Text:**
- Title: PHASE 3: OBFUSCATION — HIDING FROM DEFENSES
- **Encoding/Encryption** — Payload is scrambled so scanners can't read the code
- **Polymorphism** — Malware rewrites its own code each time — new signature every copy
- **Packing** — Compressed into unreadable format, unpacks itself at runtime
- **Living Off the Land** — Uses built-in system tools (PowerShell, WMI) — nothing "foreign" to detect

---

## Slide 12 — Phase 4: Packaging

**Layout:** Three examples side by side: (1) A file icon labeled "Report.pdf.exe" with the .exe barely visible. (2) A Word document with "Enable Macros" dialog. (3) A software update popup saying "Flash Player Update Required". Each labeled with the packaging technique name.

**Text:**
- Title: PHASE 4: PACKAGING — WRAPPING THE WEAPON IN TRUST
- **Double extensions:** `Report.pdf.exe` — looks like a PDF, runs as an executable
- **Macro-embedded documents:** Word/Excel files that execute code when "Enable Editing" is clicked
- **Fake software updates:** "Your Flash Player is out of date — click to update"
- **Trojanized apps:** Real working app + hidden payload bundled together
- **Icon spoofing:** Executable file with a PDF/Word icon — visually indistinguishable

---

## Slide 13 — Phase 5: Delivery Mechanisms

**Layout:** Five delivery methods as icons arranged around a central target (victim icon). Each with a name, one-line description, and small icon.

**Text:**
- Title: PHASE 5: DELIVERY — GETTING THE WEAPON TO THE TARGET
- **Phishing Email** — Crafted message with malicious attachment or link
- **USB Drop** — Infected USB left in a parking lot or common area
- **Watering Hole** — Compromises a website the target regularly visits
- **Drive-by Download** — Visiting a page silently downloads malware
- **Supply Chain** — Malware inserted into a legitimate software update

---

## Slide 14 — Construction Summary

**Layout:** The full 5-phase pipeline repeated from Slide 7, but now each phase has a concrete example underneath.

**Text:**
- Title: FROM IDEA TO WEAPON — IN HOURS, NOT MONTHS
- **OBJECTIVE** → **PAYLOAD** → **OBFUSCATION** → **PACKAGING** → **DELIVERY**
- *Steal docs* → *Reverse shell* → *Encrypted + polymorphic* → *Fake PDF* → *Phishing email*
- Basic attack: **a few hours and free tools.**
- State-sponsored: **custom-built, zero-day, near-undetectable.**

---

## Slide 15 — Spot the Threat: Identify the Delivery Mechanism

**Layout:** Four scenarios in a 2x2 grid. Each shows a real-world situation. The audience must identify which delivery mechanism each represents.

**Text:**
- Title: SPOT THE DELIVERY MECHANISM
- **A:** Email from "IT Department" — "Urgent: Security Certificate Update" — attached: `security_update.exe`
- **B:** USB drive found on a conference room chair, labeled "Training Schedule 2025"
- **C:** Your regular news website shows "Your browser is out of date — click to update"
- **D:** Your antivirus software pushes an update that installs a hidden backdoor
- Which delivery mechanism is each one?
- Answers: A — Phishing email. B — USB drop. C — Watering hole / drive-by download. D — Supply chain attack.

---

## Slide 16 — Section Title: Deployment

**Layout:** Dark background. Red accent bar. Bold title. Subtitle below.

**Text:**
- [ RED TEAM ]
- Deployment & Impact — What happens when the weapon hits its target
- *Split view: What the victim sees vs. what the attacker sees*

---

## Slide 17 — Stage 1: Execution — The Moment of Infection

**Layout:** Split screen. Left panel labeled "VICTIM'S SCREEN": a normal Windows desktop — nothing unusual. Right panel labeled "ATTACKER'S SCREEN": a dark terminal/console showing a new session notification with target details in green text.

**Text:**
- Title: STAGE 1: EXECUTION
- VICTIM'S SCREEN: Normal desktop. The "PDF" didn't open. Must be corrupted. Moves on with their day.
- ATTACKER'S SCREEN: `New session: DESKTOP-MIL042 | User: Major_Kumar | Status: CONNECTED`
- The victim sees **nothing.** The attacker sees **everything.**

---

## Slide 18 — Stage 2: Persistence

**Layout:** Split screen. Left: "VICTIM'S SCREEN" — computer restarts normally, everything looks fine. Right: "ATTACKER'S SCREEN" — terminal showing persistence commands being executed: registry key, scheduled task, startup folder copy.

**Text:**
- Title: STAGE 2: PERSISTENCE — SURVIVING REBOOTS
- VICTIM'S SCREEN: Computer restarts normally. Everything looks fine.
- ATTACKER'S SCREEN: Registry key added. Scheduled task created. Startup folder copy installed.
- **Three backup methods** ensure the malware survives any reboot.
- "Just restart your computer" does **not** fix a real compromise.

---

## Slide 19 — Stage 3: Command & Control (C2)

**Layout:** Diagram showing the C2 communication flow. Victim's machine inside a network → encrypted outbound connection (labeled "Looks like normal HTTPS traffic") → C2 server controlled by attacker outside the network. The C2 server has a dashboard showing connected victims.

**Text:**
- Title: STAGE 3: COMMAND & CONTROL — PHONING HOME
- The malware opens an encrypted connection to the attacker's server
- To the firewall, it looks like **normal HTTPS browsing**
- The attacker sends commands through this channel
- Communication is continuous — the attacker maintains live control
- The victim's machine is now a **remote terminal** for the attacker.

---

## Slide 20 — Stage 4: Remote Control

**Layout:** Split screen. Left: "VICTIM'S SCREEN" — normal, browsing the internet, working on a document. Right: "ATTACKER'S SCREEN" — file browser showing the victim's Documents, Desktop, Downloads folders. A sensitive file highlighted. Commands executing.

**Text:**
- Title: STAGE 4: REMOTE CONTROL
- VICTIM'S SCREEN: Browsing the internet. Working on a document. Nothing unusual.
- ATTACKER'S SCREEN: Browsing victim's file system. Reading sensitive documents. Running system commands.
- The attacker can: Browse every file and folder on the machine | Run any command as if sitting at the keyboard | Access network shares and connected drives

---

## Slide 21 — Stage 5: Keylogging & Screen Capture

**Layout:** Split screen. Left: "VICTIM'S SCREEN" — user typing a password into a login page. Right: "ATTACKER'S SCREEN" — keylogger output showing every character typed in clear text. Below: a captured screenshot of the victim's desktop.

**Text:**
- Title: STAGE 5: KEYLOGGING & SCREEN CAPTURE
- VICTIM'S SCREEN: Typing login credentials into a banking site.
- ATTACKER'S SCREEN: `username: major.kumar [TAB] password: S3cure@2025 [ENTER]` — every keystroke captured.
- Every password typed is recorded in plain text
- Screenshots captured silently — on demand or at intervals
- No indicator, no notification on the victim's machine

---

## Slide 22 — Stage 6: Data Exfiltration

**Layout:** Split screen. Left: "VICTIM'S SCREEN" — nothing unusual. Right: "ATTACKER'S SCREEN" — file transfer progress showing sensitive files being downloaded with filenames and sizes.

**Text:**
- Title: STAGE 6: DATA EXFILTRATION
- VICTIM'S SCREEN: Nothing.
- ATTACKER'S SCREEN: `Deployment_Orders_2025.docx — COMPLETE` | `Personnel_Records.xlsx — COMPLETE` | `Network_Architecture.pdf — TRANSFERRING...`
- Files stolen silently. Encrypted channel. **Looks like normal web traffic** to the network.

---

## Slide 23 — The Full Infection Chain

**Layout:** A single horizontal timeline showing all 6 stages as nodes connected by arrows: Execution → Persistence → C2 → Remote Control → Keylogging → Exfiltration. A timeline bar below showing time scales.

**Text:**
- Title: THE FULL INFECTION CHAIN
- EXECUTION → PERSISTENCE → C2 → REMOTE CONTROL → KEYLOGGING → EXFILTRATION
- Stages 1–3: **Seconds to minutes.**
- Stages 4–6: **Days to weeks to months.**
- The entire chain starts with **one click on one file.**

---

## Slide 24 — Impact Statement

**Layout:** Dark background. White text. Stark. Centered.

**Text:**
- From **one click** on **one file**:
- Full remote control. Keystrokes captured. Files stolen.
- Persistent access — survives reboots.
- **The user has no idea.**

---

## Slide 25 — Section Title: Case Studies

**Layout:** Dark background. Amber/gold accent text. Neutral storytelling mode — no red or green.

**Text:**
- Title: REAL-WORLD OPERATIONS
- Subtitle: When malware was deployed against military and government targets

---

## Slide 26 — Case Study 1: Pegasus — Title

**Layout:** Dark background. "PEGASUS" in large text. Key facts below. Amber accent.

**Text:**
- Title: CASE STUDY 1: PEGASUS
- NSO Group (Israel)
- The most sophisticated commercial spyware ever documented.
- Targets: military officials, heads of state, journalists, activists — **including Indian citizens.**

---

## Slide 27 — Case Study 1: Pegasus — Details

**Layout:** Infographic-style. Left: phone icon. Center: "ZERO CLICK" in large red text. Right: list of compromised capabilities. Bottom: India-specific callout in amber.

**Text:**
- Title: PEGASUS — HOW IT WORKS
- **Zero-click exploit:** Delivered via iMessage. No link to click. No file to open. Just receiving the message was enough.
- **Full device compromise:** Calls, messages, emails, camera, microphone, GPS — all accessible remotely
- **Self-destructing:** Could erase its own traces to avoid forensic detection
- **INDIA CONNECTION:** Indian journalists, activists, lawyers, and opposition politicians found on leaked Pegasus target lists (2021). At least 300 Indian phone numbers identified.
- **Lesson:** Even fully patched, latest-model phones are not immune to state-level threats.

---

## Slide 28 — Case Study 2: Agent.BTZ

**Layout:** Left: USB drive illustration. Right: network diagram showing worm spread across DoD networks (SIPRNet and NIPRNet). Timeline at bottom.

**Text:**
- Title: CASE STUDY 2: AGENT.BTZ — 2008
- *The USB attack that changed US military cybersecurity forever*
- Infected USB drive inserted at a military base in the Middle East
- Worm spread to both classified (SIPRNet) and unclassified (NIPRNet) DoD networks
- **14 months** to fully clean the infection
- Directly led to the creation of **US Cyber Command (USCYBERCOM)**
- Pentagon banned USB drives on military networks afterward
- **Lesson:** Physical media is a weapon. Never plug in an unknown device.

---

## Slide 29 — Case Study 3: Kudankulam Nuclear Power Plant (2019)

**Layout:** Left: silhouette of a nuclear power plant with Indian flag marker. Right: attack flow diagram showing North Korean Lazarus Group → Phishing email → Malware on administrative network → Access to nuclear facility systems. Small Indian map with Kudankulam location marked.

**Text:**
- Title: CASE STUDY 3: KUDANKULAM NUCLEAR POWER PLANT — 2019
- *A nation-state attack on Indian critical infrastructure*
- Malware (DTrack) found on the administrative network of India's largest nuclear power facility
- Attributed to **North Korea's Lazarus Group** — the same group behind the Sony hack and Bangladesh Bank heist
- Entry point: phishing email targeting a plant employee
- The malware was designed to **steal data and maintain persistent access**
- Initially denied by authorities, later confirmed by CERT-In
- **Lesson:** Critical infrastructure is a target. Nation-state attackers are patient and sophisticated. Phishing is still the entry point.

---

## Slide 30 — Case Study 4: AIIMS Ransomware (2022)

**Layout:** Hospital/medical icon with a red ransomware lock overlay. Timeline showing: attack → systems down → manual operations for weeks → data compromise.

**Text:**
- Title: CASE STUDY 4: AIIMS DELHI RANSOMWARE — 2022
- **AIIMS Delhi** — India's premier government hospital — hit by ransomware
- Servers down for **over 2 weeks** — 40 million patient records compromised
- Hospital operated manually — appointments, records, billing on paper
- Attackers demanded cryptocurrency ransom
- E-Hospital application, patient data systems, and smart lab services — all affected
- **Lesson:** Ransomware doesn't just encrypt files — it cripples operations. Government infrastructure is a prime target.

---

## Slide 31 — The Common Thread

**Layout:** Four columns, one per case study. Each shows: entry point at top, weapon in middle, root cause at bottom. All four root causes converge to one concluding line.

**Text:**
- Title: THE COMMON THREAD
- Pegasus: Entry — iMessage | Weapon — Zero-click spyware | Root Cause — Device trust
- Agent.BTZ: Entry — USB drive | Weapon — Self-replicating worm | Root Cause — Human curiosity
- Kudankulam: Entry — Phishing email | Weapon — DTrack data theft | Root Cause — Clicked a link
- AIIMS: Entry — Unpatched systems | Weapon — Ransomware | Root Cause — Missing patches
- The weapons were sophisticated. **The doors were left open by basic failures.**

---

## Slide 32 — Section Transition: Blue Team

**Layout:** Full-screen dark background. Green text. Green accent bar. Shift from amber/red to green.

**Text:**
- [ BLUE TEAM ]
- Detection & Protection — Your Defensive Arsenal

---

## Slide 33 — How Antivirus / EDR Works: 3 Layers

**Layout:** Three-layer stacked diagram. Layer 1 (bottom): "Signature-Based" with a database icon. Layer 2 (middle): "Behavioral/Heuristic" with a magnifying glass icon. Layer 3 (top): "EDR" with a monitoring dashboard icon. Each layer adds capability.

**Text:**
- Title: HOW YOUR DEFENSES WORK — THREE LAYERS
- **Layer 3: EDR** — Continuous monitoring + automated response. Logs everything.
- **Layer 2: Behavioral** — Watches what programs *do*, not what they look like.
- **Layer 1: Signature** — Matches files against known malware fingerprints. Fast but limited.
- No single layer is 100%. **Defense must be layered.**

---

## Slide 34 — Why No Tool is 100%

**Layout:** Four facts listed with icons. A gap visualization showing what slips through all automated defenses. Footer emphasizing the human layer.

**Text:**
- Title: WHY NO SINGLE TOOL CATCHES EVERYTHING
- **560,000+** new malware variants per day — no database keeps up
- **Zero-day** exploits have no signature to match
- **Living Off the Land** attacks use your own system tools — nothing foreign to detect
- **Advanced obfuscation** defeats static analysis
- **Your behavior is the layer that fills the gap.**

---

## Slide 35 — Spot the Threat: Suspicious Activity

**Layout:** Two panels. Panel A: a Task Manager screenshot with a suspicious process highlighted ("svchost32.exe" — close to legitimate "svchost.exe" but not quite right, high CPU/network usage). Panel B: a network traffic log showing repeated outbound connections to an unusual IP address at regular intervals.

**Text:**
- Title: SPOT THE THREAT — CAN YOU FIND WHAT DOESN'T BELONG?
- **Panel A:** Task Manager — Which process is suspicious?
- **Panel B:** Network log — Which connection shouldn't be there?
- Answers: Panel A — "svchost32.exe" (real Windows process is "svchost.exe", the "32" is the giveaway; also high CPU and network usage). Panel B — Repeated connections every 60 seconds to an external IP from "windowshelper.exe" (this process doesn't exist in Windows — it's C2 communication).

---

## Slide 36 — Indicators of Compromise (IOCs)

**Layout:** Warning icon style. Amber/yellow accent. Each IOC as a compact row with a small warning icon.

**Text:**
- Title: INDICATORS OF COMPROMISE — WHAT TO WATCH FOR
- System running **slow or overheating** for no reason
- Unexpected **outbound network traffic**
- **New processes or services** you didn't install
- Files **encrypted or modified** without your action
- **Antivirus disabled** or unable to update
- Browser **homepage or search engine** changed
- Accounts showing **login activity** from unknown locations

---

## Slide 37 — Network-Level Defenses

**Layout:** Network diagram showing: Internet → Firewall → IDS → DNS Filter → Internal Network (segmented into zones: General, Sensitive, Classified). Also show VPN tunnel as encrypted pipe from remote user.

**Text:**
- Title: NETWORK-LEVEL DEFENSES
- **Firewall** — Filters inbound and outbound traffic
- **DNS Filtering** — Blocks known malicious domains before connection
- **Network Segmentation** — Compromised machine can't reach everything
- **IDS (Intrusion Detection)** — Automated alerts on suspicious patterns
- **VPN** — Encrypts all traffic on untrusted networks

---

## Slide 38 — Personal Device Hygiene

**Layout:** Checklist format. Green checkmarks. Same visual style as Presentation 1's defense slides.

**Text:**
- Title: PERSONAL DEVICE HYGIENE
- [ ] Keep OS and all software **updated** — WannaCry exploited a known, patched vulnerability
- [ ] Use reputable **antivirus/security software** — keep it updated
- [ ] **Never open attachments** or click links from unknown senders
- [ ] **Disable macros** in Office documents by default
- [ ] **Strong, unique passwords + 2FA** on every account
- [ ] **Regular backups** — offline/air-gapped — AIIMS had no usable backups
- [ ] **Disable USB autorun** — never plug in unknown devices

---

## Slide 39 — USB & Physical Media Discipline

**Layout:** Left: standard USB drive with large red X overlay. Right: encrypted organization-issued USB drive with green checkmark.

**Text:**
- Title: USB & PHYSICAL MEDIA DISCIPLINE
- **NEVER** plug in a found or unknown USB device
- **NEVER** use personal USB drives on work/military machines
- **ALWAYS** disable USB autorun on all machines
- **ONLY** use organization-issued, encrypted storage media
- Agent.BTZ breached the entire US DoD through **one USB drive.**
- *If you find a USB drive — report it. Don't explore it.*

---

## Slide 40 — Organizational SOPs: Four Pillars

**Layout:** Four pillars/columns, each with a header icon and brief description. Green accent.

**Text:**
- Title: ORGANIZATIONAL DEFENSES — THE FOUR PILLARS
- **1. TRAINING** — Regular awareness sessions. Simulated phishing tests.
- **2. REPORTING** — Clear, fast, no-blame incident reporting. Speed saves damage.
- **3. AUDITING** — Regular penetration testing. Find the gaps before the enemy does.
- **4. LEAST PRIVILEGE** — Users only get access they need. Limits blast radius.

---

## Slide 41 — Incident Response: 6 Steps

**Layout:** Six numbered steps in a vertical flow. Each with a bold action word and one-line instruction. Red/urgent styling. Sequential — like a field manual procedure.

**Text:**
- Title: COMPROMISED — WHAT DO YOU DO?
- **1. DISCONNECT** — Remove from network. Unplug ethernet. Disable Wi-Fi. Do NOT power off.
- **2. DO NOT TAMPER** — Don't delete files. Don't run cleanup tools. **Preserve evidence.**
- **3. REPORT** — Contact unit IT security / CISO immediately. **Time is critical.**
- **4. DOCUMENT** — What did you click? When? What did you observe?
- **5. ISOLATE** — Warn adjacent users on the same network. Prevent lateral spread.
- **6. CREDENTIAL RESET** — From a *different, clean device*, change all passwords.

---

## Slide 42 — Reporting is Discipline

**Layout:** Single statement. Large text. Green accent. Clean.

**Text:**
- Reporting a compromise is not a failure.
- **It is operational discipline.**
- The faster you report, the smaller the damage.

---

## Slide 43 — Tying Both Sessions Together

**Layout:** Two-column layout. Left: Session 1 summary (phone icon, 6 attack vectors). Right: Session 2 summary (malware/code icon, construction → deployment → defense). A connecting line at the bottom.

**Text:**
- Title: TWO SESSIONS. ONE MISSION.
- Session 1: THE DEVICE — The device is the **door**. 6 attack vectors: cables, Wi-Fi, links, apps, telecom, social engineering.
- Session 2: THE WEAPON — Malware is the **weapon** that walks through it. Built in 5 phases, deployed silently.
- The adversary relies on one thing above all: **human error.**
- Every defense starts with your behavior.

---

## Slide 44 — Three Behavioral Changes

**Layout:** Three numbered items. Large text. Green checkmarks.

**Text:**
- Title: 3 THINGS TO DO TODAY
- **1.** Audit your phone and computer — permissions, unknown sources, pending updates, connected networks.
- **2.** Never click, plug in, or install anything you didn't **expect, verify, and request.**
- **3.** Report anything suspicious **immediately** — speed saves damage.

---

## Slide 45 — Closing Statement

**Layout:** Dark background. White text. Centered. Final slide.

**Text:**
- You protect this country's borders.
- These sessions are about protecting the **digital perimeter** — starting with the device in your pocket.
- **Thank you.**
