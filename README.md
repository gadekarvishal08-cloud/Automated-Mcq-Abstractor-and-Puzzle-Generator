# Automated-Mcq-Abstractor-and-Puzzle-Generator
A fully interactive MCQ Generator, Word Search, and Crossword Puzzle Builder with Admin, Mentor, and Student dashboards, built using HTML, TailwindCSS, JavaScript, PDF.js, and Gemini API.  This system allows mentors to upload notes/PDFs, automatically generate quizzes and puzzles, schedule quizzes for students, and enables students to take quiz.
🚀 Features
🔐 Authentication (Demo-Based)

-Sign in as Admin, Mentor, or Student

-Demo credentials provided

-Role-based dashboards and permissions

🧑‍🏫 Mentor Features

✔ Upload PDF / Notes
✔ Extract text using PDF.js
✔ Generate:

MCQs using GEMINI API

Word Search puzzles

Crossword puzzles
✔ Custom puzzle configurations
✔ Preview MCQs
✔ Export puzzles & quizzes as printable PDFs
✔ Schedule quizzes for specific students

🎓 Student Features

✔ View all assigned quizzes
✔ Take quizzes inside modal UI
✔ Automatic score calculation
✔ View completed quizzes history

🛠 Admin Features

✔ View all users
✔ Toggle signup permissions
✔ View all pending quizzes
✔ View system-wide results

🧩 Puzzle Types Included
1️⃣ MCQ Quiz

-Auto-generated using Gemini API

-3 options per MCQ

-Auto evaluation

-Answer key included in downloadable PDF

2️⃣ Word Search

-15×15 grid

-Auto-placement of words

-Highlight & detect selected words

3️⃣ Crossword Puzzle

-AI-generated clues

-Auto-placed grid

-Numbered clue reference panel

📦 Tech Stack
Category	                 Technology
Frontend	                 HTML, TailwindCSS
Scripting	                 Vanilla JavaScript
AI Generation              Google Gemini API
PDF Processing	           PDF.js, html2canvas, jsPDF
Storage	                   In-memory JS arrays (no backend)
UI/UX	                     Responsive, Modal-based design
