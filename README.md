# Python-Quiz-Game
A beginner-friendly Python command-line quiz game that asks technical acronym questions and tracks the user’s score.
# Python Quiz Game 🎮

A simple command-line quiz game written in Python.  
The game asks multiple technical questions and keeps track of the player’s score.

This project is great for beginners who want to practice:
- Python basics
- `input()` and `print()`
- Conditional statements
- String handling
- Git & GitHub

---

## 🚀 How to Run the Game

1. Make sure Python 3 is installed  
   Check with:
   ```bash
   python --version


print("Welcome to my quiz game :)")

playing = input("Do you want to play ? ")

if playing.lower() != "yes":
    quit()

print("Okay! Lets start")
score = 0

answer = input("What does CIM stand for? ")
if answer.lower() == "computer integrated machining":
    print("Answer is correct")
    score += 1
else:
    print("Wrong answer")

answer = input("What does FEA stand for? ")
if answer.lower() == "finite element analysis":
    print("Answer is correct")
    score += 1
else:
    print("Wrong answer")

answer = input("What does CPU stand for? ")
if answer.lower() == "central processing unit":
    print("Answer is correct")
    score += 1
else:
    print("Wrong answer")

answer = input("What does CAD stand for? ")
if answer.lower() == "computer aided design":
    print("Answer is correct")
    score += 1
else:
    print("Wrong answer")

answer = input("What does GPU stand for? ")
if answer.lower() == "graphics processing unit":
    print("Answer is correct")
    score += 1
else:
    print("Wrong answer")

print("You got " + str(score) + " questions correct!")
