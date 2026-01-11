# Battleship MPI Cluster Game

A distributed multiplayer Battleship game implementation using MPI (Message Passing Interface) on Docker containers.

## 📋 Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Game Rules](#game-rules)
- [Custom Modifications](#custom-modifications)
- [Prerequisites](#prerequisites)
- [Installation & Usage](#installation--usage)
- [How It Works](#how-it-works)
- [File Structure](#file-structure)
- [Troubleshooting](#troubleshooting)
- [Technical Details](#technical-details)

## 🎮 Overview

This project implements a multiplayer Battleship game where:
- **9 players** compete simultaneously on a 20×20 grid
- Players are distributed across **Docker containers** (comp2-comp10)
- Game logic is controlled by a **master/referee** process (comp1) using MPI
- A **web interface** (comp0) displays the game in real-time for external viewers
- Communication between nodes uses **MPI** for distributed computing

## 🏗️ Architecture

### Container Layout

```
comp0 (172.20.0.10)  → Web Host/Proxy Server
                      - Proxies web requests to comp1
                      - Accessible from host at http://localhost:8080

comp1 (172.20.0.11)  → Master/Referee (MPI Rank 0)
                      - Controls game flow
                      - Validates moves
                      - Runs web server for game visualization
                      - Manages game state

comp2-comp10         → Players (MPI Ranks 1-9)
(172.20.0.12-20)     - Each player has their own game board
                      - Make moves via MPI communication
                      - Receive game state updates from master
```

### Communication Flow

```
┌─────────┐         MPI_Send/Recv         ┌──────────┐
│  comp1  │◄──────────────────────────────►│ comp2-10 │
│ (Master)│                                 │ (Players)│
└────┬────┘                                 └──────────┘
     │
     │ HTTP
     ▼
┌─────────┐         HTTP Proxy            ┌──────────┐
│ Browser │◄──────────────────────────────►│  comp0   │
└─────────┘                                 └──────────┘
```

## 🎯 Game Rules

### Standard Rules

- **Grid Size**: 20×20 cells per player
- **Ships**: Each player has 10 ships:
  - 2 ships of length 5
  - 2 ships of length 4
  - 2 ships of length 3
  - 2 ships of length 2
  - 2 ships of length 1
- **Turn Order**: Players take turns sequentially (comp2 → comp3 → ... → comp10 → comp2...)
- **Move Timing**: 1 second delay between moves
- **Win Condition**: Game ends when all ships of all but one player are sunk
- **Victory**: Player with the most hits wins

### Ship Placement

- Ships are placed randomly on each player's board at game start
- Ships can be placed horizontally or vertically
- Ships cannot overlap or go out of bounds

## ⚡ Custom Modifications

The game includes **3 custom modifications** to standard Battleship:

### 1. 🔥 Power Ships
- Ships of length 5 are "Power Ships"
- When a player sinks a Power Ship, they get an **extra turn immediately**
- This adds strategic value to targeting large ships

### 2. 🌊 Storm Zones
- Every **10 rounds**, a random 3×3 "storm zone" appears on the board
- Attacks targeting cells in the storm zone **automatically miss**
- Storm zones move to a new random location every 10 rounds
- Adds unpredictability and tactical considerations

### 3. 💥 Critical Hits
- Every **5th successful hit** becomes a "critical hit"
- Critical hits reveal one **adjacent cell** on the target's board
- Provides additional information to help players locate ships
- Rewards consistent successful attacks

## 📦 Prerequisites

- **Docker** installed and running
- **Bash** shell (Linux/macOS/WSL2)
- **Internet connection** (for downloading Docker images and fonts)
- **Port 8080** available on your host machine

## 🚀 Installation & Usage

### Quick Start

1. **Make the script executable**:
   ```bash
   chmod +x battleship_mpi.txt
   ```

2. **Run the script**:
   ```bash
   ./battleship_mpi.txt
   ```

3. **Open your browser**:
   Navigate to `http://localhost:8080` to watch the game in real-time

The script will:
- Create 11 Docker containers (comp0-comp10)
- Set up networking and SSH keys
- Compile the MPI game
- Start the web servers
- Launch the game automatically

### Manual Control

If you want to control the game manually:

1. **Start the proxy server** (on comp0):
   ```bash
   docker exec -d comp0 python3 /home/student/proxy_server.py
   ```

2. **Run the game** (on comp1):
   ```bash
   docker exec -it comp1 /home/student/start_game.sh
   ```

3. **View the game**: Open `http://localhost:8080` in your browser

### Cleanup

To remove all containers, networks, and resources:

```bash
./cleanup_battleship.sh
```

Or manually:
```bash
docker stop comp{0..10}
docker rm comp{0..10}
docker network rm battleship-network
docker rmi battleship-mpi-cluster
```

## 🔧 How It Works

### MPI Communication Pattern

The game uses MPI for distributed communication:

1. **Master → Player**: `MPI_Send(game_state)` - Sends current game state
2. **Player → Master**: `MPI_Recv(game_state)` - Receives game state
3. **Player → Master**: `MPI_Send(move)` - Sends attack coordinates
4. **Master → Player**: `MPI_Send(result)` - Sends hit/miss/sunk result

### Game Loop

```
┌─────────────────────────────────────┐
│  Master (comp1)                      │
│  1. Update storm zone (every 10 rds) │
│  2. Send game state to current player│
│  3. Receive move from player         │
│  4. Process move (validate, check)   │
│  5. Apply custom modifications       │
│  6. Send result back                 │
│  7. Update JSON file for web display │
│  8. Advance to next player           │
└─────────────────────────────────────┘
         ▲                    │
         │                    ▼
┌─────────────────────────────────────┐
│  Player (comp2-comp10)              │
│  1. Receive game state               │
│  2. Generate move (random AI)        │
│  3. Send move to master              │
│  4. Receive result                   │
│  5. Wait for next turn               │
└─────────────────────────────────────┘
```

### Web Interface

- **Backend**: Flask web server on comp1 (port 8080)
- **Frontend**: HTML5/CSS3/JavaScript with real-time updates
- **Data**: Game state stored in JSON file (`/home/student/game_state.json`)
- **Updates**: Browser polls `/api/state` every 500ms
- **Proxy**: comp0 forwards requests to comp1 for external access

## 📁 File Structure

```
n04-mpi-cluster/
├── battleship_mpi.txt          # Main script (everything in one file)
├── cleanup_battleship.sh         # Cleanup script (auto-generated)
├── README_BATTLESHIP.md         # This file
│
└── Generated during execution:
    ├── Dockerfile               # Docker image definition
    ├── id_rsa_cluster          # SSH private key
    ├── id_rsa_cluster.pub      # SSH public key
    └── /tmp/                    # Temporary files (C source, Python scripts)
```

### Files Created Inside Containers

**comp1 (Master)**:
- `/home/student/battleship.c` - C source code
- `/home/student/battleship` - Compiled binary
- `/home/student/web_server.py` - Flask web server
- `/home/student/start_game.sh` - Game startup script
- `/home/student/mpi_hostfile` - MPI hostfile
- `/home/student/game_state.json` - Current game state (updated in real-time)

**comp0 (Web Proxy)**:
- `/home/student/proxy_server.py` - HTTP proxy to comp1

**comp2-comp10 (Players)**:
- `/home/student/battleship` - Compiled binary (copied from comp1)

## 🐛 Troubleshooting

### Web Interface Not Loading

**Problem**: Can't access `http://localhost:8080`

**Solutions**:
1. Check if proxy is running:
   ```bash
   docker exec comp0 ps aux | grep proxy_server
   ```

2. Check if web server is running:
   ```bash
   docker exec comp1 ps aux | grep web_server
   ```

3. Restart proxy manually:
   ```bash
   docker exec -d comp0 python3 /home/student/proxy_server.py
   ```

4. Check port 8080 is not in use:
   ```bash
   netstat -tuln | grep 8080
   ```

### MPI Communication Errors

**Problem**: MPI processes can't communicate

**Solutions**:
1. Verify SSH connectivity:
   ```bash
   docker exec comp1 ssh comp2 hostname
   ```

2. Check MPI hostfile:
   ```bash
   docker exec comp1 cat /home/student/mpi_hostfile
   ```

3. Verify all containers are running:
   ```bash
   docker ps | grep comp
   ```

### Game Not Starting

**Problem**: Game fails to start or crashes

**Solutions**:
1. Check compilation errors:
   ```bash
   docker exec comp1 mpicc -o battleship battleship.c -Wall
   ```

2. Verify all player binaries exist:
   ```bash
   docker exec comp2 ls -la /home/student/battleship
   ```

3. Check Docker network:
   ```bash
   docker network inspect battleship-network
   ```

### Container Issues

**Problem**: Containers won't start or stop

**Solutions**:
1. Clean up and restart:
   ```bash
   ./cleanup_battleship.sh
   ./battleship_mpi.txt
   ```

2. Check Docker daemon:
   ```bash
   docker info
   ```

3. Check available resources:
   ```bash
   docker system df
   ```

## 🔬 Technical Details

### Technologies Used

- **Docker**: Containerization and networking
- **OpenMPI**: Distributed computing framework
- **C**: Game logic implementation
- **Python 3**: Web server (Flask)
- **HTML5/CSS3/JavaScript**: Web interface
- **SSH**: Inter-container communication
- **JSON**: Game state serialization

### MPI Implementation

- **MPI Version**: OpenMPI
- **Communication**: TCP/IP over Docker network
- **Processes**: 10 total (1 master + 9 players)
- **Message Tags**: 
  - `TAG_GAME_STATE` (1)
  - `TAG_PLAYER_MOVE` (2)
  - `TAG_MOVE_RESULT` (3)
  - `TAG_GAME_OVER` (4)

### Network Configuration

- **Network**: `battleship-network` (Docker bridge)
- **Subnet**: `172.20.0.0/16`
- **Gateway**: `172.20.0.1`
- **Container IPs**: `172.20.0.10` to `172.20.0.20`
- **Host Ports**: `2222-2232` (SSH), `8080` (Web)

### Performance Characteristics

- **Setup Time**: ~3-5 minutes (first run, includes image build)
- **Game Duration**: Varies (typically 100-500 rounds)
- **Move Interval**: 1 second
- **Web Update Rate**: 500ms polling
- **Memory Usage**: ~50-100MB per container

## 📝 Code Structure

### Main Components

1. **Bash Script** (`battleship_mpi.txt`):
   - Container orchestration
   - Network setup
   - File distribution
   - Game execution

2. **C Program** (`battleship.c`):
   - Game logic
   - MPI communication
   - Ship placement
   - Move validation
   - Custom modifications

3. **Python Web Server** (`web_server.py`):
   - Flask application
   - JSON API endpoint
   - HTML template serving

4. **Proxy Server** (`proxy_server.py`):
   - HTTP forwarding
   - Error handling

## 🎓 Educational Value

This project demonstrates:

- **Distributed Computing**: MPI for parallel processing
- **Container Orchestration**: Docker multi-container setup
- **Network Programming**: Inter-container communication
- **Game Development**: Turn-based game logic
- **Web Development**: Real-time visualization
- **System Administration**: SSH, networking, process management

## 📄 License & Credits

**Author**: Petre Temelko <petre.temelko@student.um.si>

**Project**: Cloud Computing Course - N04 MPI Cluster Assignment

**Date**: 2024

## 🔄 Future Enhancements

Possible improvements:

- [ ] Smarter AI players (target tracking, probability maps)
- [ ] Player vs Player mode (human input via web interface)
- [ ] Game replay/save functionality
- [ ] Statistics and analytics
- [ ] Multiple game modes
- [ ] Larger grid sizes/configurable
- [ ] Tournament mode
- [ ] WebSocket for real-time updates (instead of polling)

---

**Note**: This is a complete, self-contained implementation. The `battleship_mpi.txt` file contains all code and documentation needed to run the game.
