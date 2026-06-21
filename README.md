Rule-Based Chatbot

A simple chatbot that responds to predefined user inputs using if-else logic, running in a continuous loop until the user exits.

Requirements:

Python 3.8+ (no external libraries needed)

Features:

Handles greetings (hi, hello, hey)
Answers simple questions (its name, how it’s doing)
Exits on command (bye, exit, quit, goodbye)
Runs in a continuous loop, keeping the conversation going until you leave

Concepts Demonstrated:

Control flow, decision-making logic, basic AI concepts

How to Run:

python simple_chatbot.py

Example Interaction:

Chatbot: Hello! I'm a simple chatbot. Type 'bye' to exit.
You: hi
Chatbot: Hi there! How can I help you today?
You: what is your name
Chatbot: I'm Chatty, a simple rule-based chatbot.
You: bye
Chatbot: Goodbye! Have a great day.

How It Works:

The chatbot checks the user’s input against a list of known phrases using if-elif-else statements. If the input matches a known greeting, question, or exit command, it replies accordingly. Anything it doesn’t recognize gets a fallback response asking the user to rephrase.
