# QuizTime – Study Made Easy

A modern, interactive Quiz Application built with **HTML, CSS, and JavaScript**.

![Quiz App Preview](screenshot.png)

## Features

- ✅ Multiple-choice questions
- ✅ Randomized question order
- ✅ Shuffled answer options (prevents memorization)
- ✅ Real-time score tracking
- ✅ Instant feedback (correct/incorrect)
- ✅ Progress indicator
- ✅ Performance summary with encouraging messages
- ✅ Fully responsive design
- ✅ Easy to customize questions via JSON

## Demo

Live Demo: [QuizTime](https://quiz-app-alpha-pied.vercel.app/)

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript (ES6+)
- JSON for quiz data

## How to Use

1. Clone the repository:
   ```bash
   git clone https://github.com/Mmolokii/Quiz-App.git
   ```
2. Open `index.html` in your browser (recommended: use Live Server extension in VS Code).

Example structure:

```json
{
  "question": "Your question here?",
  "answers": [
    { "text": "Option 1", "correct": false },
    { "text": "Option 2", "correct": true },
    ...
  ]
}
```

## Project Structure

```text
quiz-app/
├── index.html
├── style.css
├── script.js
├── questions.json
└── README.md
```
