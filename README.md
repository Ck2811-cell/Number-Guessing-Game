# 🎮 Number Guessing Game

## 📌 Project Description

The **Number Guessing Game** is a simple Java console application where the computer randomly selects a number between **1 and 100**. The player must guess the number with the help of hints such as **"Too High"** or **"Too Low"** until the correct number is guessed.

This project is ideal for beginners who want to learn the basics of Java programming, including loops, conditional statements, user input, and random number generation.

---

## ✨ Features

* 🎲 Random number generation (1–100)
* 👤 User-friendly console interface
* 💡 Hint system (Too High / Too Low)
* 🔢 Counts the number of attempts
* 🔄 Play multiple rounds
* ✅ Handles invalid input gracefully
* 🚪 Exit option

---

## 🛠 Technologies Used

* Java
* JDK 8 or later
* Console/Terminal

---

## 📂 Project Structure

```text
NumberGuessGame/
│
├── NumberGuessGame.java
└── README.md
```

---

## ▶️ How to Run

1. Install Java JDK (8 or above).
2. Save the source code as `NumberGuessGame.java`.
3. Open a terminal or command prompt.
4. Navigate to the project folder.
5. Compile the program:

```bash
javac NumberGuessGame.java
```

6. Run the program:

```bash
java NumberGuessGame
```

---

## 🎮 How to Play

1. The computer generates a random number between **1 and 100**.
2. Enter your guess.
3. The game will display:

   * **Too High!** if your guess is greater than the number.
   * **Too Low!** if your guess is less than the number.
4. Continue guessing until you find the correct number.
5. After winning, choose whether to play another round.

---

## 📸 Sample Output

```text
=================================
     NUMBER GUESSING GAME
=================================

I have selected a number between 1 and 100.
Try to guess it!

Enter your guess: 40
Too Low!

Enter your guess: 70
Too High!

Enter your guess: 55

Congratulations!
You guessed the correct number.
Attempts: 3

Do you want to play again? (Y/N): N

Thank You for Playing!
```

---

## 📚 Java Concepts Used

* Classes and Objects
* Methods
* Variables
* Loops (`while`, `do-while`)
* Conditional Statements (`if`, `else`)
* `Scanner` for user input
* `Random` for random number generation
* Input validation using `hasNextInt()`

---

## 🚀 Future Improvements

* Add difficulty levels (Easy, Medium, Hard)
* Set a maximum number of attempts
* Add a scoring system
* Display the best score
* Create a GUI version using Java Swing
* Add sound effects and animations

---

## 👨‍💻 Author

**Kalpesh Chaudhari**

---

## 📄 License

This project is created for educational and learning purposes. You are free to use, modify, and share it.
