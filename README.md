# What'd Ya Say?

## Project Goal

What'd Ya Say? is a multilingual idiom trivia game. Players test their knowledge by guessing the real meanings of phrases from different languages. Each question presents an idiom, its literal translation, and four possible meanings. Players receive feedback and explanations after answering.

## Features

- **Six Languages:** Spanish, French, German, Italian, Japanese, and Portuguese.
- **Regular Game:** Choose a language and play a three-question game.
- **Difficulty Levels:** Choose Easy, Medium, or Hard.
- **Multiple-Choice Questions:** Four possible answers for each idiom.
- **Answer Validation:** Answers are checked by the Flask backend.
- **Scoring:** Earn one point for each correct answer.
- **Explanations:** Learn the actual meaning and context of each idiom.
- **Final Results:** View your score and accuracy after completing a game.
- **Daily Challenge:** Play ten questions drawn from multiple languages and difficulty levels. The challenge is consistent for a given date.

## Tech Stack

**Frontend:**
- HTML5
- CSS3
- JavaScript
- Fetch API

**Backend:**
- Python 3
- Flask
- Flask-CORS

**Data Storage:**
- JSON

## Project Structure

```text
What-d-You-Say-/
├── backend/
│   └── app.py
├── data/
│   └── questions.json
├── frontend/
│   ├── index.html
│   ├── script.js
│   └── style.css
├── requirements.txt
└── README.md
```

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/reyprash/What-d-You-Say-.git
cd What-d-You-Say-
```

### 2. Create and activate a virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

## Running the Application

The application requires two local servers running simultaneously.

### 1. Start the Flask backend

In the first terminal, from the project directory, run:

```bash
python3 backend/app.py
```

The backend runs at `http://127.0.0.1:5000`.

Keep this terminal open while playing.

### 2. Start the frontend

Open a second terminal, navigate to the project directory, and run:

```bash
python3 -m http.server 8001 --directory frontend
```

The frontend runs at `http://127.0.0.1:8001`.

Keep this terminal open as well.

### 3. Play the game

Open `http://127.0.0.1:8001` in your browser.

You can now choose Regular Game or Daily Challenge.

To stop either server, press `Control + C` in its terminal.

## Future Plans

- User accounts and profiles
- Global leaderboard
- Streak tracking
- Expanded language collection, including dialects and slang
- AI-generated questions and explanations
