# 🎄 Holiday Feud

A survey-says party game for the TV. Everyone joins on their phone, picks a team and buzzes in from their phone. A Crunch Games Original.

## How a game night goes

1. Open the site on the laptop connected to the TV. Everyone scans the QR code (or opens the site on their phone and types the 4-letter code), types their name and taps a team.
2. The host either joins on their phone and taps **I'm the host** (with the PIN shown on the setup screen), or clicks **Open host window** on the board and keeps that window on the laptop screen. The host's screen shows the answers.
3. **Start the game.** Buzzers open at the start of every round. The first phone to buzz locks everyone else out, and the TV shows who it was.
4. The host taps answers to flip them (points go into the bank), taps **Wrong answer** for a strike, then gives the bank to the team that won the round. **Clear strikes & reopen buzzers** opens the buzzers again (for example, for the steal).
5. Points multiply in later rounds (1, 1, 2, 2, 3 by default). The highest score after the last round wins.

Keyboard shortcuts on the board: `1`–`8` reveal, `X` strike, `C` reopen buzzers, `Q`/`P` buzz left/right (no phone), `A`/`L` award to left/right, `N` next round, `B` back a round, `R` reveal the rest, `H` peek at answers, `F` full screen, `Esc` setup.

## Questions

Edit them on the setup screen, one per line: `Question | Answer 30 | Answer 22 | ...` (up to 8 answers). The survey numbers in the built-in set are made up. **Host answer sheet** prints all of them.

## Connections (same as Snow Day and Crunch Games)

- Phones try the route that worked last time, then a direct PeerJS link (7 s), then the HiveMQ and EMQX relays.
- Relay phones ping every 5 s and reconnect on their own; the TV drops a phone after 60 s of silence.
- The TV keeps its join code, PIN, players and scores for 8 hours across reloads, and keeps trying to reclaim the direct link while phones use the relays.
- Rejoining with the same name takes over the old spot. Reloading a phone rejoins the same TV.
- Phones keep the screen awake and re-sync as soon as they're unlocked.
- If the TV is running newer code, phones reload once and rejoin.
- The QR code stays in the corner during the game for late arrivals.

To test on one computer, open `index.html?local=1` in one tab (the TV) and the join link in other tabs.
