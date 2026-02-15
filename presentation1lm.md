# Presentation: "The Device in Your Pocket: A Threat Assessment"

## Presentation Context

This is a cybersecurity awareness presentation for 120 military personnel, hosted by the Central Detective Training Institute (CDTI), India. The presenter is a Senior Data Scientist. The tone is an intelligence briefing combined with a Red Team / Blue Team approach. Duration: 80 minutes. Total slides: 50.

## Design Specifications

- **Background:** Dark navy / black (#0a0e1a)
- **Primary text:** White (#FFFFFF)
- **Threat accent color:** Red (#E63946) — used for attack content, Red Team sections, warnings
- **Defense accent color:** Green (#2EC4B6) — used for defense content, Blue Team sections, checklists
- **Caution accent color:** Amber (#F4A261) — used for warning signs
- **Font:** Clean sans-serif (Inter, Roboto, or Segoe UI)
- **Style:** Military-clean. Minimal text per slide. No stock photos, no clip art, no decorative elements. No animations. Clean transitions only.
- **Section numbering:** Each of the 6 attack vectors has a large dim "01"–"06" in red on its section title slide for wayfinding.

---

## Slide 1 — Title Slide

**Layout:** Title centered. Thin red horizontal line separating title from subtitle. CDTI logo bottom-left, presenter name bottom-right.

**Text:**
- Title: THE DEVICE IN YOUR POCKET
- Subtitle: A Threat Assessment
- Bottom: [Presenter Name] | Senior Data Scientist | Central Detective Training Institute

---

## Slide 2 — The Hook

**Layout:** Single line of text, large font, centered. Nothing else on the slide.

**Text:**
- "How many of you have your phone in your pocket right now?"

---

## Slide 3 — Strava Heat Map Incident

**Layout:** Left half shows the Strava global heat map (bright orange/white GPS activity trails on a dark world map). Right half shows a zoomed-in view of a military base with activity trails outlining the base perimeter and patrol routes, circled in red.

**Text:**
- Title: STRAVA HEAT MAP INCIDENT — 2018
- Body: Fitness tracking data from soldiers' phones revealed the exact layout and patrol routes of secret military bases worldwide.

---

## Slide 4 — The Scale of the Threat

**Layout:** Three large statistics stacked vertically. Numbers in red, context text in white.

**Text:**
- 5.4 BILLION — mobile phone users worldwide
- 91% — of cyberattacks begin with a phishing message
- 560,000 — new malware variants detected every day
- Bottom line: You are a high-value target. Your rank, your access, your operational knowledge — these are worth stealing.

---

## Slide 5 — Session Frame

**Layout:** Text centered, bold, on dark background.

**Text:**
- Title: TODAY'S BRIEFING
- Body: I will show you exactly how your phone can be turned into an enemy asset — through real attack footage, live device checks, and documented operations. Then I will give you the playbook to make sure it never happens to yours.

---

## Slide 6 — Section Title: Physical & Proximity Attacks

**Layout:** Large dim "01" in red on the left. Title in bold white. Subtitle below. Red accent bar at top.

**Text:**
- 01 | PHYSICAL & PROXIMITY ATTACKS
- Subtitle: Cables, charging stations, and close-range exploits

---

## Slide 7 — Juice Jacking

**Layout:** Three-step horizontal flowchart. Step 1: Phone plugged into public USB charging station at airport. Step 2: Zoomed cross-section of USB cable showing power pins AND data pins both active, data pins highlighted red. Step 3: Data flowing from phone through cable to hidden attacker device. Each step labeled.

**Text:**
- Title: JUICE JACKING — THE CHARGING TRAP
- Step 1: You plug into a public USB charging station (airport, hotel, mall)
- Step 2: The USB port carries both power and data — you can't tell which is active
- Step 3: While your phone charges, an attacker silently extracts data or installs malware
- Footer: FBI advisory (2023): "Avoid using free charging stations in airports, hotels, or shopping centers."

---

## Slide 8 — The O.MG Cable

**Layout:** Side-by-side comparison. Left: standard white USB charging cable labeled "NORMAL CABLE". Right: identical-looking cable labeled "O.MG CABLE — ATTACK TOOL". Subtle red glow around the O.MG cable. Description below.

**Text:**
- Title: THE O.MG CABLE
- Body: Looks identical to a normal charging cable. Contains a hidden wireless implant.
- Bullet points: Attacker can remotely execute commands on your device | Keystroke injection, data exfiltration, payload delivery | Cost: ~$120. Looks like a $5 cable.
- Footer: VIDEO: Watch it in action →
- Note: A pre-recorded video of the O.MG cable demonstration plays after this slide.

---

## Slide 9 — Bluetooth & NFC Attacks

**Layout:** Person silhouette in crowded public space (train station/airport). Concentric Bluetooth signal circles (~10m range) radiating from their phone. Red attacker device icons within range. Three attack types labeled.

**Text:**
- Title: BLUETOOTH & NFC — INVISIBLE RANGE ATTACKS
- BlueBorne (2017): Full device takeover via Bluetooth. No pairing needed. No user interaction. Affected 8.2 billion devices.
- Bluesnarfing: Attacker extracts contacts, messages, and files over Bluetooth without your knowledge.
- NFC Bump: Malicious data or links injected by tapping/brushing against your phone in a crowd.
- Footer: Range: ~10 meters for Bluetooth. Physical contact for NFC.

---

## Slide 10 — Physical & Proximity: Defense Summary

**Layout:** Three-column defense card. Each column: threat name at top, countermeasure below. Green checkmark icons.

**Text:**
- Title: YOUR DEFENSE
- Column 1: Juice Jacking → Carry your own charger. Use power outlets, not USB ports. Use a data blocker.
- Column 2: Malicious Cables → Never borrow or use unknown cables. Only use your own, purchased new.
- Column 3: Bluetooth / NFC → Turn off Bluetooth and NFC when not actively in use.

---

## Slide 11 — Transition

**Layout:** Single line of text, italic, centered.

**Text:**
- That was physical proximity. Now — what happens when you connect to a network.

---

## Slide 12 — Section Title: Rogue Wi-Fi

**Layout:** Large dim "02" in red on left. Title in bold white. Red accent bar at top.

**Text:**
- 02 | ROGUE WI-FI & EVIL TWIN ATTACKS
- Subtitle: The network you trust might be the enemy

---

## Slide 13 — Evil Twin Attack

**Layout:** Three-panel horizontal diagram. Panel 1: Legitimate Wi-Fi router broadcasting "Hotel_WiFi". Panel 2: Attacker's laptop broadcasting stronger signal also named "Hotel_WiFi". Panel 3: Phone connecting to attacker's stronger signal, all traffic (email, passwords, browsing icons) flowing through attacker's laptop to internet.

**Text:**
- Title: HOW AN EVIL TWIN ATTACK WORKS
- Step 1: Attacker broadcasts a Wi-Fi network with a trusted name: "Hotel_WiFi", "Airport_Free"
- Step 2: Your phone remembers the name and connects automatically — no prompt, no warning
- Step 3: All your traffic flows through the attacker's machine — passwords, emails, browsing
- Footer: Setup time: 2 minutes. Cost: free. Equipment: a laptop.

---

## Slide 14 — SSL Stripping

**Layout:** Split screen. Top: browser address bar showing "https://bank.com" with green padlock, labeled "WHAT YOU EXPECT". Bottom: identical page but address bar shows "http://bank.com" with no padlock, highlighted red, labeled "WHAT THE ATTACKER GIVES YOU". Red arrow between them labeled "SSL STRIPPED".

**Text:**
- Title: SSL STRIPPING
- Attacker intercepts your HTTPS connection and downgrades it to HTTP
- The page looks identical — but the encryption is gone
- Your username and password travel across the network in plain text
- Footer: You won't notice. The page looks the same.

---

## Slide 15 — Video: Rogue Wi-Fi Demo

**Layout:** Simple slide with video title centered. Play icon.

**Text:**
- Title: VIDEO: ROGUE WI-FI ATTACK DEMONSTRATION
- Subtitle: Watch an attacker intercept live traffic on a fake network.
- Note: A pre-recorded Evil Twin / Wi-Fi MITM demonstration video plays here (2-3 minutes).

---

## Slide 16 — Live Device Audit: Saved Wi-Fi Networks

**Layout:** Title card before switching to live phone screen mirror.

**Text:**
- Title: LIVE CHECK: YOUR SAVED WI-FI NETWORKS
- Subtitle: Let's see what your phone remembers.
- Note: Presenter mirrors their phone screen on the projector, navigates to Settings → Wi-Fi → Saved Networks, and shows the list of remembered networks. Demonstrates deleting/forgetting unnecessary networks live.

---

## Slide 17 — Rogue Wi-Fi: Defense Summary

**Layout:** Two-column table. Left column "DO" in green. Right column "DON'T" in red.

**Text:**
- DO: Use a trusted VPN on any public network | Delete saved Wi-Fi networks you no longer use | Verify network names with staff before connecting | Use mobile data instead of public Wi-Fi for sensitive tasks
- DON'T: Connect to unknown/open Wi-Fi networks | Trust a network just because the name looks familiar | Enter passwords or banking details on public Wi-Fi | Leave Wi-Fi on when not actively needed

---

## Slide 18 — Section Title: Deceptive Links

**Layout:** Large dim "03" in red on left. Title in bold white. Red accent bar.

**Text:**
- 03 | DECEPTIVE LINKS & CONTENT
- Subtitle: Phishing, smishing, fake sites, QR codes, and drive-by downloads

---

## Slide 19 — Spot the Threat #1: Phishing SMS

**Layout:** Large phone screen mockup showing a realistic phishing SMS. Red flags are NOT highlighted — this is a test for the audience.

**Text:**
- Title: SPOT THE THREAT #1 — You receive this SMS. What do you do?
- SMS content: "SBI ALERT: Your account has been temporarily suspended due to unusual activity. Verify your identity immediately to restore access: http://sbi-secure-verify.xyz/login. Failure to verify within 24 hours will result in permanent account closure. — SBI Security Team"
- Note: Presenter pauses, then reveals red flags: fake URL domain, urgency/fear language, banks don't send suspension links via SMS, no personalization.

---

## Slide 20 — Spot the Threat #2: Fake Login Page

**Layout:** Side-by-side comparison. Left: real Google login page with URL "accounts.google.com". Right: fake Google login page (visually identical) with URL "accounts-google.securelogin.com". Magnifying glass icon over the URL bars.

**Text:**
- Title: SPOT THE THREAT #2
- Subtitle: One of these is Google. The other steals your password. Can you tell which is which?
- Note: Presenter reveals that "securelogin.com" is the real domain, "accounts-google" is just a subdomain the attacker created. On a phone's small screen, most people won't notice the difference.

---

## Slide 21 — Spot the Threat #3: QR Codes & Shortened URLs

**Layout:** Split screen. Left — Scenario A: public poster saying "FREE WI-FI — Scan QR Code to Connect" with a QR code. Right — Scenario B: WhatsApp chat message from "Rahul" saying "Bro check this out amazing deal!! bit.ly/xK9mP2".

**Text:**
- Title: SPOT THE THREAT #3
- Scenario A: A poster in a café says "Free Wi-Fi — Scan to Connect" with a QR code.
- Scenario B: A WhatsApp contact sends "Check this out! bit.ly/xK9mP2"
- Question: Would you scan? Would you click?
- Note: QR codes are URLs you can't read before scanning. Shortened URLs hide the real destination. Both are blind clicks.

---

## Slide 22 — Drive-by Downloads

**Layout:** Three-step horizontal flow. Step 1: Person browsing a normal-looking news website on their phone. Step 2: Same webpage with hidden red code snippets visible in the background (exploit code). Step 3: Malware icon silently installing on the phone — no popup, no notification.

**Text:**
- Title: DRIVE-BY DOWNLOADS — NO CLICK REQUIRED
- Step 1: You visit a website — even one you visit regularly
- Step 2: The page has been compromised with hidden exploit code
- Step 3: Malware downloads and installs automatically — no click, no popup, no permission
- Footer: You didn't agree. You didn't notice. Your phone is now compromised.

---

## Slide 23 — Case Study: Phishing Attack Chain

**Layout:** Timeline infographic, five steps left to right, each as a card with icon and text. Red arrows connecting steps.

**Text:**
- Title: CASE STUDY: ANATOMY OF A PHISHING ATTACK
- Step 1: Phishing email sent to government employee — "Urgent: Verify your credentials"
- Step 2: Employee clicks link → enters credentials on fake portal
- Step 3: Attacker captures credentials → logs into real email account
- Step 4: From the email, attacker resets passwords on banking, social media, internal portals
- Step 5: Sensitive documents exfiltrated. Contact lists harvested. Attack spreads to colleagues.
- Footer: One email. One click. Full compromise in under 10 minutes.

---

## Slide 24 — The 91% Stat + Defense

**Layout:** Large "91%" in red centered. Defense points in green below.

**Text:**
- Main stat: 91% of all cyberattacks begin with a phishing message. — Verizon Data Breach Investigations Report
- Defense 1: Never click links in unexpected messages — type URLs yourself
- Defense 2: Verify the sender through a different channel before acting
- Defense 3: If it creates urgency or fear — that IS the red flag

---

## Slide 25 — Section Title: Malicious Apps

**Layout:** Large dim "04" in red on left. Title in bold white. Red accent bar.

**Text:**
- 04 | MALICIOUS APPS & PERMISSION ABUSE
- Subtitle: The gatekeeper you disabled and the permissions you ignored

---

## Slide 26 — Unknown Sources: Two Paths

**Layout:** Two-path comparison diagram. Left path (green, "SAFE PATH"): App from Play Store → Google security screening → Safe install. Right path (red, "DANGEROUS PATH"): APK via WhatsApp → No screening → Unknown Sources enabled → Installed with hidden malware. Include Android "Unknown Sources" toggle screenshot.

**Text:**
- Title: TWO PATHS TO INSTALL AN APP
- Safe: Play Store → Google screens it → Install
- Dangerous: WhatsApp APK → No screening → Unknown Sources ON → Install with hidden payload
- Footer: Enabling "Unknown Sources" removes your phone's first line of defense.

---

## Slide 27 — Trojanized App: X-Ray View

**Layout:** Single app shown with two layers. Surface layer: "Battery Optimizer Pro" with clean icon, 4.5-star rating, features list. Hidden X-ray layer peeled back to reveal: backdoor access, camera/microphone activation, contacts/SMS harvested, location tracked, data sent to external server. Red warning icons on hidden layer.

**Text:**
- Title: TROJANIZED APPS — WHAT YOU SEE vs. WHAT IT DOES
- What you see: Battery Optimizer Pro — clean icon, good rating, works as advertised
- What it does behind the scenes: Opens a backdoor to the attacker | Activates camera and microphone | Harvests contacts, SMS, call logs | Tracks your GPS location | Sends everything to an external server

---

## Slide 28 — Live Device Audit: App Permissions

**Layout:** Title card before switching to live phone screen mirror.

**Text:**
- Title: LIVE CHECK: YOUR APP PERMISSIONS
- Subtitle: Let's see what your apps have access to.
- Note: Presenter mirrors their phone screen, navigates to Settings → Privacy → Permission Manager, and reviews Camera, Microphone, Location, and Contacts permissions. Revokes unnecessary permissions live on screen.

---

## Slide 29 — Malicious Apps: Defense Summary

**Layout:** Checklist with green checkmarks.

**Text:**
- Title: YOUR DEFENSE
- NEVER enable "Install from Unknown Sources"
- Only install apps from official Play Store / App Store
- Before installing: check developer name, reviews, download count, permissions requested
- After installing: review and restrict permissions (camera, mic, location, contacts)
- Delete apps you haven't used in 3+ months — they still hold permissions
- Keep apps updated — updates patch security vulnerabilities

---

## Slide 30 — Section Title: Telecom Infrastructure Attacks

**Layout:** Large dim "05" in red on left. Title in bold white. Red accent bar. Subtle phone icon with signal waves being intercepted.

**Text:**
- 05 | TELECOM INFRASTRUCTURE ATTACKS
- Subtitle: No malware needed. No phone access needed. Just your phone number.

---

## Slide 31 — SS7 Exploitation

**Layout:** Technical diagram showing: Your Phone → Cell Tower → SS7 Network (labeled "core telecom infrastructure, designed in 1975") → Destination Phone. An Attacker node connected to the SS7 network intercepting signals. Red lines showing three interception types.

**Text:**
- Title: SS7 EXPLOITATION — THE TELECOM BACKDOOR
- SS7 (Signaling System 7) is the protocol that connects every telecom network on earth. It was built in 1975. It has no authentication.
- An attacker with SS7 access can: Listen to your calls in real time | Read your SMS messages — including OTP verification codes | Track your location globally — accurate to the nearest cell tower
- Footer: They don't need your phone. They don't need malware. They need your phone number.

---

## Slide 32 — SIM Swapping

**Layout:** Six-step vertical flowchart with icons at each step. Red arrows connecting steps.

**Text:**
- Title: SIM SWAPPING — HIJACKING YOUR PHONE NUMBER
- Step 1: Attacker gathers your details (from social media, data breaches)
- Step 2: Calls your telecom provider: "I lost my phone — transfer my number to this SIM"
- Step 3: Telecom agent transfers your number to the attacker's SIM
- Step 4: Your phone loses signal. Their phone is now yours.
- Step 5: All calls, SMS, and OTPs now go to the attacker
- Step 6: Attacker resets your email, banking, and social media using intercepted OTPs
- Footer: Your phone number is your identity. If someone steals it, they steal everything.

---

## Slide 33 — IMSI Catchers / Fake Cell Towers

**Layout:** Diagram showing two cell towers: legitimate tower (further, weaker signal, green) and IMSI catcher/fake tower (closer, stronger signal, red). Phone between them connects to the fake tower. Red lines showing captures: calls, SMS, location, device identifiers.

**Text:**
- Title: IMSI CATCHERS — FAKE CELL TOWERS
- A portable device that mimics a real cell tower
- Your phone connects to it automatically — strongest signal wins
- Captures: calls, SMS, device identifiers, precise location
- Can be deployed from a vehicle, a backpack, or a nearby building
- Used by: intelligence agencies, law enforcement, and hostile state actors.
- Footer: Your phone cannot tell the difference between a real tower and a fake one.

---

## Slide 34 — Baseband Exploits

**Layout:** Three-layer stack diagram of phone architecture. Top layer (green): "Apps — what you see and interact with". Middle layer (blue): "Operating System — Android/iOS, security controls". Bottom layer (red with warning glow): "Baseband Processor — controls ALL radio communication, runs its own firmware, invisible to OS and antivirus". Arrow from outside pointing to bottom layer.

**Text:**
- Title: BASEBAND EXPLOITS — BELOW ALL DEFENSES
- Your phone has a hidden processor that controls all radio communication. It runs its own firmware — separate from Android/iOS.
- Your antivirus can't see it
- Your OS can't monitor it
- An attacker who compromises it has hardware-level access
- Footer: This is nation-state level capability. It exists. It has been used.

---

## Slide 35 — Case Study: SS7 on 60 Minutes

**Layout:** News report styled card. Headline, subheadline, body with bullet points, quote at bottom.

**Text:**
- Title: CASE STUDY: SS7 HACK ON LIVE TELEVISION
- Subtitle: 60 Minutes (CBS) — 2016
- German security researchers demonstrated SS7 exploitation on camera:
- Target: US Congressman Ted Lieu (with his permission)
- With only his phone number, they: Intercepted and recorded his phone calls | Tracked his real-time location across Los Angeles | Read his text messages
- Quote: "Every person carrying a mobile phone should be concerned." — Rep. Ted Lieu
- Note: If available, a pre-recorded clip of the 60 Minutes segment plays here.

---

## Slide 36 — Telecom Attacks: Defense Summary

**Layout:** Defense card with green items and a red warning note at bottom.

**Text:**
- Title: YOUR DEFENSE — WHAT YOU CAN CONTROL
- Use app-based 2FA (Google Authenticator, Microsoft Authenticator) — not SMS OTP
- Set a PIN/password on your telecom account to block unauthorized SIM transfers
- Minimize personal info on social media — it fuels SIM swap attacks
- If your phone suddenly loses signal — contact your provider immediately from another phone
- For classified discussions — phones should not be in the room
- Warning: Some telecom attacks cannot be fully prevented at the individual level. Awareness is your first defense.

---

## Slide 37 — Section Title: Honeytrap & Social Engineering

**Layout:** Large dim "06" in red on left. Title in bold white. Red accent bar.

**Text:**
- 06 | HONEYTRAP OPERATIONS & SOCIAL ENGINEERING
- Subtitle: The human is always the weakest link

---

## Slide 38 — Case Study: Hamas Targeting IDF Soldiers

**Layout:** Five-phase timeline flowing left to right or top to bottom. Each phase has an icon and description.

**Text:**
- Title: CASE STUDY: HAMAS TARGETING IDF SOLDIERS (2017, 2020)
- Phase 1: PROFILE CREATION — Fake attractive profiles with stolen photos, complete bios, social media history
- Phase 2: TARGETING — Connection requests sent to identified military personnel via dating apps and social media
- Phase 3: TRUST BUILDING — Weeks of normal conversation, flirting, personal questions
- Phase 4: PAYLOAD DELIVERY — "Download this special app so we can video call" — link to trojanized app
- Phase 5: COMPROMISE — Camera, microphone, contacts, GPS — all accessible to the attacker
- Footer: Hundreds of soldiers were targeted. Multiple devices were compromised.

---

## Slide 39 — The Social Engineering Playbook

**Layout:** Circular lifecycle diagram with five stages connected by arrows in a cycle.

**Text:**
- Title: THE SOCIAL ENGINEERING PLAYBOOK
- Stage 1: RESEARCH → Study the target's social media, interests, role
- Stage 2: CONTACT → Connection request with a plausible pretext
- Stage 3: BUILD TRUST → Weeks or months of normal interaction
- Stage 4: EXPLOIT → "Click this link" / "Install this app" / "Share this info"
- Stage 5: ACCESS → Device compromised or information obtained
- Footer: The attacker's most powerful tool is patience.

---

## Slide 40 — Spot the Threat: Fake Profiles

**Layout:** Four fictional social media profile cards in a 2x2 grid. Three are real (imperfect photos, varied history, reasonable friend counts). One is fake (model-quality photo, new account, few posts but many friends, bio targeting military personnel).

**Text:**
- Title: SPOT THE THREAT — WHICH PROFILE IS FAKE?
- Profile A: Female, natural photo, account since 2019, 342 friends, posts about food and travel, works at TCS Bangalore
- Profile B: Male, professional photo, account since 2022, 89 friends, posts about tech news, works at Infosys
- Profile C: Female, model-quality photo, account since 3 months ago, 12 posts but 1,200 friends, bio: "Love meeting interesting people, especially those who serve our nation", works at Freelance Model
- Profile D: Male, casual selfie, account since 2017, 521 friends, posts about cricket and movies, works at Indian Railways
- Answer: Profile C is fake. Red flags: new account, disproportionate friend-to-post ratio, bio targeting military personnel, model-quality photo likely stolen or AI-generated.

---

## Slide 41 — Vishing & Other Social Engineering

**Layout:** Three scenario cards stacked vertically with red warning indicators on each.

**Text:**
- Title: OTHER SOCIAL ENGINEERING ATTACKS
- Card 1 — Vishing (Voice Phishing): "This is Captain Sharma from HQ IT department. We're updating security credentials. I need to verify your current password to migrate your account."
- Card 2 — Pretexting: Email from IT@defence-ministry.com: "Please install this remote support tool so we can update your system security certificates."
- Card 3 — Fake OTP Scam: SMS with OTP you didn't request, followed by a call: "Sir, I am from SBI. We accidentally sent an OTP to your number. Can you please read it back to me?"
- Footer rule: No legitimate authority will ever ask for your password, OTP, or PIN.

---

## Slide 42 — Social Engineering: Defense Summary

**Layout:** Defense card with green accent bullet points.

**Text:**
- Title: YOUR DEFENSE
- Verify unexpected contacts through a separate, trusted channel
- Never share passwords, OTPs, or PINs — no legitimate authority asks for these
- Be suspicious of new online contacts overly interested in your work or role
- Reverse image search profile photos of people you don't know
- If it feels too good to be true, or too urgent — stop and verify
- Report suspicious contacts to your security officer

---

## Slide 43 — Section Transition: Blue Team

**Layout:** Full-screen dark background. Title in green (color shift from red to green signals shift from attack to defense). Green accent bar.

**Text:**
- [ BLUE TEAM ]
- Subtitle: Defensive SOPs — Your Complete Countermeasure Playbook

---

## Slide 44 — Complete Attack Surface Map

**Layout:** Central smartphone icon with six threat vectors radiating outward like spokes of a wheel. Each spoke labeled with vector name, sub-items, and small icon. Red lines connecting threats to phone.

**Text:**
- Title: YOUR PHONE'S COMPLETE ATTACK SURFACE
- Spoke 1: Physical & Proximity (cables, charging, Bluetooth)
- Spoke 2: Rogue Wi-Fi (Evil Twin, SSL stripping)
- Spoke 3: Deceptive Links (phishing, QR codes, drive-by downloads)
- Spoke 4: Malicious Apps (trojans, permission abuse)
- Spoke 5: Telecom Infrastructure (SS7, SIM swap, IMSI catchers)
- Spoke 6: Social Engineering (honeytrap, vishing, pretexting)
- Footer: 6 categories. Multiple vectors in each. An attacker only needs one to succeed.

---

## Slide 45 — Device Hardening Checklist

**Layout:** Checklist with green checkmarks, organized in two groups.

**Text:**
- Title: HARDEN YOUR DEVICE — DO THIS TODAY
- Settings group: Disable "Install from Unknown Sources" | Audit app permissions — revoke Camera, Mic, Location from apps that don't need them | Enable automatic OS and app updates | Turn off Wi-Fi and Bluetooth when not in use | Enable full-device encryption | Set strong lock screen — 6+ digit PIN or biometric
- Cleanup group: Delete apps unused for 3+ months | Forget saved Wi-Fi networks you no longer use | Review and remove unknown connected accounts

---

## Slide 46 — Behavioral Protocols

**Layout:** Two sections. "NEVER" items in red. "ALWAYS" items in green.

**Text:**
- Title: BEHAVIORAL PROTOCOLS
- NEVER: Connect to public Wi-Fi without a VPN | Click links in unexpected messages | Install apps from outside official stores | Share passwords, OTPs, or PINs with anyone | Charge using unknown USB ports or cables | Accept connection requests from people you don't know
- ALWAYS: Type URLs yourself — don't click links | Verify unexpected requests through a separate channel | Use app-based 2FA instead of SMS OTP | Carry your own charger and cable | Report anything suspicious immediately

---

## Slide 47 — Warning Signs + Immediate Response

**Layout:** Two-column layout. Left column "WARNING SIGNS" in amber. Right column "IMMEDIATE ACTIONS" in red with numbered steps.

**Text:**
- Warning Signs: Unusual battery drain or overheating when idle | Unexpected spikes in mobile data usage | Apps appearing that you didn't install | Phone activates with no notification | Sudden signal loss (possible SIM swap) | Accounts showing login activity you don't recognize
- Immediate Actions: 1. AIRPLANE MODE — cut all connections | 2. DO NOT RESET — preserve evidence | 3. REPORT — contact unit IT security / CISO immediately | 4. CHANGE PASSWORDS — from a different, clean device | 5. DOCUMENT — write down what happened and when

---

## Slide 48 — The One-Mistake Rule

**Layout:** Minimal. Large font, centered, white on dark background.

**Text:**
- An attacker needs you to make one mistake.
- Your defense requires you to make zero.
- The rules are simple. The discipline must be absolute.

---

## Slide 49 — Three Key Takeaways

**Layout:** Three numbered points with green accent numbers.

**Text:**
- Title: DEBRIEF — 3 TAKEAWAYS
- 1. Your phone is an attack surface — treat it like sensitive equipment.
- 2. The attacker needs one mistake: one bad app, one rogue Wi-Fi, one phishing link, one borrowed cable.
- 3. Defense is simple but requires discipline — harden your device tonight, follow the protocols every day, report anything suspicious immediately.

---

## Slide 50 — Closing & Bridge to Session 2

**Layout:** Dark background. White text centered.

**Text:**
- Title: NEXT SESSION
- Body: You've seen how a phone is compromised — through cables, networks, links, apps, telecom infrastructure, and human manipulation. Now I'll show you how the weapons themselves are built.
- Teaser: "Anatomy of a Weapon: How Malware is Built & Defeated"
