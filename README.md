# 📚 Flashcard Quiz App Using Python and Tkinter

## 📌 Project Overview

The **Flashcard Quiz App** is a Python-based desktop application developed using the Tkinter GUI library. It is designed to help students improve their learning and memorization through interactive digital flashcards.

Each flashcard contains a question and its corresponding answer. Users can view questions, reveal answers, and navigate between different flashcards using a simple graphical interface.

The application also provides flashcard management functionality, allowing users to add new cards, edit existing cards, and delete unwanted cards.

This project demonstrates the practical application of Python programming concepts, including lists, dictionaries, functions, event-driven programming, and Graphical User Interface (GUI) development.

The project was developed as part of the **Code Alpha Internship Program**.

---

## 🎯 Project Objectives

The main objectives of this project are:

- To develop an interactive flashcard application using Python.
- To understand GUI development using Tkinter.
- To create a simple digital learning and revision tool.
- To implement Add, Edit, and Delete operations.
- To practice event-driven programming.
- To understand how Python data structures can manage dynamic information.
- To develop an application that supports self-learning and exam preparation.

---

## ✨ Key Features

### 1. Interactive Flashcards
- Display questions on the application window.
- Reveal answers using the Show Answer button.
- Review learning material one card at a time.

### 2. Next and Previous Navigation
- Move to the next flashcard.
- Return to the previous flashcard.
- Navigate continuously through available cards.

### 3. Add New Flashcards
- Enter a custom question.
- Enter the corresponding answer.
- Add new flashcards to the application.
- Display a confirmation message after successful addition.

### 4. Edit Existing Flashcards
- Modify the currently selected question.
- Update its corresponding answer.
- Refresh the displayed question after editing.

### 5. Delete Flashcards
- Remove unwanted flashcards.
- Automatically update the current card selection.
- Refresh the interface after deletion.

### 6. Simple Graphical Interface
- User-friendly desktop interface.
- Clearly labelled buttons and input fields.
- Organized layout for easy navigation.
- Beginner-friendly design.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python 3 | Main programming language |
| Tkinter | Graphical User Interface development |
| tkinter.messagebox | Displaying alerts and confirmation messages |
| Lists | Storing multiple flashcards |
| Dictionaries | Maintaining question-answer pairs |
| Functions | Implementing application operations |
| Event Handling | Managing button interactions |

---

## 🧠 Concepts Implemented

### 1. Python Data Structures

The application uses a list of dictionaries to store flashcards.

Each dictionary contains:
- Question
- Answer

Example:

```python
flashcards = [
    {"question": "What is the capital of India?",
     "answer": "New Delhi"},

    {"question": "2 + 2 = ?",
     "answer": "4"}
]
```

### 2. Functions

Different functions are used to perform specific operations:

- `show_question()` – Displays the current question.
- `show_answer()` – Reveals the corresponding answer.
- `next_card()` – Navigates to the next flashcard.
- `previous_card()` – Navigates to the previous flashcard.
- `add_card()` – Adds a new flashcard.
- `edit_card()` – Updates the current flashcard.
- `delete_card()` – Deletes the current flashcard.

### 3. GUI Development Using Tkinter

Tkinter provides the graphical interface through:

- Labels
- Buttons
- Entry fields
- Frames
- Message boxes

### 4. Event-Driven Programming

The application responds to user actions such as button clicks and text input.

### 5. List and Dictionary Operations

Python lists and dictionaries are used to organize, access, modify, and remove flashcard information.

---

## ⚙️ How the Application Works

The application follows a simple workflow:

1. The program starts and displays the main window.
2. The first available flashcard question is displayed.
3. The user clicks Show Answer to reveal the answer.
4. The user navigates using Next and Previous buttons.
5. New flashcards can be created using the Question and Answer fields.
6. Existing flashcards can be edited or deleted.
7. The interface updates according to the selected operation.

---

## 📂 Project Structure

```text
CODE-ALPHA-INTERNSHIP-/
│
├── flashcard_quiz.py
│
├── OUTPUT
│
├── PROJECT DISCRIPTION
│
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `flashcard_quiz.py` | Main Python application containing GUI and flashcard operations |
| `OUTPUT` | Text-based representation of the application output |
| `PROJECT DISCRIPTION` | Project description and functionality |
| `README.md` | Project documentation |

---

## 💻 Installation and Execution

### Prerequisites

Make sure Python 3 is installed on your computer.

Tkinter is generally included with standard Python installations. On some Linux distributions, it may need to be installed separately.

### Step 1: Clone the Repository

```bash
git clone https://github.com/btech1517725-wq/CODE-ALPHA-INTERNSHIP-.git
```

### Step 2: Navigate to the Project Directory

```bash
cd CODE-ALPHA-INTERNSHIP-
```

### Step 3: Run the Application

```bash
python flashcard_quiz.py
```

On some systems:

```bash
python3 flashcard_quiz.py
```

The Flashcard Quiz App window will open.

---

## 🖥️ Application Interface

The application provides the following interface components:

| Component | Function |
|---|---|
| Question Label | Displays the current question |
| Answer Label | Displays the answer |
| Show Answer | Reveals the answer |
| Previous | Displays the previous flashcard |
| Next | Displays the next flashcard |
| Question Entry | Accepts a new or edited question |
| Answer Entry | Accepts a new or edited answer |
| Add | Creates a new flashcard |
| Edit | Updates the current flashcard |
| Delete | Removes the current flashcard |

---

## 📚 Learning Outcomes

Through this project, I gained practical experience in:

- Python programming.
- GUI development using Tkinter.
- Lists and dictionaries.
- Functions and modular programming.
- Event-driven programming.
- Button events and user interactions.
- Managing dynamic data.
- Implementing CRUD operations.
- Building interactive desktop applications.

---

## 🚀 Future Improvements

The application can be enhanced with additional features:

- Save flashcards permanently using JSON or SQLite.
- Add subject-wise flashcard categories.
- Implement a quiz mode with score tracking.
- Add a search option for flashcards.
- Include a timer-based learning mode.
- Add keyboard shortcuts.
- Improve the graphical interface with themes.
- Add import and export functionality.
- Track learning progress and revision history.

---

## ⚠️ Current Limitations

- Flashcards are stored in a Python list and are not permanently saved.
- The application starts with predefined sample flashcards.
- Added, edited, and deleted cards are lost when the application closes.
- The current version does not include automatic score tracking.

---

## 👨‍💻 Author

**Raunak**

GitHub: https://github.com/btech1517725-wq

---

## ⭐ Acknowledgement

This project was developed as part of the Code Alpha Internship Program.

Working on this application provided practical experience in Python GUI development, event handling, data structures, and interactive application design.
