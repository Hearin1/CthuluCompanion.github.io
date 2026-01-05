# Eldritch Ledger — Call of Cthulhu Campaign Tracker (GitHub Pages)

A lightweight, mobile-friendly Call of Cthulhu campaign tracker hosted on **GitHub Pages**.

**Goals**
- Keeper/DM view: manage campaign, sessions, NPCs, clues, handouts, and player states
- Player view: join a campaign via **invite link/code** and track their own investigator info
- “Invite codes”: unique links that let players join a campaign (with options for a real backend or a no-backend mode)

---

## Features (Planned)
TBD Potentially basic maps. 

### Player Features
- Join a campaign via **invite link / code**
- Investigator sheet:
  - Characteristics (STR/CON/DEX/APP/POW/INT/SIZ/EDU)
  - Skills list (editable)
  - HP / MP / SAN tracking + notes
  - Background, occupations, personal details
- Session notes (personal)
- Handouts/clues viewer (only what the Keeper shares)

### Keeper (DM) Features
- Create and manage campaigns
- Generate invite links/codes
- Session management: agenda, notes, timeline
- NPC tracker + locations
- Clue board (pin clues, link to NPCs/locations)
- Share handouts to specific players or entire group
- Optional “fog-of-war” style reveal system

---

## How “Invite Codes” Will Work

GitHub Pages is static, so we support Backend Enabled mode.

### Backend-Enabled (Recommended for Real Multiplayer)
- Store campaigns, players, and invite codes in a backend service like:
  - **Supabase (Postgres + Auth)**  
  - Firebase  
  - Cloudflare Workers + KV/D1  
- Keeper generates an invite code stored server-side
- Players join with the code and get real-time synced updates


---

## Tech Stack (Planned)

- **Frontend:** Vanilla HTML/CSS/JS (or React later if needed)
- **Storage (Mode A):** LocalStorage + JSON export/import
- **Storage (Mode B):** Supabase (recommended)
- **Hosting:** GitHub Pages

---

## Repo Structure (Planned)

