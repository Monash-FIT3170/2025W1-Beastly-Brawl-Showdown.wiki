# Services
<img width="720" alt="hl-network" src="https://github.com/user-attachments/assets/a51cbd8e-05c8-446f-b5ea-7d30d2a41837" />

---

**Game Server** @ PORT=`8080`
- Responsible for server sided logic
  - Auth
  - Match simulation
  - Matchmaking

---

**Client** @ PORT=`3000`
- Renders the game
- Accepts input from player
- Used for both host and client

---

**Server Locator** @ PORT=`8000`
- Allows the client to fetch the relevant game server to connect to

---

**Server Database** @ PORT=`27017`
- Holds records for which servers are available
- Match ID / Join Codes have a portion of their "snowflake" which identifies the target server

# Internal Directories
The project consists of 4 sub-projects:
- Game Server (`game-server`)
- Client (`bbs`)
- Server Locator (`server-locator`)
- Simulator (`simulator`)
