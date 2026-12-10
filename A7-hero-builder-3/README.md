A7 Hero Builder Adventure Game

What it does?
This version of Hero Builder is built so that it doesn't crash, complete with tests to prove it. On startup it runs 4 automated tests and prints "All tests passed!" Then it:
- Loads the saved hero via try/except/else/finally. If the save file is missing or corrupt it falls back to a "Guest" hero rather than crashing.
- Asks for the hero's level (1–20) and the number of rounds fought (0 or more). If you enter letters or a number outside the acceptable range it will ask again.
- Simulates each round of battle and then produces a battle report with total damage, average damage and a level up if one has been earned.
- 0 rounds handled (hero fled) by taking the average as 0 rather than attempting to divide by zero.

How to run it?
Try typing abc or 50 for the level to see it re-prompt, and 0 for rounds to see it handle zero rounds. Then continue answering the prompt given.

<img width="400" height="350" alt="Screenshot 2026-12-09 at 10 53 04 PM" src="https://github.com/user-attachments/assets/08de3362-ba3d-4115-a9c2-36e7b9629165" />

When should code raise an exception, and when should it use an assertion?
Code should raise an exception for problems that can arise in normal use, like someone typing letters instead of a number,  so that the program can deal with it and carry on. An assertion is for checking my own logic so if one fails that means there's a bug in the code, not a user error. In my Hero Builder get_level() will raise a ValueError for bad input whereas roll_damage() uses an assert to ensure the bonus is never negative.
