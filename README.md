1. Introduction:
     1. Hangman Game is a word-guessing game developed using Python programming.
     2. In this game, a secret word is selected, and the player must guess it one letter at a time.
     3. The main purpose is to create an interactive and entertaining game using basic Python concepts.
        
2. Project Objective:
     1. The main objective is to develop a simple and user-friendly word-guessing game.
     2. It helps players improve their vocabulary, logical thinking and problem-solving abilities.
     3. It also provides practical knowledge of Python programming.
        
3. Word Selection Using Random Module:
     1. The program uses the Python random module to select a word randomly.
     2. A list of words is created, and one word is selected using random.choice().
     3. The selected word is kept hidden from the player until it is correctly guessed.
        
4. Displaying the Hidden Word:
     1. At the beginning, the selected word is displayed as blank spaces or underscores.
     2. The player cannot see the complete word.
     3. Whenever a correct letter is entered, the program reveals that letter in its correct position.
        
5. Getting User Input:
     1. The input() function is used to receive letters from the player.
     2. The player enters one letter at a time to guess the hidden word.
     3. The program checks the entered letter and processes the result.
        
6. Checking Correct and Incorrect Guesses:
     1. The program compares the entered letter with the selected word.
     2. If the letter is present, the correct position is displayed.
     3. If the letter is not present, the program counts it as an incorrect guess.    
     4. This process helps the player identify the hidden word.
        
7. Managing Attempts:
     1. The game provides a maximum of 6 incorrect attempts.
     2. The number of remaining attempts decreases whenever the player enters a wrong letter.
     3. This creates a challenge and encourages the player to guess carefully.
        
8. Using Loops and Conditional Statements:
     1. A while loop is used to repeat the guessing process until the game ends.
     2. if-else statements are used to check whether the entered letter is correct or incorrect.
     3. These programming concepts control the flow and execution of the game.
        
9. Winning and Losing Conditions:
     1. The player wins when all the letters in the hidden word are guessed correctly.
     2. The player loses when the maximum number of incorrect attempts is reached.
     3. Finally, the program displays the result and reveals the correct word if the player loses.
        
10. Conclusion:
     1. The Hangman Game is a useful beginner-level Python project.
     2. It demonstrates the practical implementation of random selection, lists, strings, loops, conditional statements and user input.
     3. Through this project, beginners can improve their coding knowledge, logical thinking and problem-solving skills.
     4. It provides a foundation for developing more advanced Python applications.
