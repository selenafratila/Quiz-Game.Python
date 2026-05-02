# Quiz-Game.Python
Quiz General is a dynamic, multiplayer trivia platform built with Python. It allows friends or colleagues to compete in a real-time general knowledge challenge over a local network (IP-based). Whether you're hosting a game night or testing your peers' knowledge, Quiz General provides a seamless and competitive experience.

## Key Features
IP-Based Multiplayer: Players can easily join the lobby by connecting to the server's IP address. No complex setup required for participants.
<img width="1314" height="743" alt="Screenshot_2-5-2026_202913_192 168 1 7" src="https://github.com/user-attachments/assets/d612036d-e75f-4b28-bf4a-6db9df4d635c" />

Host Control (Server-Side): The host has full control over the session, including starting the game and selecting the specific knowledge domain (History, Geography, Science, etc.).

<img width="1440" height="900" alt="Screenshot 2026-05-02 203146" src="https://github.com/user-attachments/assets/6ff82572-88e3-47f3-af02-f0c43a78f84f" />
Structured Gameplay: Every round consists of 15 engaging questions, each featuring 4 multiple-choice variants.

<img width="1440" height="900" alt="Screenshot 2026-05-02 203329" src="https://github.com/user-attachments/assets/f3f201de-f12b-47d8-b53e-f9cec122eeeb" />
Live Leaderboard: Real-time updates! A live ranking is displayed after every single question, keeping the competition fierce and the players on their toes.
<img width="1440" height="900" alt="Screenshot 2026-05-02 203307" src="https://github.com/user-attachments/assets/fffcfe5f-7533-41e9-a7c3-23291f588f04" />
Localized Content: The entire interface and question database are in Romanian, making it perfect for local audiences.

<img width="1440" height="900" alt="Screenshot 2026-05-02 203517" src="https://github.com/user-attachments/assets/a5704029-aba4-473c-b66b-93244ff64e94" />

## How it Works (Technical Overview)
The game utilizes a Client-Server architecture via Python's networking capabilities:

Server: Acts as the game master, managing the question flow, timing, and score calculations.

Clients: Players connect via their devices to receive questions and send back their answers.

Real-Time Sync: Scores are synchronized instantly to ensure the leaderboard reflects the latest standings for everyone.

## Getting Started
Prerequisites
PyCharm installed on the host machine.

All players must be connected to the same local network (Wi-Fi/LAN).
