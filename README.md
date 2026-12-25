# Hack The Box — Flag Command

- **Platform:** Hack The Box (HTB Labs)
- **Challenge:** Flag Command
- **Difficulty:** Very Easy
- **XP Reward:** 100 XP
- **Category:** Web / API Recon
- **Status:** Solved (`User Owns Flag`)

## Overview
Flag Command presents an interactive terminal-style web adventure ("Dimensional Escape Quest") where players enter commands to move through a forest maze.

## Reconnaissance & Exploitation
1. **Initial Interaction:** Opened the target web interface (`start`) and saw the initial prompt (`HEAD NORTH`, `HEAD SOUTH`, `HEAD EAST`, `HEAD WEST`).
2. **Traffic Inspection:** Proxied browser traffic through **Burp Suite Community Edition** and reviewed **Proxy → HTTP history**.
3. **API Discovery:** Found a `GET /api/options` request returning `200 OK` (`application/json`, Werkzeug / Python 3.11.8) with `allPossibleCommands` and an additional `"secret"` array (`"Blip-blop, in a pickle with a hiccup! Shmiggity-shmack"`).
4. **Triggering the Win Condition:** Submitted the secret string in the terminal prompt to complete the escape flow and obtain the flag (redacted in this writeup).

## Remediation / Takeaways
- Avoid leaking secret commands, debug strings, or authorization/progression hints in public API responses (`GET /api/options`).
- Enforce game-state and command validation server-side rather than relying on obscurity.
