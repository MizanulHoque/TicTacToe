# 🎮 Tic Tac Toe Game (Java Swing)

A simple **Tic Tac Toe** desktop application built using **Java Swing** and **AWT**.  
This project allows two players to play the classic Tic Tac Toe game with a graphical interface, score tracking, and reset/exit functionalities.

---

## 🧩 Features

- 🎯 **Two Player Mode (X vs O)**
- 🧮 **Automatic Win Detection**
  - Highlights winning combinations.
  - Displays a message announcing the winner.
- 🧠 **Score Counter**
  - Tracks total wins for Player X and Player O.
- 🔁 **Reset Button**
  - Resets both the board and player scores.
- ❌ **Exit Button**
  - Closes the application with a confirmation dialog.
- 🖱️ **User-Friendly GUI**
  - Built using **Java Swing** with responsive button interactions.

---

## 🖥️ How It Works

1. Run the program — a 3×3 Tic Tac Toe grid will appear.  
2. Player **X** starts first.  
3. Players take turns clicking on cells to place **X** or **O**.  
4. The game detects:
   - Wins for either player.
   - Draws (no winner after all cells are filled).  
5. Scores are automatically updated.  
6. Use the **RESET** button to start over or **EXIT** to close the app.

---

## ⚙️ Technologies Used

- **Java AWT & Swing** for GUI  
- **JFrame, JPanel, JButton, JLabel, JTextField** components  
- **ActionListener** for button interactions  
- **Color and Font** classes for styling  

---

## 🚀 How to Run the Project

1. Make sure **Java JDK 8 or higher** is installed.  
2. Copy the code into a file named `Tic_Tac_Toe.java`.  
3. Compile the code:
   ```bash
   javac Tic_Tac_Toe.java
   ```
4. Run the program:
   ```bash
   java Tic_Tac_Toe
   ```

---

## 🧠 Game Logic Summary

- Player X and O alternate turns.  
- Each button click updates the grid and checks for winning conditions:
  - Rows, Columns, and Diagonals are evaluated.
- If a player wins:
  - The winning cells are highlighted (`Cyan` for X, `Orange` for O`).
  - A pop-up message announces the winner.
- If no one wins after 9 moves → “Draw” message is shown.

---

## 📷 Screenshots

Below are screenshots of the game (click to enlarge):

![Tic Tac Toe - Main board](images/Image1.png)
![Tic Tac Toe - X wins](images/Image2.png)
![Tic Tac Toe - Scoreboard](images/Image3.png)

---

## 🧑‍💻 Author

**Mizanul Hoque**  
Department of Computer Science and Engineering  
International Islamic University Chittagong (IIUC)

---

