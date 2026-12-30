# Steam Trade Auto-Accept 🤝

A small Steam bot, written in TypeScript, that automatically accepts trade offers where you **receive items and give nothing**. If an offer asks for even one of your items, the bot declines it.

It is useful for accounts that receive gifts or donations. The long-term goal is a Steam donation system for livestreams (see the [roadmap](#roadmap)).

> [!WARNING]
> While running, the bot approves **every** pending mobile confirmation on the account, not only those from donation trades. Read [Security](#security) before using it.

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Installation](#installation)
- [Configuration](#configuration)
- [Usage](#usage)
- [Security](#security)
- [Troubleshooting](#troubleshooting)
- [Known limitations](#known-limitations)
- [Project structure](#project-structure)
- [Roadmap](#roadmap)
- [License](#license)

## How it works

1. Logs in to Steam with your username and password, generating the Steam Guard code from your shared secret.
2. Sets the account status to **Online**.
3. Checks for new trade offers (every 30 seconds, the library default).
4. Accepts, declines or ignores each offer using the rules below.
5. Checks for pending mobile confirmations every 10 seconds, and right after accepting an offer, and approves them.

### Offer rules

| You give | You receive | Result |
| --- | --- | --- |
| Nothing | One or more items | ✅ Accepted |
| One or more items | Anything, or nothing | ❌ Declined |
| Nothing | Nothing | ⏭️ Ignored as invalid |

Offers that are no longer active, or whose item names could not be loaded, are also ignored: they are neither accepted nor declined.

For each offer it accepts, the bot prints the sender's SteamID64 and the app ID, image URL and name of every item received.

## Requirements

- 💵 An unlocked (non-limited) Steam account, with at least $5 spent
- 🛡️ Steam Guard Mobile Authenticator enabled, with access to its `shared_secret` and `identity_secret`
- 📦 [Node.js](https://nodejs.org/) and npm (tested with Node.js 22)

## Installation

```bash
git clone https://github.com/LukeX404/trade-offers-auto-accept.git
cd trade-offers-auto-accept
npm install
```

## Configuration

Copy the example file and fill in your values:

```bash
cp .env.example .env
```

On Windows Command Prompt, use `copy .env.example .env`.

```env
STEAM_USERNAME=
STEAM_PASSWORD=
STEAM_SHARED_SECRET=
IDENTITY_SECRET=
STEAM_API_KEY=
```

| Variable | Required | Description |
| --- | --- | --- |
| `STEAM_USERNAME` | Yes | The username you log in with, not your display name |
| `STEAM_PASSWORD` | Yes | Account password |
| `STEAM_SHARED_SECRET` | Yes | The authenticator's `shared_secret`, used to generate login codes |
| `IDENTITY_SECRET` | Yes | The authenticator's `identity_secret`, used to approve confirmations |
| `STEAM_API_KEY` | No | Not used yet. The bot uses the session's access token instead |

If a value contains `#` or spaces, wrap it in quotes: `STEAM_PASSWORD="my#password"`.

## Usage

Build the project, then start the bot:

```bash
npm run build
npm start
```

When it connects, you should see:

```text
✅ Bot logged into Steam!
🍪 Cookies set!
```

When it accepts an offer, the output looks like this:

```text
✅ Accepting trade offer from 7656119XXXXXXXXXX with received items.
(730)
https://...
Item name
✅ Offer accepted successfully!
```

The bot only works while the process is running. Press `Ctrl+C` to stop it. Run `npm run build` again after changing the code.

## Security

- **All confirmations are approved automatically.** This includes trades you send yourself and Community Market listings. Without the manual check on your phone, anyone who gets into your account could move its items while the bot is running. Consider using a separate account that holds nothing valuable.
- **Never share your `.env` file.** It holds everything needed to log in to the account and approve its trades. It is already listed in `.gitignore`.
- **If a secret leaks**, stop the bot, change your password, and remove and re-add the authenticator to generate new secrets.
- **Only run the bot on a machine you trust.** Credentials are stored as plain text.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `The "key" argument must be of type string...` on startup | `STEAM_SHARED_SECRET` is missing. Check that `.env` exists in the project root and that you run the bot from there |
| Steam rejects the login or asks for a Steam Guard code | Check the username, password and `STEAM_SHARED_SECRET`, and that your computer's clock is correct |
| `Cannot find module '.../dist/index.js'` | Run `npm run build` before `npm start` |
| `npm run dev` fails with `Cannot read properties of undefined (reading 'fileExists')` | See [Known limitations](#known-limitations). Use `npm run build` and `npm start` |
| `❌ Error setting cookies` | Read the error printed with it. Check that the account is not limited, then restart the bot |

## Known limitations

- `npm run dev` does not work with the current dependencies, because `ts-node` 10 is not compatible with TypeScript 7.
- There is no filter by game, item or sender: any offer that only gives you items is accepted.
- Login errors and expired web sessions are not handled, so the bot may need a manual restart.
- Trade history is only printed to the console, not saved.

## Project structure

```text
.
├── src/
│   └── index.ts       # All of the bot's logic
├── .env.example       # Configuration template
├── package.json       # Scripts and dependencies
├── tsconfig.json      # TypeScript settings
├── todo.md            # Planned features
└── LICENSE
```

| Script | What it does |
| --- | --- |
| `npm run build` | Compiles `src/` to `dist/` |
| `npm start` | Runs the compiled bot |
| `npm run dev` | Runs the TypeScript source directly (currently broken) |

Main libraries: [steam-user](https://github.com/DoctorMcKay/node-steam-user) (login), [steam-tradeoffer-manager](https://github.com/DoctorMcKay/node-steam-tradeoffer-manager) (offers), [steamcommunity](https://github.com/DoctorMcKay/node-steamcommunity) (confirmations) and [steam-totp](https://github.com/DoctorMcKay/node-steam-totp) (Steam Guard codes).

## Roadmap

The goal is to grow from an auto-accept bot into a Steam-based donation system for livestreams. None of these features exist yet:

- [ ] 🎮 Choose which games can receive donations
- [ ] 🏆 Donation leaderboard
- [ ] 🔔 Custom livestream notifications
- [ ] 📺 Stream integration (Twitch, YouTube, etc.)
- [ ] 💬 Custom donation messages
- [ ] ⚙️ Configurable donation rules
- [ ] 📊 Donation history and statistics

See [todo.md](todo.md) for the full list.

## License

Licensed under the [MIT NON-AI License](LICENSE): the MIT terms, plus restrictions on using the code to train AI or machine learning models.

This project is not affiliated with Valve or Steam.
