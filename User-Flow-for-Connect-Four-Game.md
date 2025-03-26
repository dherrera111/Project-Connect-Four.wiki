
## **Start Game**
1. **Launch Application**  
   - Display welcome message.
   - Show game menu:
     - (1) Human vs Human  
     - (2) Human vs AI  
     - (3) Exit  

2. **User Selects Game Mode**  
   - **1:** Human vs Human mode.
   - **2:** Human vs AI mode.
   - **3:** Exit the game.

---

## **Initialize Players**
1. **For Human vs Human Mode:**
   - Ask for **Player 1's name** (assigned 'X').
   - Ask for **Player 2's name** (assigned 'O').

2. **For Human vs AI Mode:**
   - Ask for **human player's name** (Player 1, 'X').
   - Assign AI bot as Player 2 ('O').

3. **Initialize Game Board:**
   - Create an empty board (6 rows × 7 columns).
   - Set Player 1 to start first.

---

## **Game Loop**
Repeats until a player wins or the game ends in a draw.

1. **Display Current Board**
   - Update and print the board.

2. **Current Player's Turn:**
   - **If Human’s Turn:**
     - Prompt user to select a column (1-7).
     - Validate input (ask again if invalid).
   - **If AI’s Turn:**
     - AI selects a valid column randomly.

3. **Drop Piece into Selected Column:**
   - Check if column is valid.
   - Place piece in the lowest available row.

4. **Check Game Status:**
   - **Win Condition:** Four in a row (horizontal, vertical, diagonal).
   - **Draw Condition:** No more moves available.

5. **Switch Turn to Next Player.**

---

## **End of Game**
1. **If a Player Wins:**
   - Display final board.
   - Announce the winner.

2. **If It’s a Draw:**
   - Display final board.
   - Announce the draw.

3. **Play Again Prompt:**
   - Ask: **“Play again? (Y/N)”**
   - **Y:** Restart the game.
   - **N:** Return to menu or exit.



## **Final Steps**
🔹 **Testing & Debugging**  
🔹 **Code Optimization & Comments**  
🔹 **Enhancing UI/UX (animations, AI improvements)**  
