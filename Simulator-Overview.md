# Simulator
## Architecture Overview
<img width="1080" alt="sim-v4-lts" src="https://github.com/user-attachments/assets/cc02bdd1-2910-4d17-99c0-bf1b146218e1" />

A battle should be created by the system that handles matches, it will process inputs (`notice`) and continue to update the state (`event`).

## Startup
To start a battle, the following needs to be provided.
- A pool of monsters to use
- A pool of moves that can be used

## Output
To observe the state of the battle, subscribe to the event and notices systems.