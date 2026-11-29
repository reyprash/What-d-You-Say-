# What'd Ya Say?

A multilingual idiom trivia game where players guess the meanings of expressions from six different languages.

## The Problem

Idioms are an important part of everyday language, but their meanings are often difficult to understand from a literal translation. Many language learners struggle to recognize the cultural context and intended meaning behind these expressions.

**What'd Ya Say?** aims to make learning idioms more engaging through an interactive trivia game. Players encounter expressions from different languages, choose what they think each expression means, and receive explanations that help them understand the language and its cultural context.

## How It Works

What'd Ya Say? is a browser-based trivia game with a JavaScript frontend and a Python Flask backend. Questions and language information are stored in a JSON file.

Players can choose between two game modes:

- **Regular Game:** Select a language and difficulty level, then answer three multiple-choice questions.
- **Daily Challenge:** Play ten questions selected by the backend using the current date as a seed. This keeps the challenge consistent for everyone playing on the same date.

The frontend requests available languages and questions from the Flask API. When a player submits an answer, the backend validates it and returns whether it is correct, the correct answer, and an explanation. The frontend displays the feedback, updates the score, and continues until the game is complete.

At the end of a game, players see their final score and accuracy and can review the questions they answered incorrectly.

### System Flowchart

The diagram attached labeled "WhatdyasayFlowchart.png illustrates the application's frontend, backend, data storage, and gameplay flow.

## Features

- **Six Languages:** Spanish, French, German, Italian, Japanese, and Portuguese.
- **Regular Game:** Choose a language and play a three-question game.
- **Difficulty Levels:** Easy, Medium, and Hard.
- **Multiple-Choice Questions:** Four possible answers for each idiom.
- **Daily Challenge:** Ten date-seeded questions across different languages and difficulty levels.
- **Answer Validation:** The Flask backend checks submitted answers.
- **Explanations:** Learn the actual meaning and context of each idiom.
- **Scoring and Accuracy:** View your performance throughout the game and at the end.
- **Incorrect Answer Review:** Review questions answered incorrectly after completing a game.
- **Sound Effects:** Audio feedback for correct and incorrect answers, with a sound toggle.
- **Language Flags:** Visual flags to help identify the available languages.

## Tech Stack

| Component | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python 3, Flask |
| Libraries | Flask-CORS |
| Frontend Requests | JavaScript Fetch API |
| Data Storage | JSON (`data/questions.json`) |
| Local Development | Python HTTP server, Flask development server |
| Version Control | Git and GitHub |

## Installation and Setup

Follow these instructions to clone and run the project locally.

### 1. Clone the repository

Open a terminal and run:

```bash
git clone https://github.com/reyprash/What-d-You-Say-.git
cd What-d-You-Say-
```

### 2. Create a virtual environment

```bash
python3 -m venv venv
```

Activate it:

**macOS / Linux:**
```bash
source venv/bin/activate
```

**Windows:**
```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the Flask backend

In the first terminal, from the project directory, run:

```bash
python3 backend/app.py
```

The backend will run at:

`http://127.0.0.1:5000`

Keep this terminal open.

### 5. Start the frontend

Open a second terminal, navigate to the project directory, and activate the virtual environment if necessary.

Run:

```bash
python3 -m http.server 8001 --directory frontend
```

The frontend will run at:

`http://127.0.0.1:8001`

Keep this terminal open as well.

### 6. Open the game

Open the following address in your browser:

`http://127.0.0.1:8001`

You can now play either game mode.

To stop the application, press `Control + C` in each terminal.

## Example Gameplay

The following illustrates a typical Regular Game session.

**1. Select a game mode**

The player selects Regular Game from the main menu.

**2. Choose game settings**

The player selects Spanish as the language and Easy as the difficulty.

**3. Answer a question**

The game displays an idiom, its literal translation, and four possible meanings.

Example input:

```text
Selected language: Spanish
Difficulty: Easy
Selected answer: Option B
```

**4. Receive feedback**

The frontend sends the selected answer to the Flask API. The backend checks the answer and returns the result.

Example output:

```text
Correct: True
Correct answer: Option B
Explanation: An explanation of the idiom's actual meaning.
```

The frontend displays the feedback and updates the player's score.

**5. View final results**

After answering all three questions, the player sees their final score and accuracy and can review any incorrectly answered questions.

## Project Structure

```text
What-d-You-Say-/
├── backend/
│   └── app.py
├── data/
│   └── questions.json
├── docs/
│   └── system-flowchart.png
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── requirements.txt
└── README.md
```

## Roadmap

### Completed

- [x] Build the Flask backend and frontend.
- [x] Create a JSON question database.
- [x] Add six supported languages.
- [x] Implement multiple-choice questions.
- [x] Add three difficulty levels.
- [x] Implement Regular Game mode.
- [x] Implement the date-seeded Daily Challenge.
- [x] Add backend answer validation.
- [x] Display answer feedback and explanations.
- [x] Implement scoring and final results.
- [x] **Add incorrect-answer review. – This was the "scheduled" change that I had time to make**
- [x] Add sound effects and a sound toggle.
- [x] Add language flags.
- [x] Test the application locally.

### Future Improvements

- [ ] Add user accounts and player profiles.
- [ ] Implement a global leaderboard.
- [ ] Add daily streak tracking.
- [ ] Expand the question database with more languages, dialects, and slang.
- [ ] Explore AI-generated questions and explanations.

## Demo

[![Video Walkthrough: ](https://youtu.be/SXq8ofYN0aU)](https://youtu.be/SXq8ofYN0aU)
