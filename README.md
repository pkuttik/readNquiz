# Read N Quiz

Short, kid-friendly reading quizzes to take after finishing a book. Pick a book, choose how many questions to answer, and get a score at the end.

Everything is plain HTML, CSS and JavaScript. There is no build step, no server and no dependencies.

## Features

- **Pick your length:** answer 5, 10 or all the questions in a quiz.
- **Read aloud:** a 🔊 button reads each question and its answers out loud, using the browser's speech feature.
- **Instant feedback:** each answer is marked right (✓) or wrong (✗), with the correct answer shown.
- **Retry missed questions:** after the score screen, try only the questions you got wrong.
- **Share:** share a quiz link from the home page, or share your score at the end.
- **Search:** filter books on the home page by title or book number.
- **Light and dark mode:** follows the device setting.
- **Big question pool:** each book has 25 questions. A quiz draws from the pool, about 60% easy and 40% tricky.
- **Fresh retakes:** the browser remembers which questions you just saw and draws new ones first, so a retake is mostly different questions.
- **Mixed up every time:** questions and answer choices are shuffled.

## Books

Magic Tree House series, grouped by reading level:

| Level | Books |
|---|---|
| 2 | #1–#6, #8–#16 |
| 3 | #7 Sunset of the Sabertooth |

## Use it

Open `index.html` in any modern browser. To share with others, host the folder on any static site host, such as GitHub Pages (Settings → Pages → deploy from the `main` branch).

## Project layout

```
index.html        Home page: book list, search and share buttons
level-2/          Quizzes for level 2 books, one HTML file per book
level-3/          Quizzes for level 3 books
```

Each quiz is a single self-contained HTML file.

## Add a new quiz

1. Copy an existing quiz file into the folder for its level, for example `level-2/new-book-title.html`.
2. Update the `<title>`, the `<h1>` and the subtitle line.
3. Replace the `Q` list with the new questions, one per line, correct answer first. Add `"tricky"` as a fifth item for harder questions (inference, vocabulary, story order):

   ```js
   ["Question text?", "Correct answer", "Wrong answer", "Wrong answer"],
   ["Harder question?", "Correct answer", "Wrong answer", "Wrong answer", "tricky"],
   ```

   Aim for about 25 questions, roughly 14 easy and 11 tricky. When adding to an existing quiz, only add questions at the end: shared result links refer to questions by position.
4. Add one line to the `quizzes` list in `index.html`:

   ```js
   [2,"Magic Tree House #17: Book Title","level-2/new-book-title.html"],
   ```

   The home page sorts and groups books automatically.
