
<img width="1866" height="958" alt="Screenshot 2025-09-04 181415" src="https://github.com/user-attachments/assets/d0a7f5f9-2041-40f1-9b04-4f6db8bd9d43" />
<img width="1896" height="1020" alt="Screenshot 2025-09-04 181609" src="https://github.com/user-attachments/assets/f7fc17f6-efeb-4b26-860d-e1a99a8ef841" />
<img width="1807" height="946" alt="Screenshot 2025-09-04 181820" src="https://github.com/user-attachments/assets/b79b3c82-51ae-4c77-aca8-470b90e97538" />


# Typing Speed Test in C++

A simple **C++ console application** to measure typing speed and accuracy. This project allows users to type a given paragraph and calculates **Words Per Minute (WPM)** and **accuracy percentage** based on the input.

---

## Features

- Display a sample paragraph for typing practice.
- Measure **typing speed** in **words per minute (WPM)**.
- Calculate **accuracy** by comparing typed text with the original paragraph.
- Simple **console-based interface** for quick testing.

---

## Libraries Used

- **iostream** – For input and output operations.  
- **string** – To store and manipulate text.  
- **chrono** – To measure the time taken for typing.

---

## How It Works

1. The program shows a **sample paragraph** to the user.
2. The user presses **Enter** to start typing.
3. The timer starts using `chrono::high_resolution_clock`.
4. The user types the paragraph and presses **Enter** to finish.
5. The program calculates:
   - **Time taken** in seconds.
   - **Words typed**.
   - **Typing speed (WPM)** = words typed / time in minutes.
   - **Accuracy** = percentage of correctly typed characters.
6. Results are displayed in the console.

---

## Functions

- **`string getParagraph()`**  
  Returns the sample paragraph for the typing test.

- **`double calculateAccuracy(const string &typed, const string &original)`**  
  Compares the typed text with the original paragraph and returns accuracy in percentage.

- **`int countWords(const string &text)`**  
  Counts the number of words in the typed text.

---

## Example Output

