# 🎄 Holiday Feud

A survey-says party game for the TV, played the way the real show goes. Everyone joins on their phone, types their answers, and the TV checks them against the survey. A Crunch Games Original.

## How a round goes

1. **Face-off.** The next player up on each team gets a BUZZ button. Whoever buzzes first types an answer, then the other player answers. The higher answer on the board wins (the #1 answer wins outright). If both miss, the next two players face off.
2. **Play or pass.** The face-off winner decides on their phone. Their phone says they can deliberate with the team.
3. **Down the line.** Each player on the playing team gets a turn to type one answer. Their phone says *NO talking with the team. This is all on you, buddy!*, and teammates' phones tell them to zip it. A wrong answer or running out of time is a strike.
4. **Steal.** After 3 strikes, the other team's phones say *You can deliberate with your team!* They huddle, and anyone on the team locks in one answer. Get it right and they steal the bank.
5. The rest of the board is revealed, then the next round starts on its own. Points multiply in later rounds (1, 1, 2, 2, 3 by default).

Anyone can press **Start** on their phone once both teams have players. No host is needed, but someone can join as the **host / judge** with the PIN on the setup screen (or click **Open host window** on the laptop). The host sees the answers, can overrule a call ("count it" or "doesn't count"), skip a player whose phone died, and adjust scores.

Keys on the board: `N` next round, `S` skip a player, `X` / `1`–`8` overrule the last call, `H` peek, `F` full screen, `Esc` setup.

## Questions and answer matching

Edit questions on the setup screen, one per line: `Question | Answer 30 | Answer 22 | ...` (up to 8 answers). Add other ways to say an answer with slashes: `Lights/Christmas lights 24`. Plurals, typos, swapped letters, sound-alikes ("lites") and extra words ("the icy driveway") are matched automatically. The survey numbers in the built-in set are made up. **Host answer sheet** prints all of them.

## Connections (same as Snow Day and Crunch Games)

- Phones try the route that worked last time, then a direct PeerJS link (7 s), then the HiveMQ and EMQX relays.
- Relay phones ping every 5 s and reconnect on their own; the TV drops a phone after 60 s of silence. A player who drops out is skipped when it's their turn.
- The TV keeps its join code, PIN, players, scores and the round in progress for 8 hours across reloads.
- Rejoining with the same name takes over the old spot. Reloading a phone rejoins the same TV.
- Phones keep the screen awake, re-sync as soon as they're unlocked, and vibrate when it's their turn.
- If the TV is running newer code, phones reload once and rejoin.
- The QR code stays in the corner during the game for late arrivals.

To test on one computer, open `index.html?local=1` in one tab (the TV) and the join link in other tabs.
