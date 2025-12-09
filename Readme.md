# JavaScript Practice Projects

A collection of web development mini-projects focused on mastering **JavaScript**, **DOM manipulation**, and **Event Handling**. This repository serves as a personal archive for learning and practicing core frontend skills.

## 📂 Repository Structure

The projects are organized into folders based on their complexity and topic:

### 1. ✅ To-Do List (`/mini-projects`)
A functional task management app that persists data using browser storage.
* **File:** `to-do-list.html`
* **Features:**
    * **Add Tasks:** Input task name and due date.
    * **Validation:** Prevents adding empty tasks or missing dates.
    * **Persistence:** Uses `localStorage` to save your list even after refreshing the page.
    * **Interactivity:** Supports adding tasks via the `Enter` key and provides "Added!" visual feedback.
    * **Delete:** Remove individual items dynamically.

### 2. ✊✋✌️ Rock Paper Scissors (`/rock-paper-scissor`)
Multiple iterations of the classic game, evolving from basic alerts to a fully interactive DOM-based version.
* **Main Version:** `autoplayVersion.html`
* **Features:**
    * **Auto Play Mode:** The computer plays against itself automatically using `setInterval`.
    * **Score Tracking:** Tracks Wins, Losses, and Ties using `localStorage`.
    * **Keyboard Shortcuts:**
        * `r` = Rock
        * `p` = Paper
        * `s` = Scissors
        * `a` = Toggle Auto Play
        * `Backspace/Delete` = Reset Score
    * **Reset Confirmation:** Asks for confirmation before wiping the score history.

### 3. 🧮 Other Mini-Projects (`/mini-projects`)
Various small experiments to test specific JS concepts.
* **Calculator:** (`calc.html`) Basic arithmetic operations.
* **DOM Experiments:** (`dom-reading-user-value.html`, `buttons.html`) Learning how to read inputs and handle button clicks.

---

## 🚀 How to Run

Since these are static HTML/JS projects, no server or installation is required.

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Yashraj200512/javascript-practice.git](https://github.com/Yashraj200512/javascript-practice.git)
    ```
2.  **Open in Browser:**
    Navigate to the folder and double-click any `.html` file (e.g., `to-do-list.html`) to open it in your default web browser.

## 🛠️ Technologies Used
* **HTML5:** Structure and semantic elements.
* **CSS3:** Styling (Grid layout, hover effects).
* **JavaScript (ES6+):** Arrow functions, Event Listeners, JSON handling, LocalStorage API.
