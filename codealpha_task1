# codealpha_task1
import random

words = ["apple", "table", "chair", "snake", "pizza"]
secret_word = random.choice(words)

guessed_letters = []
correct_letters = ['_'] * len(secret_word)
max_attempts = 6
wrong_guesses = 0

print(" Welcome to Hangman ")

while wrong_guesses < max_attempts and '_' in correct_letters:
    print("\nWord:", ' '.join(correct_letters))
    print(f"Guessed letters: {', '.join(guessed_letters)}")
    guess = input("Guess a letter: ").lower()

    if len(guess) != 1 or not guess.isalpha():
        print("Please enter a single alphabet letter.")
        continue

    if guess in guessed_letters:
        print("You already guessed that letter.")
        continue

    guessed_letters.append(guess)

    if guess in secret_word:
        print("Correct!")
        for i in range(len(secret_word)):
            if secret_word[i] == guess:
                correct_letters[i] = guess
    else:
        wrong_guesses += 1
        print(f"Incorrect! {max_attempts - wrong_guesses} guesses remaining.")

if '_' not in correct_letters:
    print("\n Congratulations! You guessed the word:", secret_word)
else:
    print("\n💀 Game Over! The word was:", secret_word)
