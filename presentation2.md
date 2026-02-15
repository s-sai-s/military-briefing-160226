# Presentation 2 — Slide-by-Slide Content

# "Anatomy of a Weapon: How Malware is Built & Defeated"

**Total slides: 45 | Duration: 80 minutes**
**Slide design note:** Same dark theme as Presentation 1 (black/dark navy background, white text). Red accents for Red Team / attack content, green accents for Blue Team / defense content. Amber for case studies. Continuity with Session 1 is intentional — this is one operation, two phases.

**Presentation Methods Used:**
- Visual walkthroughs (step-by-step diagrams, split-view victim vs attacker)
- Spot the Threat exercises (audience identifies delivery mechanisms, suspicious processes)
- Case studies (real-world incidents narrated with visuals, India-specific emphasis)

---

## OPENING — Situational Awareness (0:00 – 0:08) | Slides 1–5

---

### Slide 1 — Title Slide

**Visual Description:** Dark background (#0a0e1a). Title centered in large white bold text. Same layout template as Presentation 1 for visual continuity. Thin red horizontal line separating title from subtitle. CDTI logo bottom-left, your name/title bottom-right.

**Napkin.ai Prompt:** *"Create a dark, military-styled title slide for a cybersecurity presentation. Title: 'ANATOMY OF A WEAPON' with subtitle 'How Malware is Built & Defeated'. Presenter: Senior Data Scientist. Host: Central Detective Training Institute. Use dark navy background, white text, and minimal red accent lines. Same visual style as a companion presentation. No decorative elements."*

**On Slide:**
> **ANATOMY OF A WEAPON**
> How Malware is Built & Defeated
>
> [Your Name] | Senior Data Scientist
> Central Detective Training Institute

**Speaker Notes:** Let the slide sit for a few seconds. The audience is returning from break — give them a moment to settle.

---

### Slide 2 — Bridge from Session 1

**Visual Description:** Single statement. Large font. Clean. White text on dark background.

**On Slide:**
> In the last session, you saw a phone get compromised through six different attack vectors.
>
> Now let's look under the hood — **how are these weapons actually built?**

**Speaker Notes:**
- "Welcome back. In the first session, I showed you the end result — compromised phones, stolen data, surveillance capabilities. You saw what the attacker can do."
- "This session, we go to the source. How does an attacker go from an idea to a weapon? How is malware actually created, deployed, and operated? And then — how do you detect it, stop it, and respond to it."

---

### Slide 3 — Malware as a Weapon

**Visual Description:** Left side: a military weapon schematic silhouette (missile or ordnance blueprint-style). Right side: a code snippet silhouette (blurred, not readable — purely visual). An equals sign or double-arrow connecting them. Three attributes listed below.

**Napkin.ai Prompt:** *"Create a visual comparison showing malware as a weapon. Left side: a faded military weapon schematic/blueprint (missile or ordnance). Right side: a blurred code snippet in terminal/console style. An equals sign or double-headed arrow connecting them. Below the comparison, three attributes: 'Engineered — designed for a specific target and mission', 'Deployed — delivered through a calculated vector', 'Mission-driven — reconnaissance, sabotage, or exfiltration'. Dark background, white text, red accent on the connecting arrow."*

**On Slide:**
> **MALWARE IS A WEAPON**
>
> Like any weapon, it is:
> - **Engineered** — designed for a specific target and mission
> - **Deployed** — delivered through a calculated vector
> - **Mission-driven** — reconnaissance, sabotage, or exfiltration

**Speaker Notes:**
- "Stop thinking of malware as a 'virus' or a 'computer problem.' Think of it as a weapon system. It's engineered with a specific objective. It's deployed through a specific delivery method. And it executes a specific mission."
- "Once you think of it this way, everything about defense becomes clearer — because you're not fighting a 'bug,' you're countering a weapon."

---

### Slide 4 — Malware Taxonomy

**Visual Description:** Six icons in a 2x3 grid layout. Each with a type name and a one-line description. Clean, visual, scannable. Each icon should visually represent the malware type.

**Napkin.ai Prompt:** *"Create a 2x3 grid of malware types for a cybersecurity presentation. Each cell has an icon and a one-line description: Cell 1: 'TROJAN — Disguised as legitimate software. Opens a backdoor.' (icon: gift box with hidden skull). Cell 2: 'RANSOMWARE — Encrypts your files. Demands payment for the key.' (icon: padlock with money). Cell 3: 'SPYWARE — Silently monitors everything — keystrokes, screen, files.' (icon: eye). Cell 4: 'RAT — Remote Access Trojan. Full remote control. (Used in Session 1 demos)' (icon: remote control). Cell 5: 'WORM — Self-replicating. Spreads across networks without user action.' (icon: network with spreading arrows). Cell 6: 'KEYLOGGER — Records every keystroke — passwords, messages, searches.' (icon: keyboard with recording indicator). Dark background, red accent icons, white text."*

**On Slide:**
> **THREAT TAXONOMY — KNOW THE ARSENAL**
>
> | **Trojan** | **Ransomware** | **Spyware** |
> |-----------|---------------|------------|
> | Disguised as legitimate software. Opens a backdoor. | Encrypts your files. Demands payment for the key. | Silently monitors everything — keystrokes, screen, files. |
> | **RAT** | **Worm** | **Keylogger** |
> | Remote Access Trojan. Full remote control. *(Session 1 concept)* | Self-replicating. Spreads across networks without user action. | Records every keystroke — passwords, messages, searches. |

**Speaker Notes:**
- Walk through each one briefly. 15-20 seconds per type.
- "The RAT — Remote Access Trojan — is what was demonstrated conceptually in the first session when we discussed surveillance capabilities: camera, mic, location, file access. That's a RAT."
- "Today we'll focus on how these are built and delivered. When you understand the construction, you understand the weakness."

---

### Slide 5 — Session Frame

**Visual Description:** Bold text centered. Same format as Presentation 1's session frame slide.

**On Slide:**
> **TODAY'S BRIEFING**
>
> I will walk you through how an attacker builds malware — step by step.
>
> Not to teach you to do it.
> To teach you to **recognize it, understand it, and stop it.**

**Speaker Notes:**
- "This is not a how-to guide. This is threat intelligence. You're learning the adversary's playbook so you can counter it."
- "Let's begin with how malware is built."

---

## BLOCK A — Red Team: Malware Construction (0:08 – 0:25) | Slides 6–15

**Primary Method:** Visual walkthrough
**Secondary Method:** Spot the Threat

---

### Slide 6 — Section Title: Red Team — Malware Construction

**Visual Description:** Full-screen dark background. Red accent bar at top. Red label "[ RED TEAM ]". Title below.

**Napkin.ai Prompt:** *"Create a section title slide for a cybersecurity presentation. Red accent bar at top. Label '[ RED TEAM ]' in red. Title: 'MALWARE CONSTRUCTION — THE ATTACKER'S WORKFLOW' in bold white. Dark navy background. Military briefing style."*

**On Slide:**
> **[ RED TEAM ]**
> Malware Construction — The Attacker's Workflow

**Speaker Notes:**
- "I'm in attacker mode. For the next 15 minutes, I'll walk you through the exact process a threat actor follows to build and deliver malware."

---

### Slide 7 — The 5-Phase Workflow

**Visual Description:** Horizontal pipeline/flowchart. 5 boxes connected by arrows, left to right. Each box numbered and labeled. Red gradient. One-line description below each box.

**Napkin.ai Prompt:** *"Create a horizontal 5-phase pipeline diagram for malware construction. Five boxes connected by red arrows, left to right: Box 1: 'OBJECTIVE — Define the mission'. Box 2: 'PAYLOAD — Build the weapon'. Box 3: 'OBFUSCATION — Hide from scanners'. Box 4: 'PACKAGING — Wrap in trust'. Box 5: 'DELIVERY — Get it to the target'. Dark background, red boxes/arrows, white text. Clean, technical, military briefing style."*

**On Slide:**
> **THE ATTACKER'S WORKFLOW**
>
> **1. OBJECTIVE** → **2. PAYLOAD** → **3. OBFUSCATION** → **4. PACKAGING** → **5. DELIVERY**
>
> Define the mission → Build the weapon → Hide from scanners → Wrap in trust → Get it to the target

**Speaker Notes:**
- "Every malware operation follows these five steps. Whether it's a lone hacker or a state-sponsored APT group — the process is the same."
- "Let's walk through each one."

---

### Slide 8 — Phase 1: Objective

**Visual Description:** Crosshair/target icon centered. Three mission types listed below with distinct icons for each.

**Napkin.ai Prompt:** *"Create a slide showing three types of malware objectives. Central crosshair/target icon at top. Below it, three columns: Column 1: 'RECONNAISSANCE — Steal data: documents, credentials, communications' (icon: binoculars/file theft). Column 2: 'SABOTAGE — Destroy or disrupt: encrypt files, crash systems, wipe data' (icon: explosion/destruction). Column 3: 'PERSISTENCE — Maintain long-term access: backdoor for future operations' (icon: key/permanent access). Dark background, red accent crosshair, white text."*

**On Slide:**
> **PHASE 1: DEFINE THE OBJECTIVE**
>
> What does the attacker want?
>
> - **Reconnaissance** — Steal data: documents, credentials, communications
> - **Sabotage** — Destroy or disrupt: encrypt files, crash systems, wipe data
> - **Persistence** — Maintain long-term access: backdoor for future operations

**Speaker Notes:**
- "The objective determines everything else — what kind of payload to build, how to deliver it, how to keep it hidden."
- "A ransomware attack is sabotage — loud, fast, demands attention. A spyware operation is reconnaissance — silent and long-running. Different objectives, different weapons."
- "State actors typically want persistence. Criminals typically want quick data theft or sabotage."

---

### Slide 9 — Phase 2: Payload Creation

**Visual Description:** Terminal/console aesthetic. Simplified pseudocode on the left side (not real exploit code — keep it educational). Explanation of three payload types on the right.

**Napkin.ai Prompt:** *"Create a slide about malware payload creation. Left side: a terminal/console window showing simplified pseudocode (not real malware code — just conceptual, e.g., 'connect_back(attacker_ip) → open_shell() → await_commands()'). Right side: three payload types listed: 'REVERSE SHELL — Victim's machine connects back to attacker. Bypasses firewalls.' 'DOWNLOADER — Small initial program fetches the full malware after execution.' 'DROPPER — Extracts and installs a hidden payload from within itself.' Footer note: 'Frameworks like Metasploit can generate payloads automatically in minutes.' Dark background, green terminal text on left, white text on right."*

**On Slide:**
> **PHASE 2: BUILD THE PAYLOAD**
>
> A payload is the core malicious code — the part that executes the mission.
>
> - **Reverse shell:** Victim's machine connects back to attacker — bypasses firewalls
> - **Downloader:** Small initial program that fetches the full malware after execution
> - **Dropper:** Extracts and installs a hidden payload from within itself
>
> *Frameworks like Metasploit can generate payloads in minutes.*

**Speaker Notes:**
- "A payload is the weapon's warhead. It's the actual malicious code that runs on the victim's machine."
- "The most common type is a reverse shell — instead of the attacker connecting to you (which firewalls block), your machine connects back to the attacker. From the network's perspective, it looks like normal outbound traffic."
- "A downloader is even sneakier — it's a tiny program that looks harmless, passes antivirus checks, and then downloads the real malware once it's running."
- "Frameworks like Metasploit automate this. An attacker configures options and the framework generates the payload. Under 5 minutes."

---

### Slide 10 — Reverse Shell: How It Bypasses Firewalls

**Visual Description:** Diagram showing the reverse shell flow. Left: "Victim Machine" inside a corporate network behind a firewall. Right: "Attacker Machine" outside. A red arrow blocked going inbound from attacker to victim (labeled "Blocked — firewall stops incoming connections ✗"). A green arrow going outbound from victim through firewall to attacker (labeled "Allowed — looks like normal outbound traffic ✓").

**Napkin.ai Prompt:** *"Create a diagram of a reverse shell bypassing a firewall. Left side: 'Victim Machine' inside a corporate network, behind a firewall wall graphic. Right side: 'Attacker Machine' outside the network. Red arrow with X going from attacker to victim labeled 'BLOCKED — firewall stops incoming connections'. Green arrow going from victim through the firewall to attacker labeled 'ALLOWED — looks like normal outbound traffic'. Note at bottom: 'The malware makes YOUR machine call THE ATTACKER. The firewall sees normal outbound traffic.' Dark background, red for blocked path, green for allowed path."*

**On Slide:**
> **REVERSE SHELL — WHY IT WORKS**
>
> Firewall blocks incoming connections (attacker → victim) ✗
> But allows outgoing connections (victim → attacker) ✓
>
> The malware makes *your machine* call *the attacker*.
> The firewall sees normal outbound traffic.

**Speaker Notes:**
- "This is why reverse shells are so effective. Your firewall keeps outsiders out. But it lets your machine talk to the internet — that's how you browse, email, and work."
- "The malware exploits that trust. It opens a connection from inside your network to the attacker's server. From the firewall's perspective, it's just another outbound request."

---

### Slide 11 — Phase 3: Obfuscation

**Visual Description:** Left side: a file icon with a red "DETECTED" stamp. Right side: same file with green "UNDETECTED" stamp. A transformation layer between them showing four obfuscation techniques as process steps.

**Napkin.ai Prompt:** *"Create a visual showing malware obfuscation techniques. Left: file icon with red 'DETECTED' stamp. Right: same file with green 'UNDETECTED' stamp. Between them, four transformation steps: '1. ENCODING/ENCRYPTION — Payload scrambled so scanners can't read the code'. '2. POLYMORPHISM — Malware rewrites its own code each copy — new signature every time'. '3. PACKING — Payload compressed into unreadable format, unpacks at runtime'. '4. LIVING OFF THE LAND — Uses built-in system tools (PowerShell, WMI) — nothing foreign to detect'. Red-to-green gradient showing the transformation. Dark background."*

**On Slide:**
> **PHASE 3: OBFUSCATION — HIDING FROM DEFENSES**
>
> - **Encoding/Encryption** — Payload is scrambled so scanners can't read the code
> - **Polymorphism** — Malware rewrites its own code each time — new signature every copy
> - **Packing** — Compressed into unreadable format, unpacks itself at runtime
> - **Living Off the Land** — Uses built-in system tools (PowerShell, WMI) — nothing "foreign" to detect

**Speaker Notes:**
- "Once the payload is built, the attacker hides it from security tools."
- "Encoding and encryption scramble the code so signature-based scanners can't match it."
- "Polymorphism is more advanced — the malware changes its own code every time it copies itself. Every copy has a different fingerprint. Like a criminal changing their face after every crime."
- "But the most dangerous is 'Living Off the Land.' The attacker uses tools already on your computer — PowerShell, Windows utilities. Your antivirus won't flag PowerShell — it's a legitimate system tool. But the commands running through it are malicious."

---

### Slide 12 — Phase 4: Packaging

**Visual Description:** Three examples side by side: (1) A file icon labeled "Report.pdf.exe" with the .exe barely visible. (2) A Word document with "Enable Macros" dialog. (3) A software update popup saying "Flash Player Update Required". Each labeled with the packaging technique name.

**Napkin.ai Prompt:** *"Create a visual showing three malware packaging techniques side by side. Example 1: A file icon showing 'Quarterly_Report.pdf.exe' where the '.exe' is barely visible — labeled 'DOUBLE EXTENSION — looks like a PDF, runs as executable'. Example 2: A Microsoft Word document with 'Enable Editing' / 'Enable Macros' prompt — labeled 'MACRO-EMBEDDED DOCUMENT — code executes when you click Enable'. Example 3: A fake software update popup saying 'Flash Player Update Required — Click to update' — labeled 'FAKE UPDATE — downloads malware instead of update'. Dark background, red warning accents."*

**On Slide:**
> **PHASE 4: PACKAGING — WRAPPING THE WEAPON IN TRUST**
>
> - **Double extensions:** `Report.pdf.exe` — looks like a PDF, runs as an executable
> - **Macro-embedded documents:** Word/Excel files that execute code when "Enable Editing" is clicked
> - **Fake software updates:** "Your Flash Player is out of date — click to update"
> - **Trojanized apps:** Real working app + hidden payload bundled together
> - **Icon spoofing:** Executable file with a PDF/Word icon — visually indistinguishable

**Speaker Notes:**
- "The payload is built and hidden. Now the attacker needs you to actually run it. That means packaging it as something you'd trust."
- "Double extensions exploit Windows hiding file extensions by default. You see 'Report.pdf' — but the full name is 'Report.pdf.exe.' You think you're opening a document. You're executing malware."
- "Macro-embedded Office documents are extremely common in targeted attacks. You receive a Word file — 'Enable editing' prompt appears — you click it — the macro runs, downloading the payload."
- "The trojanized app is what we discussed in Session 1 — a battery optimizer that actually worked but carried a hidden backdoor."

---

### Slide 13 — Phase 5: Delivery Mechanisms

**Visual Description:** Five delivery methods as icons arranged around a central target (victim icon). Each with a name, one-line description, and small icon.

**Napkin.ai Prompt:** *"Create a visual showing five malware delivery mechanisms arranged around a central target (person/computer icon). Mechanism 1: 'PHISHING EMAIL — Crafted message with malicious attachment or link. Targets trust and urgency.' (icon: email with hook). Mechanism 2: 'USB DROP — Infected USB left in parking lot or common area. Targets curiosity.' (icon: USB drive). Mechanism 3: 'WATERING HOLE — Attacker compromises a website the target regularly visits.' (icon: water/web). Mechanism 4: 'DRIVE-BY DOWNLOAD — Visiting a compromised page silently downloads malware.' (icon: browser with download arrow). Mechanism 5: 'SUPPLY CHAIN — Malware inserted into a legitimate software update.' (icon: package/update). Dark background, red connecting lines to central target."*

**On Slide:**
> **PHASE 5: DELIVERY — GETTING THE WEAPON TO THE TARGET**
>
> **Phishing Email** — Crafted message with malicious attachment or link
> **USB Drop** — Infected USB left in a parking lot or common area
> **Watering Hole** — Compromises a website the target regularly visits
> **Drive-by Download** — Visiting a page silently downloads malware
> **Supply Chain** — Malware inserted into a legitimate software update

**Speaker Notes:**
- "Phishing is still number one — 91% of attacks start here. We covered this in depth in Session 1."
- "USB drops exploit curiosity. Find a USB in the parking lot labeled 'Salary Details'? You plug it in. That's all it takes. This is exactly how Agent.BTZ hit the US military."
- "Watering hole — compromise a site military personnel visit frequently, inject code, and wait."
- "Supply chain is the most terrifying — the malware comes inside a legitimate update from a trusted vendor. You're doing the right thing by updating, and the update itself is the weapon. We'll see this in the Kudankulam case study."

---

### Slide 14 — Construction Summary

**Visual Description:** The full 5-phase pipeline repeated from Slide 7, but now each phase has a concrete example underneath showing what was covered.

**Napkin.ai Prompt:** *"Create a summary of the malware construction pipeline. Same 5-box horizontal flow as before: OBJECTIVE → PAYLOAD → OBFUSCATION → PACKAGING → DELIVERY. Below each box, a concrete example: 'Steal classified docs' → 'Reverse shell' → 'Encrypted + polymorphic' → 'Fake PDF attachment' → 'Phishing email'. Footer: 'Total effort for a basic attack: a few hours and free tools. For a state-sponsored operation: custom-built, zero-day, near-undetectable.' Dark background, red pipeline."*

**On Slide:**
> **FROM IDEA TO WEAPON — IN HOURS, NOT MONTHS**
>
> **OBJECTIVE** → **PAYLOAD** → **OBFUSCATION** → **PACKAGING** → **DELIVERY**
> *Steal docs* → *Reverse shell* → *Encrypted + polymorphic* → *Fake PDF* → *Phishing email*
>
> Basic attack: **a few hours and free tools.**
> State-sponsored: **custom-built, zero-day, near-undetectable.**

**Speaker Notes:**
- "That's the full construction pipeline. A motivated individual can build and deploy functional malware in hours. A state team can build custom weapons that evade every commercial security product."
- "Now — before we see what happens when this weapon hits its target — let me test you."

---

### Slide 15 — Spot the Threat: Identify the Delivery Mechanism

**Visual Description:** Four scenarios in a 2x2 grid. Each shows a real-world situation. The audience must identify which delivery mechanism each represents.

**Napkin.ai Prompt:** *"Create a 2x2 grid of four scenarios for a 'spot the delivery mechanism' exercise. Scenario A: An email from 'IT Department' with subject 'Urgent: Security Certificate Update Required' and an attached file 'security_update.exe'. Scenario B: A USB drive found on a chair in a conference room, labeled 'Training Schedule 2025'. Scenario C: A trusted news website that suddenly shows a 'Your browser is out of date — click to update' popup. Scenario D: A legitimate antivirus software pushing an update that contains hidden malicious code. Label each A, B, C, D. Title: 'SPOT THE DELIVERY MECHANISM'. Dark background."*

**On Slide:**
> **SPOT THE DELIVERY MECHANISM**
>
> **A:** Email from "IT Department" — "Urgent: Security Certificate Update" — attached: `security_update.exe`
> **B:** USB drive found on a conference room chair, labeled "Training Schedule 2025"
> **C:** Your regular news website shows "Your browser is out of date — click to update"
> **D:** Your antivirus software pushes an update that installs a hidden backdoor
>
> Which delivery mechanism is each one?

**Speaker Notes:**
- Show the slide. Give 15 seconds.
- **Reveal:**
  - "A — Phishing email. The urgency, the .exe attachment disguised as a security update."
  - "B — USB drop. The label is bait. 'Training Schedule' is designed to make you curious enough to plug it in."
  - "C — This could be a watering hole (the news site was compromised) or a drive-by download triggering a fake update prompt."
  - "D — Supply chain attack. The most dangerous — because you're trusting a legitimate vendor and the update itself is the weapon."
- "You've now seen the full construction pipeline and the delivery methods. Next — what happens when the weapon reaches its target."

---

## BLOCK B — Red Team: Deployment & Impact (0:25 – 0:40) | Slides 16–24

**Primary Method:** Visual walkthrough (split-view: victim vs attacker)

---

### Slide 16 — Section Title: Deployment

**Visual Description:** Dark background. Red accent. Bold title.

**Napkin.ai Prompt:** *"Create a section title slide. Red accent bar at top. Title: '[ RED TEAM ] DEPLOYMENT & IMPACT — What happens when the weapon hits its target' in bold white. Subtitle: 'Split view: What the victim sees vs. what the attacker sees'. Dark navy background."*

**On Slide:**
> **[ RED TEAM ]**
> Deployment & Impact — What happens when the weapon hits its target
>
> *Split view: What the victim sees vs. what the attacker sees*

**Speaker Notes:**
- "The malware has been delivered. The victim clicked the file, plugged in the USB, or visited the compromised site. Now what happens?"
- "I'm going to walk you through each stage of the infection — showing you both sides. What the victim experiences, and what the attacker sees on their end."

---

### Slide 17 — Stage 1: Execution — The Moment of Infection

**Visual Description:** Split screen. Left panel labeled "VICTIM'S SCREEN": a normal Windows desktop. Maybe a brief "file not found" or nothing at all — completely normal. Right panel labeled "ATTACKER'S SCREEN": a terminal/console showing "New session opened — Target: DESKTOP-MIL042 | OS: Windows 11 | User: Major_Kumar | Status: CONNECTED". Green text on dark terminal.

**Napkin.ai Prompt:** *"Create a split-screen visual of the moment malware executes. Left panel labeled 'WHAT THE VICTIM SEES': a completely normal Windows desktop — nothing unusual, no popup, no error. The 'PDF' they clicked didn't seem to open, they shrug and move on. Right panel labeled 'WHAT THE ATTACKER SEES': a dark terminal/console showing a new session notification: 'Session 1 opened. Target: DESKTOP-MIL042 | OS: Windows 11 | User: Major_Kumar | IP: 10.0.5.47 | Status: CONNECTED'. Dark background, normal colors on left, green terminal text on right."*

**On Slide:**
> **STAGE 1: EXECUTION**
>
> | VICTIM'S SCREEN | ATTACKER'S SCREEN |
> |-----------------|-------------------|
> | Normal desktop. The "PDF" didn't open. Must be corrupted. Moves on with their day. | `New session: DESKTOP-MIL042 | User: Major_Kumar | Status: CONNECTED` |
>
> The victim sees **nothing.** The attacker sees **everything.**

**Speaker Notes:**
- "The victim double-clicks what looks like a PDF. Nothing visible happens — maybe a brief flicker. The file doesn't seem to open. They think it's a corrupted file and move on."
- "On the attacker's side, a new session appears. They now have a live connection to the victim's machine. The hostname, the username, the operating system, the IP address — all visible."
- "From this moment, the attacker is inside."

---

### Slide 18 — Stage 2: Persistence

**Visual Description:** Split screen. Left: "VICTIM'S SCREEN" — still normal desktop. Maybe showing a reboot happening and the desktop coming back to normal. Right: "ATTACKER'S SCREEN" — terminal showing commands being executed: adding a registry key for auto-start, creating a scheduled task, copying payload to startup folder. Three persistence methods listed.

**Napkin.ai Prompt:** *"Create a split-screen visual showing malware establishing persistence. Left panel 'WHAT THE VICTIM SEES': Computer restarts normally. Everything looks fine. Right panel 'WHAT THE ATTACKER SEES': Terminal showing three persistence commands being executed: '1. Registry key added → payload runs on every boot', '2. Scheduled task created → payload re-executes every 6 hours', '3. Startup folder copy → backup execution path'. Note at bottom: 'Even if the victim restarts their computer, the malware survives. This is why just restarting doesn't fix a real compromise.' Dark background."*

**On Slide:**
> **STAGE 2: PERSISTENCE — SURVIVING REBOOTS**
>
> | VICTIM'S SCREEN | ATTACKER'S SCREEN |
> |-----------------|-------------------|
> | Computer restarts normally. Everything looks fine. | Registry key added. Scheduled task created. Startup folder copy installed. |
>
> **Three backup methods** ensure the malware survives any reboot.
> "Just restart your computer" does **not** fix a real compromise.

**Speaker Notes:**
- "First thing an attacker does: ensure persistence. If the victim restarts, the malware must survive."
- "They add a registry key — the payload runs on every boot. They create a scheduled task — runs every few hours. They copy the payload to the startup folder — a third fallback."
- "Three independent methods. You'd have to find and remove all three. This is why 'just restart your computer' is not a fix."

---

### Slide 19 — Stage 3: Command & Control (C2)

**Visual Description:** Diagram showing the C2 communication flow. Victim's machine inside a network → encrypted outbound connection (labeled "Looks like normal HTTPS traffic") → C2 server controlled by attacker (outside the network). The C2 server has a dashboard showing connected victims.

**Napkin.ai Prompt:** *"Create a diagram of Command & Control (C2) communication. Victim's machine inside a corporate/military network sends an encrypted outbound connection through the firewall to a C2 server on the internet controlled by the attacker. The connection is labeled 'Looks like normal HTTPS browsing to the firewall'. The C2 server shows a dashboard with connected victims listed. Labels: 'The malware phones home regularly', 'The attacker sends commands back through the same channel', 'The firewall sees normal web traffic'. Dark background, red for C2 paths, white labels."*

**On Slide:**
> **STAGE 3: COMMAND & CONTROL — PHONING HOME**
>
> - The malware opens an encrypted connection to the attacker's server
> - To the firewall, it looks like **normal HTTPS browsing**
> - The attacker sends commands through this channel
> - Communication is continuous — the attacker maintains live control
>
> The victim's machine is now a **remote terminal** for the attacker.

**Speaker Notes:**
- "The malware now establishes communication with the attacker's command server — called C2, Command and Control."
- "This connection is encrypted and uses standard web protocols. To your firewall, it looks exactly like someone browsing a website. It doesn't trigger any alarms."
- "Through this channel, the attacker sends commands and receives data. It's a two-way link. The victim's machine is now a remote terminal that the attacker can operate from anywhere in the world."

---

### Slide 20 — Stage 4: Remote Control

**Visual Description:** Split screen. Left: "VICTIM'S SCREEN" — normal, browsing the internet, working on a document. Right: "ATTACKER'S SCREEN" — file browser showing the victim's Documents, Desktop, Downloads folders. A file called "Deployment_Orders_2025.docx" is highlighted. Commands executing: `dir`, `systeminfo`, `netstat`.

**Napkin.ai Prompt:** *"Create a split-screen showing remote control of a compromised machine. Left panel 'WHAT THE VICTIM SEES': Normal desktop, user browsing the internet casually. No indication of compromise. Right panel 'WHAT THE ATTACKER SEES': File browser showing victim's folders — Documents, Desktop, Downloads. A sensitive file 'Deployment_Orders_2025.docx' highlighted. Terminal below showing commands: 'dir C:\\Users\\Major_Kumar\\Documents', 'systeminfo', 'netstat -an'. Dark background, normal left side, red-tinted right side."*

**On Slide:**
> **STAGE 4: REMOTE CONTROL**
>
> | VICTIM'S SCREEN | ATTACKER'S SCREEN |
> |-----------------|-------------------|
> | Browsing the internet. Working on a document. Nothing unusual. | Browsing victim's file system. Reading sensitive documents. Running system commands. |
>
> The attacker can:
> - Browse every file and folder on the machine
> - Run any command as if sitting at the keyboard
> - Access network shares and connected drives

**Speaker Notes:**
- "The attacker is now operating the victim's computer remotely. They can browse every file — Documents, Desktop, Downloads. They can read any document."
- "They can run system commands — see the network configuration, see what other machines are connected, see what the user has access to."
- "And the victim? Browsing the internet. Working on a report. Completely unaware."

---

### Slide 21 — Stage 5: Keylogging & Screen Capture

**Visual Description:** Split screen. Left: "VICTIM'S SCREEN" — user typing a password into a login page. Right: "ATTACKER'S SCREEN" — keylogger output showing every character typed, including the username and password in clear text. Below: a captured screenshot of the victim's desktop.

**Napkin.ai Prompt:** *"Create a split-screen showing keylogging and screen capture. Left panel 'WHAT THE VICTIM SEES': User typing credentials into a bank login page. Right panel 'WHAT THE ATTACKER SEES': Two sections — top shows keylogger output in real-time: 'username: major.kumar@army.mil [TAB] password: S3cure@2025 [ENTER]' with every keystroke captured. Bottom shows a captured screenshot of the victim's desktop taken silently. Note: 'Every keystroke recorded. Screenshots captured on demand. The victim has no indication.' Dark background."*

**On Slide:**
> **STAGE 5: KEYLOGGING & SCREEN CAPTURE**
>
> | VICTIM'S SCREEN | ATTACKER'S SCREEN |
> |-----------------|-------------------|
> | Typing login credentials into a banking site. | `username: major.kumar [TAB] password: S3cure@2025 [ENTER]` — every keystroke captured. |
>
> - Every password typed is recorded in plain text
> - Screenshots captured silently — on demand or at intervals
> - No indicator, no notification on the victim's machine

**Speaker Notes:**
- "The attacker starts a keylogger. Everything the user types — passwords, messages, search queries — is captured in real time."
- "They typed their email password. The attacker has it. They typed their banking credentials. The attacker has those too."
- "Screenshots are taken silently. The attacker can see exactly what's on the victim's screen at any moment."

---

### Slide 22 — Stage 6: Data Exfiltration

**Visual Description:** Split screen. Left: "VICTIM'S SCREEN" — nothing unusual. Right: "ATTACKER'S SCREEN" — file transfer progress showing files being downloaded: "Deployment_Orders_2025.docx — 2.4MB — COMPLETE", "Personnel_Records.xlsx — 8.1MB — COMPLETE", "Network_Architecture.pdf — 1.7MB — TRANSFERRING...". A note showing the transfer uses an encrypted channel that looks like normal HTTPS.

**Napkin.ai Prompt:** *"Create a split-screen showing data exfiltration. Left panel 'WHAT THE VICTIM SEES': Completely normal desktop. Right panel 'WHAT THE ATTACKER SEES': File transfer interface showing sensitive files being downloaded from the victim: 'Deployment_Orders_2025.docx — 2.4MB — COMPLETE ✓', 'Personnel_Records.xlsx — 8.1MB — COMPLETE ✓', 'Network_Architecture.pdf — 1.7MB — TRANSFERRING... 68%'. Note at bottom: 'Transfer uses encrypted HTTPS — looks like normal web traffic to the network.' Dark background, red file icons."*

**On Slide:**
> **STAGE 6: DATA EXFILTRATION**
>
> | VICTIM'S SCREEN | ATTACKER'S SCREEN |
> |-----------------|-------------------|
> | Nothing. | `Deployment_Orders_2025.docx — COMPLETE` |
> | | `Personnel_Records.xlsx — COMPLETE` |
> | | `Network_Architecture.pdf — TRANSFERRING...` |
>
> Files stolen silently. Encrypted channel. **Looks like normal web traffic** to the network.

**Speaker Notes:**
- "The attacker identifies sensitive files and downloads them. Deployment orders. Personnel records. Network architecture documents."
- "The transfer uses the same encrypted channel as the C2 communication. To anyone monitoring the network, it looks like normal HTTPS traffic."
- "This is how classified documents, operational plans, and personnel data get stolen. Silently. Invisibly. Over days or weeks."

---

### Slide 23 — The Full Infection Chain

**Visual Description:** A single horizontal timeline showing all 6 stages: Execution → Persistence → C2 → Remote Control → Keylogging → Exfiltration. Each stage as a node with a one-word description. A timeline bar below showing "Seconds" for the first stage and "Days to Weeks" for the later stages.

**Napkin.ai Prompt:** *"Create a horizontal timeline of a complete malware infection chain. Six stages as nodes connected by arrows: '1. EXECUTION — User clicks file' → '2. PERSISTENCE — Survives reboots' → '3. C2 — Phones home' → '4. REMOTE CONTROL — Attacker operates machine' → '5. KEYLOGGING — Credentials captured' → '6. EXFILTRATION — Files stolen'. Below the timeline, a time scale: 'Stage 1-3: Seconds to minutes' and 'Stage 4-6: Days to weeks to months'. Dark background, red timeline, white labels."*

**On Slide:**
> **THE FULL INFECTION CHAIN**
>
> EXECUTION → PERSISTENCE → C2 → REMOTE CONTROL → KEYLOGGING → EXFILTRATION
>
> Stages 1–3: **Seconds to minutes.**
> Stages 4–6: **Days to weeks to months.**
>
> The entire chain starts with **one click on one file.**

**Speaker Notes:**
- "Here's the complete chain. From click to full compromise takes seconds. The attacker then operates silently for days, weeks, sometimes months — extracting everything they need."
- "And it all started with one click on one file."

---

### Slide 24 — Impact Statement

**Visual Description:** Dark background. White text. Stark. Same format as Presentation 1's impact slides.

**On Slide:**
> From **one click** on **one file**:
>
> Full remote control. Keystrokes captured. Files stolen.
> Persistent access — survives reboots.
>
> **The user has no idea.**

**Speaker Notes:**
- Read it. Slowly. Let it land.
- "This is not theoretical. This is the exact sequence that plays out in real attacks against military and government targets."
- Pause. "Let me show you the proof."

---

## BLOCK C — Case Studies (0:40 – 0:50) | Slides 25–31

**Primary Method:** Case study (storytelling with visuals)

---

### Slide 25 — Section Title: Case Studies

**Visual Description:** Dark background. Amber/gold accent text. No red or green — neutral storytelling mode.

**Napkin.ai Prompt:** *"Create a section title slide for case studies. Title: 'REAL-WORLD OPERATIONS' in amber/gold text. Subtitle: 'When malware was deployed against military and government targets'. Dark navy background. Neutral tone — no red or green, amber accent only."*

**On Slide:**
> **REAL-WORLD OPERATIONS**
> When malware was deployed against military and government targets

**Speaker Notes:**
- "Everything I've walked you through today exists in the real world. Let me take you through four operations — two global, two in India."

---

### Slide 26 — Case Study 1: Pegasus — Title

**Visual Description:** Dark background. "PEGASUS" in large text. Below: "NSO Group | First documented: 2016 | Targets: 50+ countries including India."

**Napkin.ai Prompt:** *"Create a case study title card. Large text: 'PEGASUS'. Below it: 'NSO Group (Israel) | First documented: 2016 | Targets: 50+ countries including India'. Subtitle: 'The most sophisticated commercial spyware ever documented.' Dark background, amber accent, serious tone."*

**On Slide:**
> **CASE STUDY 1: PEGASUS**
> NSO Group (Israel)
>
> The most sophisticated commercial spyware ever documented.
> Targets: military officials, heads of state, journalists, activists — **including Indian citizens.**

**Speaker Notes:**
- "Pegasus is the gold standard of commercial spyware. Built by NSO Group, an Israeli cybersecurity company. Sold to governments worldwide."

---

### Slide 27 — Case Study 1: Pegasus — Details

**Visual Description:** Infographic-style. Left: phone icon. Center: "ZERO CLICK" in large red text. Right: list of compromised capabilities. Bottom: India-specific callout in amber.

**Napkin.ai Prompt:** *"Create a detailed infographic for the Pegasus spyware case study. Left: phone icon. Center: large 'ZERO CLICK' text in red — emphasizing no user interaction needed. Right: list of compromised capabilities with icons: 'Calls recorded', 'Messages read', 'Emails accessed', 'Camera activated', 'Microphone activated', 'GPS tracked'. Bottom section in amber: 'INDIA CONNECTION: Indian journalists, activists, lawyers, and opposition politicians found on leaked Pegasus target lists (2021). At least 300 Indian phone numbers identified.' Dark background."*

**On Slide:**
> **PEGASUS — HOW IT WORKS**
>
> - **Zero-click exploit:** Delivered via iMessage. No link to click. No file to open. Just receiving the message was enough.
> - **Full device compromise:** Calls, messages, emails, camera, microphone, GPS — all accessible remotely
> - **Self-destructing:** Could erase its own traces to avoid forensic detection
>
> **INDIA CONNECTION:**
> Indian journalists, activists, lawyers, and opposition politicians found on leaked Pegasus target lists (2021). At least 300 Indian phone numbers identified.
>
> **Lesson:** Even fully patched, latest-model phones are not immune to state-level threats.

**Speaker Notes:**
- "Pegasus didn't need you to click anything. The attacker sent an invisible iMessage — not even visible in the inbox — and the phone was fully compromised."
- "In 2021, an international investigation revealed leaked target lists. At least 300 Indian phone numbers were identified — including journalists, lawyers, activists, and opposition politicians."
- "This is not a foreign problem. This is an Indian problem. And if these targets were on the list, military personnel are high-value targets for similar tools."
- "The lesson: if you are a high-value target — and everyone in this room is — you cannot assume your phone is safe just because it's updated."

---

### Slide 28 — Case Study 2: Agent.BTZ

**Visual Description:** Left: photo/illustration of a USB drive. Right: network diagram showing spread across DoD networks (SIPRNet and NIPRNet). Timeline at bottom.

**Napkin.ai Prompt:** *"Create an infographic for the Agent.BTZ case study. Left: USB drive illustration. Right: network diagram showing the worm spreading from one laptop across two network layers labeled 'NIPRNet (Unclassified)' and 'SIPRNet (Classified)'. Timeline at bottom: '2008: USB inserted → Worm spreads → 14 months to clean → US Cyber Command created'. Title: 'AGENT.BTZ — 2008: The USB attack that changed US military cybersecurity forever'. Dark background, amber accent."*

**On Slide:**
> **CASE STUDY 2: AGENT.BTZ — 2008**
> *The USB attack that changed US military cybersecurity forever*
>
> - Infected USB drive inserted at a military base in the Middle East
> - Worm spread to both classified (SIPRNet) and unclassified (NIPRNet) DoD networks
> - **14 months** to fully clean the infection
> - Directly led to the creation of **US Cyber Command (USCYBERCOM)**
> - Pentagon banned USB drives on military networks afterward
>
> **Lesson:** Physical media is a weapon. Never plug in an unknown device.

**Speaker Notes:**
- "2008. A soldier at a base in the Middle East finds or is given a USB drive. Plugs it into a military laptop. The worm spread across classified and unclassified Department of Defense networks."
- "It took 14 months to eradicate. The operation was called 'Buckshot Yankee.' It was so severe that it led to the creation of US Cyber Command."
- "One USB. One curious person. 14 months of damage. This is why USB discipline matters."

---

### Slide 29 — Case Study 3: Kudankulam Nuclear Power Plant (2019)

**Visual Description:** Left: silhouette of a nuclear power plant. Right: attack flow diagram showing: North Korean Lazarus Group → Phishing email → Malware on administrative network → Access to nuclear facility systems. Indian flag element to emphasize this is domestic.

**Napkin.ai Prompt:** *"Create an infographic for the Kudankulam Nuclear Power Plant cyberattack. Left: silhouette of a nuclear power plant with an Indian flag marker. Right: attack flow showing 'North Korean Lazarus Group' → 'Phishing email to plant employee' → 'DTrack malware installed on administrative network' → 'Access to nuclear facility systems'. Title: 'KUDANKULAM NUCLEAR POWER PLANT — 2019'. Subtitle: 'A nation-state attack on Indian critical infrastructure'. Dark background, amber accent, serious tone. Include small Indian map with Kudankulam location marked."*

**On Slide:**
> **CASE STUDY 3: KUDANKULAM NUCLEAR POWER PLANT — 2019**
> *A nation-state attack on Indian critical infrastructure*
>
> - Malware (DTrack) found on the administrative network of India's largest nuclear power facility
> - Attributed to **North Korea's Lazarus Group** — the same group behind the Sony hack and Bangladesh Bank heist
> - Entry point: phishing email targeting a plant employee
> - The malware was designed to **steal data and maintain persistent access**
> - Initially denied by authorities, later confirmed by CERT-In
>
> **Lesson:** Critical infrastructure is a target. Nation-state attackers are patient and sophisticated. Phishing is still the entry point.

**Speaker Notes:**
- "This one happened in India. In 2019, malware was discovered on the administrative network of the Kudankulam Nuclear Power Plant — India's largest nuclear facility."
- "The malware — called DTrack — was attributed to North Korea's Lazarus Group. The same group that hacked Sony Pictures and stole $81 million from Bangladesh Bank."
- "The entry point? A phishing email. Sent to a plant employee. That employee clicked, and a nation-state actor gained access to systems at a nuclear power plant."
- "The government initially denied the breach, then CERT-In confirmed it. The malware was on the administrative network — not the operational systems controlling the reactor. But the access was there."
- "Phishing. One email. One click. A nuclear power plant."

---

### Slide 30 — Case Study 4: AIIMS Ransomware (2022)

**Visual Description:** Hospital/medical icon with a red ransomware lock overlay. Timeline showing: attack → systems down → manual operations for weeks → data compromise.

**Napkin.ai Prompt:** *"Create a brief case study card for the AIIMS Delhi ransomware attack (2022). Hospital building icon with a red padlock/ransomware overlay. Key facts: 'All India Institute of Medical Sciences (AIIMS), Delhi — November 2022', 'Ransomware attack took down hospital servers for over 2 weeks', '40 million patient records reportedly compromised', 'Hospital forced to operate manually — appointments, records, billing all on paper', 'Attackers demanded cryptocurrency ransom'. Dark background, amber/red accent."*

**On Slide:**
> **CASE STUDY 4: AIIMS DELHI RANSOMWARE — 2022**
>
> - **AIIMS Delhi** — India's premier government hospital — hit by ransomware
> - Servers down for **over 2 weeks** — 40 million patient records compromised
> - Hospital operated manually — appointments, records, billing on paper
> - Attackers demanded cryptocurrency ransom
> - E-Hospital application, patient data systems, and smart lab services — all affected
>
> **Lesson:** Ransomware doesn't just encrypt files — it cripples operations. Government infrastructure is a prime target.

**Speaker Notes:**
- "November 2022. AIIMS Delhi — India's most prestigious government hospital — hit by ransomware. Servers went down. 40 million patient records reportedly compromised."
- "For over two weeks, one of India's largest hospitals operated on paper. Appointments, medical records, billing — all manual."
- "This is ransomware in action. It doesn't just steal data — it stops operations. Imagine this happening to military communication systems, logistics networks, or command infrastructure."

---

### Slide 31 — The Common Thread

**Visual Description:** Four columns, one per case study. Each shows: entry point at top, weapon in middle, root cause at bottom. All four root causes converge to one line.

**Napkin.ai Prompt:** *"Create a four-column comparison of the case studies. Column headers: 'Pegasus', 'Agent.BTZ', 'Kudankulam', 'AIIMS'. Row 1 'ENTRY': 'iMessage (zero-click)', 'USB drive', 'Phishing email', 'Unpatched systems'. Row 2 'WEAPON': 'Commercial spyware', 'Self-replicating worm', 'DTrack (data theft)', 'Ransomware'. Row 3 'ROOT CAUSE': 'Device trust', 'Human curiosity', 'Employee clicked a link', 'Missing security patches'. All four root causes point to a shared conclusion at the bottom: 'The weapons were sophisticated. The doors were left open by basic failures.' Dark background, amber accent."*

**On Slide:**
> **THE COMMON THREAD**
>
> | | Pegasus | Agent.BTZ | Kudankulam | AIIMS |
> |---|---------|-----------|------------|-------|
> | **Entry** | iMessage | USB drive | Phishing email | Unpatched systems |
> | **Weapon** | Zero-click spyware | Self-replicating worm | DTrack data theft | Ransomware |
> | **Root Cause** | Device trust | Human curiosity | Clicked a link | Missing patches |
>
> The weapons were sophisticated. **The doors were left open by basic failures.**

**Speaker Notes:**
- "Four operations. State-level and criminal. Global and Indian. The malware was advanced — in Pegasus's case, extraordinarily so."
- "But the entry point was always simple. A message. A USB. A phishing email. A missing update."
- "The adversary builds the weapon. You decide whether the door is open or closed."

---

## BLOCK D — Blue Team: Detection & Protection (0:50 – 0:68) | Slides 32–40

**Primary Method:** Visual walkthrough
**Secondary Method:** Spot the Threat

---

### Slide 32 — Section Transition: Blue Team

**Visual Description:** Full-screen dark background. Green text. Green accent bar. Shift from amber/red to green.

**Napkin.ai Prompt:** *"Create a section transition slide. Title '[ BLUE TEAM ]' in green. Subtitle: 'Detection & Protection — Your Defensive Arsenal'. Dark navy background with green accent bar. Military briefing style."*

**On Slide:**
> **[ BLUE TEAM ]**
> Detection & Protection — Your Defensive Arsenal

**Speaker Notes:**
- "The adversary's playbook is on the table. Now — how do you counter it?"

---

### Slide 33 — How Antivirus / EDR Works: 3 Layers

**Visual Description:** Three-layer stacked diagram. Layer 1 (bottom): "Signature-Based" with a database icon. Layer 2 (middle): "Behavioral/Heuristic" with a magnifying glass icon. Layer 3 (top): "EDR" with a monitoring dashboard icon. Each layer adds capability. Arrows showing threats getting caught or passing through.

**Napkin.ai Prompt:** *"Create a three-layer defense diagram for antivirus and EDR. Stacked bottom to top: Layer 1 'SIGNATURE-BASED DETECTION' — icon of database, description 'Matches files against known malware fingerprints. Fast. But useless against new or obfuscated threats.' Layer 2 'BEHAVIORAL / HEURISTIC DETECTION' — icon of magnifying glass, description 'Watches what programs DO, not what they look like. Flags suspicious actions.' Layer 3 'EDR (Endpoint Detection & Response)' — icon of monitoring dashboard, description 'Continuous monitoring + automated response. Logs everything. Can isolate compromised machines.' Show some threats being caught at each layer and some passing through. Dark background, green layers."*

**On Slide:**
> **HOW YOUR DEFENSES WORK — THREE LAYERS**
>
> **Layer 3: EDR** — Continuous monitoring + automated response. Logs everything.
> **Layer 2: Behavioral** — Watches what programs *do*, not what they look like.
> **Layer 1: Signature** — Matches files against known malware fingerprints. Fast but limited.
>
> No single layer is 100%. **Defense must be layered.**

**Speaker Notes:**
- "Signature-based is the oldest — compares files to a database of known malware. If it's known, it's caught. If it's new or obfuscated — it passes right through."
- "Behavioral detection watches actions. If a program starts encrypting every file on your drive, that's flagged — regardless of whether it's in the database."
- "EDR is the most advanced — a security camera that records everything. If something goes wrong, you can rewind and see exactly what happened."
- "But no single layer catches everything. That's why your behavior is the final, most important layer."

---

### Slide 34 — Why No Tool is 100%

**Visual Description:** Four facts listed with icons. A gap visualization showing what slips through all automated defenses. Footer emphasizing the human layer.

**Napkin.ai Prompt:** *"Create a slide explaining why no security tool catches everything. Four facts with icons: '1. 560,000+ new malware variants per day — no database can keep up' (icon: overflowing database). '2. Zero-day exploits have no signature to match' (icon: question mark). '3. Living Off the Land attacks use your own system tools — nothing foreign to detect' (icon: PowerShell window). '4. Advanced obfuscation defeats static analysis' (icon: disguise). Footer in green: 'YOUR BEHAVIOR IS THE LAYER THAT FILLS THE GAP.' Dark background."*

**On Slide:**
> **WHY NO SINGLE TOOL CATCHES EVERYTHING**
>
> - **560,000+** new malware variants per day — no database keeps up
> - **Zero-day** exploits have no signature to match
> - **Living Off the Land** attacks use your own system tools — nothing foreign to detect
> - **Advanced obfuscation** defeats static analysis
>
> **Your behavior is the layer that fills the gap.**

**Speaker Notes:**
- "Over half a million new variants daily. Zero-days are unknown by definition. Living Off the Land looks like normal system activity."
- "Technology is necessary but not sufficient. The final layer is you."

---

### Slide 35 — Spot the Threat: Suspicious Activity

**Visual Description:** Two panels. Panel A: a Task Manager screenshot with a suspicious process highlighted (something like "svchost32.exe" or "windowsupdate.exe" — close to legitimate but not quite right, high CPU/network usage). Panel B: a network traffic log showing repeated outbound connections to an unusual IP address at regular intervals.

**Napkin.ai Prompt:** *"Create a two-panel 'Spot the Threat' exercise for malware detection. Panel A labeled 'TASK MANAGER': A Windows Task Manager screenshot with multiple processes listed. One suspicious process highlighted subtly: 'svchost32.exe' using 45% CPU and high network activity — note: the real Windows process is 'svchost.exe', not 'svchost32'. Panel B labeled 'NETWORK LOG': A log showing repeated outbound connections every 60 seconds to IP '185.234.xx.xx' on port 443 from process 'windowshelper.exe' — a process that doesn't exist in normal Windows. Title: 'SPOT THE THREAT — Can you find what doesn't belong?' Dark background."*

**On Slide:**
> **SPOT THE THREAT — CAN YOU FIND WHAT DOESN'T BELONG?**
>
> **Panel A:** Task Manager — Which process is suspicious?
> **Panel B:** Network log — Which connection shouldn't be there?

**Speaker Notes:**
- Show the slide. Give 15 seconds.
- **Panel A reveal:** "'svchost32.exe' — notice the '32'. The real Windows process is 'svchost.exe'. Attackers use similar names to hide in plain sight. It's also using 45% CPU and heavy network activity — that's malware phoning home."
- **Panel B reveal:** "Repeated connections every 60 seconds to an external IP from 'windowshelper.exe' — that process doesn't exist in Windows. That's C2 communication — the malware is checking in with the attacker every minute."
- "These are the kinds of indicators your IT security team looks for. If you notice your computer is unusually slow or hot — these processes might be why."

---

### Slide 36 — Indicators of Compromise (IOCs)

**Visual Description:** Warning icon style. Amber/yellow accent. Each IOC as a compact row with a small icon.

**Napkin.ai Prompt:** *"Create a warning signs slide for indicators of compromise. Amber/yellow accent. Title: 'INDICATORS OF COMPROMISE — WHAT TO WATCH FOR'. Items with small warning icons: 'System running slow or overheating for no reason — something is using resources', 'Unexpected outbound network traffic — malware phones home', 'New processes or services you didn't install — check Task Manager', 'Files encrypted or modified without your action — possible ransomware', 'Antivirus disabled or unable to update — malware often kills defenses first', 'Browser homepage or search engine changed — browser hijacker', 'Accounts showing login activity from unknown locations'. Dark background."*

**On Slide:**
> **INDICATORS OF COMPROMISE — WHAT TO WATCH FOR**
>
> - System running **slow or overheating** for no reason
> - Unexpected **outbound network traffic**
> - **New processes or services** you didn't install
> - Files **encrypted or modified** without your action
> - **Antivirus disabled** or unable to update
> - Browser **homepage or search engine** changed
> - Accounts showing **login activity** from unknown locations

**Speaker Notes:**
- "These are your early warning signs. Individually, they might be nothing. Two or more together — act immediately."
- "The most telling: antivirus disabled or unable to update. Malware often kills your security software first. If your antivirus stops working — that's a red flag."

---

### Slide 37 — Network-Level Defenses

**Visual Description:** Network diagram showing: Internet → Firewall → IDS → DNS Filter → Internal Network (segmented into zones). Each defense layer labeled with its function.

**Napkin.ai Prompt:** *"Create a network defense architecture diagram. Flow from left to right: 'Internet (threats)' → 'Firewall — filters inbound/outbound traffic' → 'IDS — detects suspicious patterns' → 'DNS Filter — blocks known malicious domains' → 'Internal Network' (shown segmented into zones: 'General', 'Sensitive', 'Classified'). Also show 'VPN tunnel' as an encrypted pipe from a remote user through the internet to the firewall. Dark background, green for defense elements, red for threat arrows."*

**On Slide:**
> **NETWORK-LEVEL DEFENSES**
>
> - **Firewall** — Filters inbound and outbound traffic
> - **DNS Filtering** — Blocks known malicious domains before connection
> - **Network Segmentation** — Compromised machine can't reach everything
> - **IDS (Intrusion Detection)** — Automated alerts on suspicious patterns
> - **VPN** — Encrypts all traffic on untrusted networks

**Speaker Notes:**
- "These are the walls around your network."
- "DNS filtering is underrated. If malware tries to phone home to its C2 server, DNS filtering blocks that domain before the connection is made. The malware is on the machine but can't talk to the attacker."
- "Network segmentation contains the blast radius. If one machine is compromised, the attacker can't jump to classified systems."

---

### Slide 38 — Personal Device Hygiene

**Visual Description:** Checklist format. Green checkmarks. Same visual style as Presentation 1's defense slides.

**Napkin.ai Prompt:** *"Create a personal device security checklist. Dark background, green checkmarks. Title: 'PERSONAL DEVICE HYGIENE'. Items: 'Keep OS and all software UPDATED — patches close the doors attackers exploit (WannaCry exploited a known, patched vulnerability)', 'Use reputable antivirus/security software and keep it updated', 'Never open attachments or click links from unknown/unexpected senders', 'Disable macros in Office documents by default', 'Use strong, unique passwords + 2FA on every account', 'Regular backups — offline or air-gapped — your insurance against ransomware (AIIMS had no usable backups)', 'Disable USB autorun — never plug in found/unknown USB devices'. Military checklist style."*

**On Slide:**
> **PERSONAL DEVICE HYGIENE**
>
> - [ ] Keep OS and all software **updated** — WannaCry exploited a known, patched vulnerability
> - [ ] Use reputable **antivirus/security software** — keep it updated
> - [ ] **Never open attachments** or click links from unknown senders
> - [ ] **Disable macros** in Office documents by default
> - [ ] **Strong, unique passwords + 2FA** on every account
> - [ ] **Regular backups** — offline/air-gapped — AIIMS had no usable backups
> - [ ] **Disable USB autorun** — never plug in unknown devices

**Speaker Notes:**
- "Every item here directly counters something we discussed today."
- "Updates close the vulnerabilities WannaCry exploited — that ransomware only worked because systems hadn't applied a patch that was available for months."
- "Disabling macros stops weaponized Office documents. Disabling USB autorun stops Agent.BTZ-style attacks."
- "Backups make ransomware irrelevant. AIIMS was crippled for weeks partly because they didn't have clean, usable backups. If you have an air-gapped backup, you can wipe and restore."

---

### Slide 39 — USB & Physical Media Discipline

**Visual Description:** USB drive with a red "X" over it. Beside it: organization-issued encrypted drive with green checkmark.

**Napkin.ai Prompt:** *"Create a visual for USB and physical media discipline. Left: standard USB drive with large red X overlay — labeled 'NEVER: Unknown, found, or personal USB devices'. Right: encrypted organization-issued USB drive with green checkmark — labeled 'ONLY: Organization-issued, encrypted storage media'. Center: text 'Agent.BTZ breached the entire US DoD through ONE USB drive.' Dark background."*

**On Slide:**
> **USB & PHYSICAL MEDIA DISCIPLINE**
>
> **NEVER** plug in a found or unknown USB device
> **NEVER** use personal USB drives on work/military machines
> **ALWAYS** disable USB autorun on all machines
> **ONLY** use organization-issued, encrypted storage media
>
> Agent.BTZ breached the entire US DoD through **one USB drive.**
> *If you find a USB drive — report it. Don't explore it.*

**Speaker Notes:**
- "One USB drive. The entire Department of Defense compromised. 14 months to clean."
- "If you find a USB drive — in a parking lot, a conference room, a hallway — do not plug it in. Report it."

---

### Slide 40 — Organizational SOPs: Four Pillars

**Visual Description:** Four pillars/columns, each with a header icon and brief description. Green accent.

**Napkin.ai Prompt:** *"Create a four-pillar organizational defense diagram. Four columns, each with an icon and description: Pillar 1: 'TRAINING — Regular security awareness. Simulated phishing tests. Not once-a-year checkbox.' Pillar 2: 'REPORTING CULTURE — Clear, fast, no-blame incident reporting. Speed saves damage.' Pillar 3: 'AUDITING — Regular security audits and penetration testing. Find the gaps first.' Pillar 4: 'LEAST PRIVILEGE — Users only get access they need. Limits blast radius of any compromise.' Dark background, green pillar headers."*

**On Slide:**
> **ORGANIZATIONAL DEFENSES — THE FOUR PILLARS**
>
> **1. TRAINING** — Regular awareness sessions. Simulated phishing tests.
> **2. REPORTING** — Clear, fast, no-blame incident reporting. Speed saves damage.
> **3. AUDITING** — Regular penetration testing. Find the gaps before the enemy does.
> **4. LEAST PRIVILEGE** — Users only get access they need. Limits blast radius.

**Speaker Notes:**
- "Individual discipline is essential. Organizational systems make it scalable."
- "Reporting culture is critical. If someone clicks a bad link and is afraid to report it — the attack spreads for days. A no-blame, fast-report culture is a security asset."
- "Least privilege — if a junior clerk's machine is compromised, the attacker should only have clerk-level access. Not classified systems, not command infrastructure."

---

## BLOCK E — Field Protocol (0:68 – 0:75) | Slides 41–42

**Primary Method:** Visual walkthrough

---

### Slide 41 — Incident Response: 6 Steps

**Visual Description:** Six numbered steps in a vertical flow. Each with a bold action word and one-line instruction. Red/urgent styling. Sequential — like a field manual procedure.

**Napkin.ai Prompt:** *"Create a 6-step incident response protocol in vertical flow format, like a military field manual. Step 1: 'DISCONNECT — Remove from network. Unplug ethernet. Disable Wi-Fi. Do NOT power off.' Step 2: 'DO NOT TAMPER — Don't delete files. Don't run cleanup tools. Don't factory reset. Preserve evidence.' Step 3: 'REPORT — Contact unit IT security / CISO immediately. Time is critical.' Step 4: 'DOCUMENT — Write down: What did you click? When? What did you observe?' Step 5: 'ISOLATE — Warn adjacent users on the same network. Prevent lateral spread.' Step 6: 'CREDENTIAL RESET — From a different, clean device, change all passwords.' Red numbered steps, bold action words, dark background."*

**On Slide:**
> **COMPROMISED — WHAT DO YOU DO?**
>
> **1. DISCONNECT** — Remove from network. Unplug ethernet. Disable Wi-Fi. Do NOT power off.
> **2. DO NOT TAMPER** — Don't delete files. Don't run cleanup tools. **Preserve evidence.**
> **3. REPORT** — Contact unit IT security / CISO immediately. **Time is critical.**
> **4. DOCUMENT** — What did you click? When? What did you observe?
> **5. ISOLATE** — Warn adjacent users on the same network. Prevent lateral spread.
> **6. CREDENTIAL RESET** — From a *different, clean device*, change all passwords.

**Speaker Notes:**
- "Step 1 — disconnect. This cuts the attacker's C2 channel. No more commands, no more exfiltration."
- "Step 2 — do NOT tamper. Do not factory reset. Do not try to 'fix' it. The forensic team needs the malware, the logs, the connections."
- "Step 3 — report immediately. This is operational discipline. The faster the security team knows, the faster they contain it."
- "Step 4 — document while it's fresh. What you clicked, when, what you noticed."
- "Step 5 — warn others on the shared network. Worms spread laterally."
- "Step 6 — from a clean device, change your passwords. Email first, then banking, then everything else."

---

### Slide 42 — Reporting is Discipline

**Visual Description:** Single statement. Large text. Green accent. Clean.

**On Slide:**
> Reporting a compromise is not a failure.
> **It is operational discipline.**
>
> The faster you report, the smaller the damage.

**Speaker Notes:**
- "If you click a bad link — report it. Immediately."
- "The person who reports in 5 minutes limits the damage to one machine. The person who stays silent out of embarrassment lets the attacker spread across the network for days."
- "Reporting is rewarded. Silence is the risk."

---

## CLOSE — Final Debrief & Q&A (0:75 – 0:80) | Slides 43–45

---

### Slide 43 — Tying Both Sessions Together

**Visual Description:** Two-column layout. Left: Session 1 summary (phone icon, 6 attack vectors). Right: Session 2 summary (malware/code icon, construction → deployment → defense). A connecting line at the bottom.

**Napkin.ai Prompt:** *"Create a two-column summary tying two presentation sessions together. Left column 'SESSION 1: THE DEVICE': phone icon, text 'The device is the door. 6 attack vectors: cables, Wi-Fi, links, apps, telecom, social engineering.' Right column 'SESSION 2: THE WEAPON': code/malware icon, text 'Malware is the weapon. Built in 5 phases, deployed silently, operates invisibly.' Connecting line at bottom: 'The adversary relies on one thing: human error. Every defense starts with your behavior.' Dark background."*

**On Slide:**
> **TWO SESSIONS. ONE MISSION.**
>
> | Session 1: THE DEVICE | Session 2: THE WEAPON |
> |----------------------|----------------------|
> | The device is the **door** | Malware is the **weapon** that walks through it |
> | 6 attack vectors | Built in 5 phases, deployed silently |
> | Harden your phone | Harden your systems, your network, your behavior |
>
> The adversary relies on one thing above all: **human error.**
> Every defense starts with your behavior.

**Speaker Notes:**
- "Session 1 was about the entry point — your phone, six ways in. Session 2 was about the weapon — how malware is built, deployed, and operated."
- "In every case — every walkthrough, every case study — the attacker needed one thing: a mistake. A click, a plug-in, a skipped update."

---

### Slide 44 — Three Behavioral Changes

**Visual Description:** Three numbered items. Large text. Green checkmarks.

**Napkin.ai Prompt:** *"Create a final action slide with three behavioral changes. Dark background, large green numbered items: '1. Audit your phone and computer today — permissions, unknown sources, pending updates, connected networks.' '2. Never click, plug in, or install anything you didn't expect, verify, and request.' '3. Report anything suspicious immediately — speed saves damage.' Title: '3 THINGS TO DO TODAY'. Military briefing style."*

**On Slide:**
> **3 THINGS TO DO TODAY**
>
> **1.** Audit your phone and computer — permissions, unknown sources, pending updates, connected networks.
>
> **2.** Never click, plug in, or install anything you didn't **expect, verify, and request.**
>
> **3.** Report anything suspicious **immediately** — speed saves damage.

**Speaker Notes:**
- "If you do nothing else after today, do these three things."
- "Number 1: audit your devices tonight."
- "Number 2: zero-trust mindset for everything digital. If you didn't expect it, verify it, and request it — don't touch it."
- "Number 3: report. Don't wait. Don't fix it yourself. Report."

---

### Slide 45 — Closing Statement

**Visual Description:** Dark background. White text. Centered. Final slide.

**Napkin.ai Prompt:** *"Create a final closing slide for a cybersecurity presentation to military personnel. Text: 'You protect this country's borders. These sessions are about protecting the digital perimeter — starting with the device in your pocket.' Below: 'Thank you.' Dark background, white text, clean and impactful. No decorations."*

**On Slide:**
> You protect this country's borders.
>
> These sessions are about protecting the **digital perimeter** —
> starting with the device in your pocket.
>
> **Thank you.**

**Speaker Notes:**
- Deliver slowly. Direct eye contact.
- "You protect this country's borders. You train for it, you sacrifice for it."
- "The digital perimeter is part of that border now. Every phone, every laptop, every network connection is a front line."
- "What you learned today isn't IT advice. It's operational security. And it starts with you."
- Pause. "Thank you. I'll take any final questions."

---

## Appendix A: Slide Design Guidelines

| Element | Specification |
|---------|--------------|
| **Background** | Dark navy / black (#0a0e1a) |
| **Primary text** | White (#FFFFFF) |
| **Threat/Red Team accent** | Red (#E63946) |
| **Defense/Blue Team accent** | Green (#2EC4B6) |
| **Case Study accent** | Amber/Gold (#F4A261) |
| **Section headers** | Large, bold, uppercase |
| **Body text** | Minimal — max 5-6 bullet points, max 12 words each |
| **Font** | Clean sans-serif (Inter, Roboto, or Segoe UI) |
| **Imagery** | Diagrams, mockups, split-view comparisons — no stock photos, no clip art |
| **Animations** | None. Clean transitions only. |
| **Continuity** | Same template as Presentation 1 — one cohesive operation |

## Appendix B: Equipment Checklist

| Item | Purpose |
|------|---------|
| Your laptop | Presentation slides |
| Downloaded videos from Presentation 1 | May reference/re-show clips |
| Projector compatibility tested | Test resolution, aspect ratio before session |
| Backup slides on USB | In case laptop has issues |
