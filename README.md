# Reqord — Hiring Alignment, Context & Proof-of-Work Record

**Reqord** (*Req + Record*) is an open-source, privacy-first Claude Plugin built for **Recruiters, Talent Acquisition Specialists, and Hiring Managers**.

Traditional recruiting tools belong to the employer, and standard brag-doc trackers are built for software engineers. Reqord fills the gap for hiring professionals by solving two everyday problems in one private workflow:

1. **Catch Hiring Scope Drift & Delays Early:** Pulls scattered conversations across Gmail, Google Drive (Gemini Meet Notes), Fireflies, Read.ai recaps, Slack, WhatsApp, LinkedIn, and ATS trackers into one chronological timeline—flagging silent requirement changes, rate pushbacks, and slow client feedback so you can prepare calm, evidence-backed responses privately.
2. **Build an Anonymized Proof-of-Work & Case-Study Portfolio:** Lets you log resolved conflicts, cleared blockers, and process fixes with all confidential client and candidate names stripped out—turning day-to-day fires into anonymized case studies, performance-review summaries, CV bullets, and ~250-word STAR interview stories.

> **Privacy Boundary:** Reqord has zero external servers and stores nothing centrally. All context stays strictly inside your own Claude, Google Drive, or Notion accounts, and raw internal chats are never shared with clients or external stakeholders.

---

## What Reqord Does (4 Built-In Commands)

| Command | What It Does |
| :--- | :--- |
| **`/reqord:req-brief`** | Searches connected tools and dropped files for a role or client, compares Day-1 scope against later drift, flags rate/budget mentions and blockers (including mixed English + Banglish), and builds a sourced timeline. |
| **`/reqord:req-argue`** | Builds a private, fact-backed reasoning pack for rate pushbacks, scope-creep resets, feedback delays, or call prep—citing exact dates and agreements without exposing raw internal threads. |
| **`/reqord:career-vault`** | Guides you through logging a **Conflict Resolution**, **Blocker Overcome**, **Process / Solution Built**, or **Hiring Achievement**, strips all identifying names, and saves it to your private `My Reqord Proof-of-Work Vault` doc. |
| **`/reqord:portfolio-prep`** | Turns your logged Proof-of-Work entries into anonymized case studies, annual appraisal summaries, metric-driven CV bullets, or ~250-word STAR interview stories. |

---

## How to Install & Set Up Reqord

### Option A: Claude Desktop (1-Click GitHub Plugin Install)
1. Open **Claude Desktop** and go to **Settings → Capabilities** (or **Customize → Plugins**).
2. Click **Add → Add marketplace** and paste this repository URL:
   `https://github.com/nafisatasneem10-boop/reqord`
3. Install **Reqord** and start using `/reqord:req-brief`, `/reqord:req-argue`, `/reqord:career-vault`, and `/reqord:portfolio-prep`.

### Option B: Claude Web (`claude.ai`) — Upload Individual Skills
1. Click the green **Code** button at the top of this GitHub page and choose **Download ZIP**, then unzip the folder on your computer.
2. On `claude.ai`, open **Settings → Capabilities → Skills** and upload any `SKILL.md` file from the `skills/` folder.

### Option C: Free Claude Accounts (Zero-Setup Copy-Paste)
If custom Skills or Plugins are not yet visible on your Free Claude account, open any `SKILL.md` file inside the `skills/` folder above, copy its text, and paste it at the start of a Claude chat alongside your notes or files.

---

## Connecting Your Daily Hiring Tools

### Automatic Connectors (Enable in Claude Settings → Connectors)
Turn on whichever tools you already use inside your own Claude account:
- **Gmail:** Automatically searches client and candidate email threads.
- **Google Drive:** Automatically reads **Gemini Meet Notes** saved in your Drive and saves your private `My Reqord Proof-of-Work Vault` doc.
- **Fireflies.ai & Slack:** Pulls meeting summaries and internal hiring channel updates directly.
- **Read.ai:** Enable Read.ai's automatic email recap to Gmail (or Google Drive sync) so Claude reads every recap automatically.

### Safe File Drops for Locked Apps (No Account-Ban Risk)
WhatsApp and LinkedIn restrict third-party automation and ban accounts that use unauthorized inbox scrapers. Drop exported files directly into your Claude chat whenever needed:
- **WhatsApp:** Export chat without media (`.txt`) and drop it into chat. Reqord parses timestamps and mixed English/Banglish recruiting phrases.
- **LinkedIn:** Download `messages.csv` from **Settings & Privacy → Data privacy → Get a copy of your data** (or paste a single DM thread).
- **Hiring Platforms / ATS:** Export your candidate pipeline tracker as `.csv` and drop it into chat for stage counts and drop-off analysis.

---

## Repository Structure

- `.claude-plugin/marketplace.json` — Marketplace manifest for Claude Plugin installation
- `.claude-plugin/plugin.json` — Plugin metadata and version configuration
- `skills/req-brief/SKILL.md` — Requisition timeline, scope-drift detector, and blocker brief
- `skills/req-argue/SKILL.md` — Evidence-backed negotiation and stakeholder argument prep
- `skills/career-vault/SKILL.md` — Anonymized conflict-resolution and proof-of-work logger
- `skills/portfolio-prep/SKILL.md` — Case study, appraisal, CV bullet, and STAR story generator
