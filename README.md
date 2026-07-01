# Hangman game
#create a text based hangman game where where the player guesses a word one letter at a time. simplified scope:Use a small list of 5 predefined words (no need to use a file or API). ● Limit incorrect guesses to 6. ● Basic console input/output — no graphics or audio. Key Concepts Used: random, while loop, if-else, strings, lists
import random

# List of predefined words
words = ["python", "computer", "program", "hangman", "keyboard"]

# Randomly choose a word
word = random.choice(words)

# Create a list of underscores
guessed_word = ["_"] * len(word)

# Store guessed letters
guessed_letters = []

# Number of incorrect guesses allowed
attempts = 6

print("===== Welcome to Hangman =====")
print("Guess the word one letter at a time!")

# Game loop
while attempts > 0 and "_" in guessed_word:
    print("\nWord:", " ".join(guessed_word))
    print("Guessed Letters:", guessed_letters)
    print("Remaining Incorrect Guesses:", attempts)

    # Get user input
    guess = input("Enter a letter: ").lower()

    # Validate input
    if len(guess) != 1 or not guess.isalpha():
        print("Please enter only one alphabet letter.")
        continue

    # Check if already guessed
    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    # Check if guess is correct
    if guess in word:
        print("Correct!")

        # Reveal all matching letters
        for i in range(len(word)):
            if word[i] == guess:
                guessed_word[i] = guess
    else:
        print("Wrong guess!")
        attempts -= 1

# Game result
if "_" not in guessed_word:
    print("\nCongratulations! You guessed the word:", word)
else:
    print("\nGame Over!")
    print("The correct word was:", word) 
    
    ===== Welcome to Hangman =====
Guess the word one letter at a time!

Word: _ _ _ _ _ _
Guessed Letters: []
Remaining Incorrect Guesses: 6

Enter a letter: p
Correct!

Word: p _ _ _ _ _
Guessed Letters: ['p']
Remaining Incorrect Guesses: 6

Enter a letter: x
Wrong guess!

Remaining Incorrect Guesses: 5
