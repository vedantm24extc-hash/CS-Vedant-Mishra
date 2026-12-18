# StrongPass: Random Strong Password Generator

A client-side cybersecurity web application that generates cryptographically secure random passwords and evaluates their entropy and strength in real time.

## Features
- Cryptographically secure password generation using `window.crypto.getRandomValues()`
- Adjustable length (6 to 32 characters) and character set toggles
- Real-time password entropy (bits) and strength meter
- One-click copy to clipboard
- Session log displaying the last 5 generated passwords (stored locally in memory only)

## Technology Stack
- HTML5, CSS3, JavaScript (ES6)
- Web Crypto API

## How to Run
1. Clone or download this repository.
2. Open `index.html` in any modern web browser.
3. Adjust length and character options, then click **Generate Secure Password**.
