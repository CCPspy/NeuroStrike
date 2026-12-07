# NeuroStrike
#### Video Demo:  https://youtu.be/C04Pxw2uDsQ
#### Description:

NeuroStrike is a web-based memory, tracking, and mental math game designed to test a player's focus, visual tracking ability, and calculation speed under pressure. Built with HTML5 Canvas, CSS3, Vanilla JavaScript, and Google Firebase for backend authentication and database services, NeuroStrike is hosted live on GitHub Pages so anyone can play instantly in their browser without installing software or running a local server.

## Inspiration and Concept

The initial idea for NeuroStrike began as an experiment with web graphics and interactive animations. My very first proof of concept was simply a floating-number background built on an HTML5 Canvas that rendered random numbers drifting across the screen and lighting up whenever the user's cursor hovered near them. Once that visual prototype worked smoothly, it sparked the idea to turn the canvas into a full arcade-style brain-training game where players must actively track specific moving numbers and compute their running sum before time runs out.

## Development Process and Architecture

When structuring the project early on, I looked back at previous CS50x problem sets and built a local prototype using Python and Flask (`app.py`), following the same server-side workflow taught in the course. This local version made it straightforward to test the core gameplay loop, timing mechanics, and UI layout. For the frontend engine, I used Object-Oriented Programming in JavaScript—creating a `PlayNumber` class so every number spawned onto the canvas manages its own velocity, coordinates, color, size, and numerical value inside the animation loop.

However, because I wanted friends and other players to try NeuroStrike easily without downloading Python dependencies or spinning up a local Flask server, I migrated the entire application to a serverless web architecture. I moved the files to the root directory for GitHub Pages hosting and replaced the Flask backend with Google Firebase. Firebase Authentication supports both anonymous accounts (allowing players to jump in immediately) and Google Sign-In for persistent profiles, while Cloud Firestore stores player profiles and real-time scores.

## Key Features

* **Progressive Difficulty Modes:** Five structured tiers—Easy, Medium, Hard, Extreme, and Impossible—that gradually scale speed and cognitive load by introducing multiple colors to track separately, fake decoy numbers, negative values, and numbers that change color dynamically as they cross the center of the screen.
* **Custom Level Editor:** A sandbox mode allowing players to adjust sliders for movement speed, digit count, color rules, and active modifiers to build custom challenges with a dynamically calculated score multiplier.
* **Global Leaderboards:** Real-time Top 10 score tracking powered by Cloud Firestore, displaying player avatars, display names, and verified high scores.
* **Profile System:** Support for custom display names with duplicate-name validation and custom profile avatars.
* **Built-In Calculator Widget:** A toggleable on-screen calculator players can open if the mental arithmetic gets overwhelming, balanced with an automatic 80% score penalty so pure mental math remains rewarded.

## Design Decisions and Technical Challenges

One major engineering decision involved handling custom profile pictures without incurring extra infrastructure costs. Rather than configuring and paying for a separate Firebase Cloud Storage bucket, I built a client-side processing pipeline using an invisible HTML5 Canvas. When a user uploads an image, the canvas automatically crops it into an 80×80 square, compresses it, and converts it into a Base64 text string stored directly inside Firestore. This keeps database storage compact and makes leaderboard avatars load almost instantaneously.

Another significant challenge was balancing complex difficulty rules alongside basic client-side anti-cheat protections. In Impossible mode, tracking simultaneous color-switching rules, negative numbers, and decoys required strict state validation inside the game loop so answers are always mathematically accurate. Additionally, because the game runs entirely in the browser, I worked on hardening score submissions and generating a minified production script (`game.min.js`) to discourage casual tampering with game variables in browser developer tools.

## Files Overview

* **`index.html`:** Defines the structural layout and UI containers for the entire application, including the main menu, canvas game viewport, answer submission screen, custom level editor controls, account settings, leaderboard view, and tutorial popups.
* **`style.css`:** Contains all visual styling, responsive flexbox centering, custom glowing borders, and the futuristic neon arcade aesthetic used across menus and modals.
* **`game.js`:** The core source code of the application. It runs the `requestAnimationFrame` loop, manages the `PlayNumber` class and HTML5 Canvas rendering, handles user input and math validation, implements the invisible-canvas avatar cropper, and communicates with Firebase Authentication and Cloud Firestore.
* **`game.min.js`:** The minified production bundle of `game.js` loaded by the live site for faster load times and basic code obfuscation against client-side score tampering.
* **`app.py`:** The original local Flask server script kept from the early prototyping phase to support running and testing the project locally in a Python environment.
* **`requirements.txt`:** Lists the Python package dependencies required to run the local Flask prototype (`app.py`).
* **`.gitignore`:** Specifies temporary, cache, and local environment files excluded from Git version control.
