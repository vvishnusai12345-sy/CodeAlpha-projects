import random

WORDS = ["python", "hangman", "computer", "programming", "keyboard"]

HANGMAN_PICS = [
    """
     +---+
     |   |
         |
         |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
         |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
     |   |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|   |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
         |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
    /    |
         |
    =========
    """,
    """
     +---+
     |   |
     O   |
    /|\\  |
    / \\  |
         |
    =========
    """,
]


def play_hangman():
    word = random.choice(WORDS)
    guessed_letters = set()
    wrong_letters = set()
    max_mistakes = len(HANGMAN_PICS) - 1

    print("Welcome to Hangman!")

    while True:
        print(HANGMAN_PICS[len(wrong_letters)])

        display = " ".join(
            letter if letter in guessed_letters else "_"
            for letter in word
        )
        print("Word:", display)
        print("Wrong guesses:", " ".join(sorted(wrong_letters)) or "None")

        if all(letter in guessed_letters for letter in word):
            print("You win! The word was:", word)
            break

        if len(wrong_letters) >= max_mistakes:
            print("You lose! The word was:", word)
            break

        guess = input("Guess a letter: ").lower().strip()

        if len(guess) != 1 or not guess.isalpha():
            print("Please enter one letter.\n")
            continue

        if guess in guessed_letters or guess in wrong_letters:
            print("You already guessed that letter.\n")
            continue

        if guess in word:
            guessed_letters.add(guess)
            print("Correct!\n")
        else:
            wrong_letters.add(guess)
            print("Incorrect!\n")


if __name__ == "__main__":
    play_hangman()
