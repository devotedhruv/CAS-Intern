# CAS Intern Tasks

A collection of frontend HTML, CSS, and JavaScript practice exercises and mini-projects completed during my CAS internship.

## Project Structure

```text
CAS-Intern/
├── find.html
├── task1.html
├── js/
│   ├── countVowels.html
│   ├── factorial.html
│   ├── largestarray.html
│   ├── odd.html
│   ├── palindrome.html
│   ├── reverse.html
│   └── unique.html
├── mini-banking/
│   ├── index.html
│   ├── script.js
│   └── style.css
└── cookie and forms/
    ├── index.html
    ├── profile.html
    └── style.css
```

## Exercises & Projects

### Root Tasks
- **`find.html`** — **ABC Bank Customer Lookup**: Searches a list of customer records by Customer ID using `Array.prototype.find()` and displays the customer's ID, name, and balance.
- **`task1.html`** — **Keyboard Shortcut Demo**: Listens for `Ctrl + Y` via `keydown` and outputs `"9"` repeated 10 times.

### JavaScript Practice (`js/`)
- **`countVowels.html`** — Counts the number of vowels (`a, e, i, o, u`) in an input string.
- **`factorial.html`** — Computes the factorial of a number using a `for` loop.
- **`largestarray.html`** — Finds the largest number from comma-separated inputs using `Math.max()`.
- **`odd.html`** — Prints all odd numbers from `1` to `50`.
- **`palindrome.html`** — Checks whether an input string is a palindrome.
- **`reverse.html`** — Reverses an input string.
- **`unique.html`** — Removes duplicate values from a comma-separated list using `Set`.

### Mini Projects
- **`mini-banking/`** — **ABC Bank Management System**: Customer registration form UI for capturing Customer ID, Full Name, Phone Number, and Initial Balance (`script.js` contains the initial submit handler stub).
- **`cookie and forms/`** — **Cookie-Based User Profile**: Multi-page form (`index.html` → `profile.html`) that serializes form data into a `userProfile` browser cookie with a 2-minute expiry, displays the saved profile, and supports deleting the cookie.

## How to Run

No build step or dependencies required — these are plain HTML, CSS, and JavaScript files.

- Open any `.html` file directly in your browser, **or**
- Serve the folder over HTTP (recommended for `cookie and forms/`, since some browsers restrict cookies on `file://` URLs):

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000` in your browser.
