# Connect Four - CLI Multiplayer Game (Python Socket)

## 📌 Project Description
This Systems Programming project is a digital implementation of the classic **Connect Four** game. Unlike standard games, this version is designed to be played by two players on two separate terminals (or machines) communicating over a network.

The game uses **Python Socket Programming** to establish a TCP connection between the Server (Terminal 1 / Player X) and the Client (Terminal 2 / Player O), allowing real-time data synchronization of the game board using JSON.

## ✨ Key Features
- **Two-Terminal Gameplay:** Server and Client architecture allowing local network play.
- **Real-time Synchronization:** The game board state is transmitted securely using JSON serialization over TCP sockets.
- **Win Condition Logic:** Automatically detects horizontal, vertical, and diagonal winning combinations for both players.
- **Input Validation:** Prevents players from choosing invalid columns or full columns.
- **CLI Interface:** A clean, text-based UI that updates in real-time on both terminals.

## 🛠️ Technologies Used
- **Language:** Python 3
- **Networking:** Socket Module (TCP)
- **Data Format:** JSON
- **OS:** Rocky Linux (Tested environment)

## 📁 How to Run
1. Clone this repository.
2. Open two terminal windows.
3. In Terminal 1, run the server: `python3 server.py`
4. In Terminal 2, run the client: `python3 client.py`
5. Follow the on-screen instructions to play!

## 👤 Author
- **Grace Yesica Simanjuntak** (43324054)

## 📷 Documentation
*(Upload the terminal screenshots from your report here)*
