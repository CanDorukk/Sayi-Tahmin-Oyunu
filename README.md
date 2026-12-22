# Number Guessing Game (Sayı Tahmin Oyunu)

A small browser game in HTML, CSS and JavaScript: the player picks a range, the game picks a random number in it, and the player tries to guess it with a limited number of attempts.

> **Status:** Small personal project (May 2024). The interface is in Turkish.

## How it works

- The player enters an upper limit between 1 and 50; the secret number is between 1 and that limit.
- Number of guesses: half of the limit, rounded up; for limits above 20 it is fixed at 10.
- After each wrong guess the game says whether the number is higher or lower.
- The score starts at 100 and drops by 10 for each extra guess.
- When the guesses run out, the game shows the number and offers a "Try again" button.

## Tech stack

- HTML, CSS, vanilla JavaScript

## Run locally

Open `index.html` in a browser.
