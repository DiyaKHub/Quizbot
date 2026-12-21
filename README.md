# Quizbot 

## Project Overview

Quizbot is an interactive quiz generator developed in Python that allows users to create personalized quizzes using their own questions and answers.

The program randomly selects questions from a user-created question bank, evaluates responses, and tracks scores throughout the quiz.

This updated version introduces a question-tracking system designed to prevent repeated questions and a review feature that allows users to revisit their complete question-and-answer set.

The project explores how programming concepts such as randomization, list manipulation, functions, and conditional logic can be applied to interactive learning and self-assessment.

## Features

1. **Custom Question Creation:** Allows users to create personalized question-and-answer sets.
2. **Adjustable Quiz Length:** Users can specify the number of questions included in their quiz.
3. **Randomized Question Selection:** Uses randomization to select questions from the question bank.
4. **Automated Answer Checking:** Compares user responses with stored answers.
5. **Score Tracking:** Awards points for correct answers and displays the final score.
6. **Immediate Feedback:** Displays whether each response is correct or incorrect.
7. **Question Tracking:** Removes previously asked questions from the active question bank to prevent repetition.
8. **Question Bank Restoration:** Restores completed questions and answers after the quiz.
9. **Question Review:** Provides an option to display the complete question-and-answer set.
10. **Replay Option:** Allows users to create and complete another quiz.

## How It Works

### 1. Question Bank Creation

The user specifies how many questions they want to create.

The program collects each question and its corresponding answer, storing them in separate Python lists.

### 2. Quiz Customization

The user chooses the number of questions they want to answer during the quiz.

### 3. Randomized Question Selection

The program uses Python's `random.randint()` function to select questions randomly.

### 4. Automated Answer Evaluation

After each question, the user enters a response.

The program compares the response against the stored answer and determines whether it is correct.

### 5. Score Tracking

Each correct answer earns one point.

The program displays updated scores throughout the quiz and presents the final score at the end.

### 6. Question Tracking

After a question is answered, the program removes it from the active question bank and stores it in a separate completed-question list.

This feature is intended to prevent the same question from appearing multiple times during a quiz.

### 7. Question Bank Restoration

After the quiz ends, the completed questions and answers are added back to the original lists.

### 8. Question Review

Users can choose to display their complete question-and-answer set after completing the quiz.

### 9. Replay Option

The program allows users to create and complete another quiz without manually restarting the application.

## Technical Concepts Demonstrated

1. Lists
2. Randomization
3. For Loops
4. Conditional Statements
5. Functions
6. List Manipulation (`append()`, `extend()`, and `del`)
7. Score Tracking
8. String Manipulation (`lower()`)
9. Timing Functions
10. User Input

## Technologies Used

- Python 3
- Python Standard Library (`random`, `time`)
- Command-Line Interface

