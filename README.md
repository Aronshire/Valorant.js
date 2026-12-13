# Valorant.js

An event-driven Node.js wrapper for interacting with the local **VALORANT** / Riot Client API.

## Features

- **Real-time Lifecycle Events:** Listen for `ready`, `matchFound`, `matchStarted`, `matchEnded`, and `matchCancelled`.
- **Pre-Game & Live Match Queries:** Retrieve current pre-game or active core-game match state, maps, and loadouts.
- **Player & Match Details:** Look up competitive rank/MMR, account level, match history, round results, and kill feeds.
- **Local Client WebSocket Support:** Connect to local Riot Client WebSocket events with zero external credentials.

## Requirements

- **Node.js** 16+
- **Riot Client & VALORANT** running locally on the machine

## Installation

```bash
git clone https://github.com/Aronshire/Valorant.js.git
cd Valorant.js
npm install
```

## Quick Start

```js
const Client = require('./index.js');

const client = new Client({ region: 'eu' });

client.on('ready', () => {
    console.log('Connected to local VALORANT client as:', client.player.puuid);
});

client.on('matchFound', async (preGameData) => {
    const map = await client.preGame.getMap();
    console.log('Pre-game lobby detected on map:', map?.displayName);
});

client.on('matchStarted', async (coreGameData) => {
    console.log('Match started:', coreGameData.MatchID);
});

client.on('matchEnded', () => {
    console.log('Match ended.');
});

client.login();
```

## API Overview

| Module | Key Methods |
| :--- | :--- |
| `client.preGame` | `getData()`, `getMap()`, `getLoadouts()`, `selectAndLockCharacter(agent)`, `quitMatch()` |
| `client.coreGame` | `getData()`, `getMap()`, `getLoadouts()`, `quitMatch()` |
| `client.players` | `getData(puuid)`, `getPuuid('Name#TAG')`, `getLevel(puuid)`, `getPlayerMMR(puuid)`, `getPlayerMatchHistory(puuid)` |
| `client.match` | `getMatchInfo(matchId)`, `getMatchPlayers(matchId)`, `getMatchResult(matchId)`, `getMatchRoundResults(matchId)`, `getMatchKillFeed(matchId)` |

## Responsible Use & Consent

This library communicates directly with the local Riot Client running on the user's machine:

- Ensure users explicitly consent before accessing or displaying their account or match data.
- Public analytics services without player consent or public store checkers violate Riot Games policies.
- Use at your own risk; the author assumes no responsibility for account restrictions resulting from misuse.

## Legal Disclaimer

`Valorant.js` isn't endorsed by Riot Games and doesn't reflect the views or opinions of Riot Games or anyone officially involved in producing or managing Riot Games properties. Riot Games, and all associated properties are trademarks or registered trademarks of Riot Games, Inc.

## License

Released under the [MIT License](./LICENSE).
