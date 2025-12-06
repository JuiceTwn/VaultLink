# VaultLink
**Experimental Co-Op Framework for Fallout 4**

VaultLink is a private, proof-of-concept project exploring whether two Fallout 4 clients can share synchronized player and world state using a lightweight external networking layer and a minimal F4SE plugin.

This is *not* a full multiplayer mod.  
This is a research project built for fun, learning, and pushing the limits of the Creation Engine.

---

## 🚀 Project Goals (Early Phase)

VaultLink aims to:

- Establish a stable communication pipeline between  
  **Fallout 4 ↔ F4SE Plugin ↔ Python Server ↔ Python Client**
- Allow a remote controller (client) to influence the player inside a running FO4 instance.
- Read and write basic in-game state:
  - Player position
  - Rotation
  - HP
- Eventually control a secondary in-game actor to represent a remote player.

In other words:  
**start simple — move one character from outside the game — then expand.**

---

## 🧱 Architecture Overview

VaultLink uses a modular design:

Fallout 4 (F4SE) ↕ C++ Plugin  
Python Coop Server ↕  
Python Coop Client

### **F4SE Plugin (C++)**
- Injected into Fallout 4 via `f4se_loader.exe`
- Reads player state each frame
- Accepts movement/rotation commands from the Python server
- Sends updated state back over a TCP socket

### **Python Server**
- Listens on `localhost:7777`
- Routes input commands from the client to the game plugin
- Broadcasts player state updates back to connected tools/clients

### **Python Client**
- Simple interface for sending test commands  
  (`move_forward`, `turn_left`, etc.)
- Receives and prints real-time player state from inside FO4

---

## 🧪 Current Phase: v0.0.1 (Proof of Movement)

The first milestone is intentionally small:

- Plugin connects to Python server  
- Server receives commands from Python client  
- Plugin moves the in-game player based on those commands  
- Plugin streams back position/rotation updates  
- Client prints changes and confirms sync loop integrity

If the player moves inside FO4 because the Python client told it to?  
**VaultLink v0.0.1 is a success.**

---

## 🔮 Long-Term Vision (Very Optional, Very Experimental)

- Sync second player as a controlled actor  
- Sync enemy positions/actions within a bubble radius  
- Host-authority world state management  
- Basic co-op gameplay scenarios  
- Module-based sync layers (movement → combat → NPCs → loot)

---

## ⚠️ Warning / Disclaimer

VaultLink is:

- Early, experimental, unstable  
- Not endorsed by Bethesda or affiliated with them  
- Not intended for public release or distribution  
- For personal/private experimentation only  

---

## 📂 Project Structure (Planned)

```
/plugin
    /src
        main.cpp
        hooks.cpp
        network.cpp
    F4SE headers
    Build scripts

/server
    server.py
    messages.py
    config.py

/client
    client.py
```

---

## 📝 Requirements

- Fallout 4 (latest runtime)
- **F4SE** (matching runtime version)
- Visual Studio (C++17)
- Python 3.10+
- Windows 10/11

---

## 🤝 Access

VaultLink is a private project.  
Access is granted manually (GitHub or Discord testers only).

If you're reading this inside the repo, welcome to the vault.

---

## 🧠 Author Notes

This project is built for curiosity, technical exploration, and pushing the limits of a single-player engine. Expect rough edges. Expect crashes. Expect progress.

Vault-Tec never intended Fallout 4 to be multiplayer.  
We’re doing it anyway.

Stay tuned for updates.
