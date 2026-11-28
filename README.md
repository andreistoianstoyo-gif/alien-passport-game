# RuAlien? (`v0.1 — Playable Alpha`)

A 2D galactic border control game built from scratch with Python and Pygame, inspired by *Papers, Please*.

## Note
- This is the initial playable alpha (`v0.1`) featuring a complete 7-day shift loop, procedural alien generation, document inspection, interrogation, and daily border rules.
- I built the game mechanics, UI, and rules system from scratch while learning Pygame (with minor AI help only on the temporary procedural alien shape renderer until I draw my own PNG sprites).
- Because there is no in-game tutorial yet, please read the **How to Play & Border Rules** section below before starting your shift.

## How to Play & Border Rules
Your job is to inspect every traveler arriving at the border booth and decide whether to **APPROVE** or **DENY** them. You win by surviving **7 days**; getting **3 strikes** ends the run.

- **Important UI Tip:** At the start of each day, the **Daily Rules** folder opens automatically on the right side of the screen. The **Galactic Bestiary** (B) is **behind** the Daily Rules panel, so **close Daily Rules first** (press (R) or click the folder icon) whenever you want to open and read the Bestiary.(I recommend staying with the Bestiary open so you can see the species).

**DENY the alien if ANY of the following is wrong:**
1. **Invalid Document Type:** Only a GALACTIC PASSPORT is accepted. Deny if they have an ID CARD or STUDENT ID.
2. **Expired Passport:** Current year is 2026 — deny if the passport is expiring in 2026 or earlier.
3. **Species Mismatch:** Close Daily Rules (R), open the Galactic Bestiary (B), and verify that the alien's **eyes**, **colour**, and **limbs** match their home planet (and match what is written on the passport).
4. **Lying During Interrogation:** Press (1) (2) (3) to ask about their origin, limbs, and purpose. Deny them if their answer is not the same as is it on the passport or if they want to snatch something(stealing).

## Controls


- Left Click Click documents, icons, buttons, and drag open passport by its top bar 
- P Open / Close active document 
- R Open / Close Daily Rules folder (close this to view the Bestiary behind it) 
- B Open / Close Galactic Bestiary 
- Left / Right Arrows Switch pages in the Bestiary 
- 1 2 3  Ask alien questions (Origin / Limbs / Purpose) 
- ESC Close open windows 

## Known Alpha Limitations & Roadmap
- Temporary procedural alien sprites (custom pixel-art sprite parts coming soon)
- No in-game interactive tutorial yet
- Planned: sound effects, background music, and special story events, new aliens, new planets, new game mechs

## Installation & Setup

1. Clone the repository:
   - ```git clone https://github.com/andreistoianstoyo-gif/alien-passport-game```
   - ```cd alien-passport-game```
2. Install dependencies:
   - ```pip install -r requirements.txt```
3. Run the game:
   - ```python main.py```

## GAMEPLAY PREVIEW



https://github.com/user-attachments/assets/9589ef90-5a85-4d95-bd1d-92488dadc17f

