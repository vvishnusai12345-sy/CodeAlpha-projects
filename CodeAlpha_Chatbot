import random
import re
from datetime import datetime


def get_response(message):
    text = message.lower().strip()

    if not text:
        return "Please type something."

    # Recognize a name, such as "my name is Alex" or "I'm Alex"
    name_match = re.search(
        r"\b(?:my name is|i am|i'm)\s+([a-z]+)",
        text
    )
    if name_match:
        name = name_match.group(1).capitalize()
        return f"Nice to meet you, {name}!"

    # Return the current time or date
    if re.search(r"\b(time|clock)\b", text):
        return "The current time is " + datetime.now().strftime("%I:%M %p") + "."

    if re.search(r"\b(date|today)\b", text):
        return "Today's date is " + datetime.now().strftime("%B %d, %Y") + "."

    # Match common phrases to preset replies
    rules = [
        (r"\b(hi|hello|hey)\b", [
            "Hello! How can I help you?",
            "Hi there!",
            "Hey! What would you like to talk about?",
        ]),
        (r"\bhow are you\b", [
            "I'm doing well, thanks for asking!",
            "I'm just a program, but I'm ready to chat.",
        ]),
        (r"\b(help|what can you do)\b", [
            "You can greet me, tell me your name, or ask for the time or date."
        ]),
        (r"\b(thank you|thanks)\b", [
            "You're welcome!",
            "Happy to help!",
        ]),
        (r"\b(bye|goodbye)\b", [
            "Goodbye!",
            "See you later!",
        ]),
    ]

    for pattern, replies in rules:
        if re.search(pattern, text):
            return random.choice(replies)

    return "I don't know how to respond to that yet."


def main():
    print("Chatbot: Hello! Type 'quit' to end the chat.")

    while True:
        message = input("You: ").strip()

        if message.lower() == "quit":
            print("Chatbot: Goodbye!")
            break

        print("Chatbot:", get_response(message))


if __name__ == "__main__":
    main()


