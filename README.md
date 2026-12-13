# RuAlien? 

A 2D galactic border control game I built from scratch, inspired by *Papers, Please*.

## Note
- This is the initial game, you work 7 days at a galactic border booth and after 5 aliens verified you go to the next day. It also have random aliens generator and random names for them.
- I built the game mechanics, interface, and rules while learning Pygame (i used ai to learn pygame and to render the aliens, like to generate them until i make my own sprites, i couldn't just ship the game with some squares).
- Because there is no tutorial yet, please read the **How to Play & Border Rules** before starting to play the game.

## How to Play & Border Rules
Your job is to inspect every alien arriving at the border booth and decide if they enter the airport or not. You win by passing the 7 days(a day passes after 5 aliens); if you are wrong for 3 times you lose.

- At the start of each day, the **Daily Rules** folder opens automatically on the right side of the screen. The **Galactic Bestiary** (B) is behind the Daily Rules panel, so close Daily Rules first (press (R) or click the folder icon) whenever you want to open and read the Bestiary.(I recommend staying with the Bestiary open so you can see the species).

**DENY the alien if ANY of the following is wrong:**
- you have 4 situations where you should deny:
- if the alien has another type of document, like student id or id card, those are not accepted, just the galactic passport is accepted
- if the alien has a passport that's expired, current year is 2026 so everything under you have to deny(especially if it's 2026, it's considered expired)
- check the bestiary(you need to close the daily rules with R and open the bestiary with B) for the specific traits of a single type of alien(check the limbs, colour and eyes and their home planet)
- ask the question and if they lie(about planet or limbs) or they are saying that they want to snatch something, you ABSOLUTELY deny them


## Controls


- Left Click Click documents, icons, buttons, and drag open passport by its top bar 
- P Open / Close active document 
- R Open / Close Daily Rules folder (close this to view the Bestiary behind it) 
- B Open / Close Galactic Bestiary 
- Left / Right Arrows Switch pages in the Bestiary 
- 1 2 3  Ask alien questions (Origin / Limbs / Purpose) 
- ESC Close open windows 

## Things to come
- Temporary procedural alien sprites (custom sprites parts coming sooooooon)
- No tutorial yet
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

