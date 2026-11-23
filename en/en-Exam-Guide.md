# Exam Preparation Guide

Prepare for Bulgarian amateur radio exams with LZ Radio.

## About Bulgarian Ham Radio Exams

Bulgarian amateur radio licenses are issued in two classes by the Communications Regulation Commission (CRC). Each class requires passing a written exam covering regulations, operating procedures, and technical knowledge.

### Class 1 License

Class 1 provides full amateur radio privileges including all bands and modes. The exam covers:
- Radio regulations and operating procedures
- Technical principles and electronics
- Radio propagation and antennas
- Safety requirements

### Class 2 License

Class 2 provides limited privileges with frequency restrictions. The exam covers basic operating knowledge and regulations.

## Question Bank Information

The LZ Radio question banks are maintained in sync with the official Bulgarian amateur radio exam materials published by the Communications Regulation Commission (CRC).

**Current Question Bank:**
- **Last Updated:** August 11, 2025 (Syllabus: 11.08.2025)
- **Class 1:** 374 questions total
  - Section 1 (Electrical & Radio Engineering): 226 questions
  - Section 2 (Codes & Procedures): 92 questions
  - Section 3 (Regulatory Framework): 56 questions
- **Class 2:** 237 questions total
  - Section 1 (Electrical & Radio Engineering): 111 questions
  - Section 2 (Codes & Procedures): 53 questions
  - Section 3 (Regulatory Framework): 73 questions

### How the questions are produced

The questions are taken from the [official CRC PDFs](https://crc.bg/bg/rubriki/143/testove-za-provejdane-na-izpiti-za-pravosposobnost-na-radiolubiteli). The PDFs, the update check and the validation tools are public in the [lzradio_extractor](https://github.com/batinkov/lzradio_extractor) repository.

1. A nightly check detects when the CRC publishes new PDFs.
2. The questions are extracted from the PDFs with an AI model.
3. Each extracted file is validated automatically and checked by a person before it reaches LZ Radio.

**Note:** We update LZ Radio as soon as we can after the CRC publishes new PDFs. The CRC sometimes corrects its PDFs without changing the date on them, so the app may briefly differ from the newest PDF.

### Reporting a question error

If a question in LZ Radio doesn't match the official PDF, please [report it](https://github.com/batinkov/lzradio/issues/new?template=question_error.md) with the class, section and question number. You can also use `About` → `🐛 Report Bug` in the app.

**Note:** Reporting requires a free GitHub account.

## Getting to the Exam Section

**To access exam preparation:**
1. Click `Exam Prep` in the top navigation bar
2. You'll see the exam preparation home page with two class options

## Choosing Your License Class

The exam preparation home page shows two cards:
- **Class 1** - Full license with complete question count
- **Class 2** - Basic license with complete question count

**To select a class:**
- Click on either the `Class 1` or `Class 2` card
- You'll see the mode selection page for that class

## Exam Modes

After selecting a class, you can choose between two modes:

### Preparation Mode (📚)

Study specific sections at your own pace with immediate feedback.

**Configuration options:**
- **Question Order**: `Sequential` or `Random`
- **Categories**: Select which sections to practice (`Category 1`, `Category 2`, `Category 3`)

**To start practicing:**
1. Choose your question order preference
2. Select at least one category (checkboxes)
3. Click `Start Preparation`

### Simulated Exam Mode (📝)

Take a timed exam under real conditions.

**Exam format:**
- 60 random questions from all sections
- 40 minutes countdown
- Min 48 correct to pass

**To start a simulated exam:**
1. Click `Start Exam` from the mode selection card
2. Review the exam configuration and rules
3. Click `Start Exam` again to begin

## Preparation Mode Details

Preparation Mode provides immediate feedback to help you learn.

### Question Display

Each question shows:
- Question number and text
- Four possible answers (A, B, C, D)
- Progress indicator (e.g., "Question 5 of 30")

### Answering Questions

**In Preparation Mode:**
1. Click on your chosen answer
2. The correct answer appears immediately in **green**
3. Wrong answers appear in **red**
4. You can change your answer anytime

This immediate feedback helps you learn the correct answers as you practice.

### Navigation

**Moving between questions:**
- `Previous` button - Go to previous question (disabled on first question)
- `Next` button - Go to next question
- Progress bar shows completion percentage based on answered questions

**Question Navigator:**
- Click the `☰ Questions` button in the header to open the navigator
- Shows all question numbers in a grid
- Answered questions are marked
- Click any number to jump directly to that question
- Current question is highlighted
- Close by clicking the `×` button or selecting a question

### Returning to Mode Selection

Click the `← Back to Mode Selection` button in the header to return to the class mode selection page.

## Simulated Exam Mode Details

Simulated Exam mode replicates actual exam conditions.

### Exam Instructions Screen

Before starting, you'll see:
- **Exam Configuration**: 60 questions, 40 minutes duration, 48 correct answers required to pass
- **Exam Rules**: Important guidelines including:
  - Timer starts immediately and cannot be paused
  - You can navigate and change answers before submission
  - Exam auto-submits when time expires
  - Cannot change answers after submission

The timer starts immediately when you click `Start Exam` on this screen.

### Timer

The countdown timer displays in the header:
- Starts at 40:00 (40 minutes)
- Counts down to 0:00
- Changes appearance as time runs low (visual warnings)
- Exam auto-submits when time expires

**Important:** Once started, leaving the page will forfeit your exam.

### During the Exam

While taking the exam:
- Select one answer (A, B, C, D) for each question
- Use `Previous` and `Next` buttons to navigate between questions
- Click `☰ Questions` to open the navigator and jump to specific questions
- Progress bar shows how many questions you've answered
- **No feedback is provided** - you won't know if answers are correct until after submission

### Submitting the Exam

**To submit:**
1. Click the `Submit Exam` button
2. A confirmation modal appears showing:
   - Number of answered questions
   - Warning if you have unanswered questions
3. Click `Yes, Submit Exam` to submit or `Cancel` to continue

**Note:** You cannot change answers after submission.

If time expires before you submit, the exam auto-submits automatically.

### Exam Results

After submission, the results screen displays:
- **PASSED** or **FAILED** status with visual indicator (✓ or ✗)
- Correct Answers: Your score out of 60
- Wrong Answers: Number of incorrect answers
- Unanswered: Number of questions left blank (if any)
- Completion Time: How long you took
- Required to Pass: 48 correct (shown for reference)

Pass status is shown in **green** border, fail status in **red** border.

### Review Mode

After seeing your results, you can review all questions:

**To review your exam:**
- Click `Review Answers` button

In review mode:
- Your selected answers are shown
- Correct answers highlighted in **green**
- Incorrect answers highlighted in **red**
- Navigate through all questions to see what you missed
- Use `Previous` and `Next` buttons or the question navigator

**After reviewing:**
- Click `Try Again` to take another simulated exam
- Click `Exit Exam` to return to the mode selection page

## Question Navigator

The question navigator provides quick access to any question in both modes.

**To open:**
- Click the `☰ Questions` button in the header

**Navigator features:**
- Grid display of all question numbers
- Answered questions are visually marked
- Current question is highlighted
- Click any number to jump directly to that question
- Close by clicking the `×` button or clicking a question number

## Tips for Success

**Practice effectively:**
- Start with `Sequential` order, then switch to `Random` to test your knowledge
- Practice all categories, focus on weak areas
- Understand concepts, don't just memorize answers

**Simulated exams:**
- Budget 40 seconds per question (60 questions in 40 minutes)
- Use the question navigator to track unanswered questions
- Take multiple exams until you consistently pass

---
📝 Updated: 2026-11-23
