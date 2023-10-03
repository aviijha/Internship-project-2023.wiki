Welcome to the Internship-project-2023 wiki!

Below is a wiki document that provides detailed information and explanations for the three games: "Guess The Number," "Guess The Word," and "Hangman."

# Java Text-Based Games 

Welcome to the Java Text-Based Games Wiki! Here, we'll explore three exciting text-based games written in Java. Each game offers a unique challenge and an excellent opportunity to learn and have fun with programming. Let's dive right in!

## Table of Contents

1. [Guess The Number](#guess-the-number)
2. [Guess The Word](#guess-the-word)
3. [Hangman Game](#hangman-game)

## Guess The Number

### Overview

**Guess The Number** is a classic number-guessing game. The program generates a random number between 1 and 50, and the player has to guess it correctly within 5 attempts.

### How to Play

1. Enter a number between 1 and 50.
2. After each guess, the program provides feedback, indicating whether the guess is too high or too low.
3. If the player guesses the correct number, they win!
4. If all 5 attempts are used without guessing correctly, the game ends, and the correct number is revealed.

### Code Structure

- `Random` class is used to generate a random number.
- A `Scanner` is employed to handle user input.
- A loop structure (usually `while`) is used to manage attempts and provide feedback.
- Conditional statements (`if-else`) compare the guess to the random number.
- The game concludes with a message revealing the correct number if the player runs out of attempts.

## Guess The Word

### Overview

**Guess The Word** is a word-guessing game where the player tries to guess a hidden word, one letter at a time. The game selects a random word from a predefined list.

### How to Play

1. Guess the word by entering one letter at a time.
2. The player has a limited number of incorrect guesses.
3. The program displays the player's progress, revealing correct letters.
4. If the player guesses the word before exceeding the incorrect guess limit, they win.
5. If the incorrect guess limit is reached, the game ends.

### Code Structure

- A predefined list of words is used for selection.
- User input is handled with a `Scanner`.
- A loop structure keeps the game running until a win or loss.
- Progress tracking and feedback are provided within the game loop.
- The game concludes with a message indicating victory or defeat.

## Hangman Game

### Overview

**Hangman Game** is a word-guessing game with a hangman twist. The program selects a random word, and the player must guess it before the hangman meets his fate.

### How to Play

1. Guess the word one letter at a time.
2. The player has a limited number of incorrect guesses (usually 6).
3. The program displays the player's progress, showing where correct letters fit.
4. If the player guesses the word before reaching the maximum incorrect guess count, they win.
5. If the maximum incorrect guess count is reached, the game ends.

### Code Structure

- A predefined list of words is used for word selection.
- User input is managed using a `Scanner`.
- A loop structure is employed to handle turns and provide feedback.
- Progress tracking, incorrect guess count, and hangman visual representation are managed within the game loop.
- The game concludes with a message indicating victory or loss.

## Conclusion

These text-based games serve as excellent learning tools for Java programming. They introduce fundamental concepts like random number generation, user input handling, loop structures, and conditional statements. Feel free to explore, modify, and enhance these games to suit your preferences and learning goals. Happy gaming and coding!