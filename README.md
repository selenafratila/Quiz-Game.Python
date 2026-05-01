# Quiz-Game.Python
Quiz General is a dynamic, multiplayer trivia platform built with Python. It allows friends or colleagues to compete in a real-time general knowledge challenge over a local network (IP-based). Whether you're hosting a game night or testing your peers' knowledge, Quiz General provides a seamless and competitive experience.

## Key Features
IP-Based Multiplayer: Players can easily join the lobby by connecting to the server's IP address. No complex setup required for participants.

Host Control (Server-Side): The host has full control over the session, including starting the game and selecting the specific knowledge domain (History, Geography, Science, etc.).

Structured Gameplay: Every round consists of 15 engaging questions, each featuring 4 multiple-choice variants.

Live Leaderboard: Real-time updates! A live ranking is displayed after every single question, keeping the competition fierce and the players on their toes.

Localized Content: The entire interface and question database are in Romanian, making it perfect for local audiences.

## How it Works (Technical Overview)
The game utilizes a Client-Server architecture via Python's networking capabilities:

Server: Acts as the game master, managing the question flow, timing, and score calculations.

Clients: Players connect via their devices to receive questions and send back their answers.

Real-Time Sync: Scores are synchronized instantly to ensure the leaderboard reflects the latest standings for everyone.

## Getting Started
Prerequisites
PyCharm installed on the host machine.

All players must be connected to the same local network (Wi-Fi/LAN).
