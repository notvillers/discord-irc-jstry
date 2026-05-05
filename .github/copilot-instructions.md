# Copilot Instructions for discord-irc

## Project Overview

discord-irc is a Node.js bot that bridges IRC and Discord channels by relaying messages between them. The project uses Babel for transpilation and follows the Airbnb JavaScript style guide.

## Build, Test, and Lint Commands

- **Build**: `npm run build` - Transpiles ES6+ from `lib/` to `dist/` using Babel
- **Test suite**: `npm test` - Runs linting and coverage tests
- **Linting**: `npm run lint` - Checks code against Airbnb style guide
- **Coverage**: `npm run coverage` - Runs Mocha tests with Istanbul code coverage (requires `NODE_ENV=test`)
- **Single test file**: `npx mocha --require @babel/register test/bot.test.js`
- **Single test case**: `npx mocha --require @babel/register --grep "test case name" test/bot.test.js`
- **Save coverage report**: `npm run save-coverage` - Generates lcov reports

## High-Level Architecture

The bot operates with a clear separation of concerns:

1. **CLI Entry Point** (`cli.js`): Handles command-line argument parsing and loads JSON/JS config files (with comment support)
2. **Bot Class** (`bot.js`): Core messaging logic that manages both Discord and IRC client connections
3. **Discord.js Client**: Manages Discord connections (v12.5.3)
4. **IRC-UPD Client**: Manages IRC connections with advanced options (flood protection, SSL, SASL, encoding)
5. **Formatting** (`formatting.js`): Converts messages between Discord and IRC formats, including emoji handling
6. **Helpers** (`helpers.js`): Creates bot instances from config array, instantiates multiple bots from one config file
7. **Validators** (`validators.js`): Validates channel mappings and configuration fields
8. **Logger** (`logger.js`): Winston logger for bot output

Message flow: IRC → Bot ↔ Discord (bidirectional relaying)

## Key Conventions

### Configuration Structure
- Config is a JSON/JS file containing an array of bot configurations
- Each bot config has required fields: `server`, `nickname`, `channelMapping`, `discordToken`
- Channel mappings use object format: `{ "#discord-channel": "#irc-channel" }` (can use Discord IDs instead of names)
- Optional fields include: `ircOptions`, `format`, `ircNickColor`, `ircNickColors`, `webhooks`, `ignoreUsers`, `commandCharacters`, etc.

### Formatting Patterns
- Pattern syntax: `{$patternName}` (e.g., `{$displayUsername}`, `{$text}`)
- Formatting objects: `format.ircText`, `format.urlAttachment`, `format.discord`, `format.commandPrelude`
- Emoji handling: Uses `emoji.json` for Discord ↔ IRC emoji conversion

### ESLint Configuration
- Extends `airbnb-base` with `@babel/eslint-parser`
- Relaxed rules: `arrow-parens: 0`, `global-require: 0`, `comma-dangle: 0`, `func-names: 0`, `import/prefer-default-export: 0`, `import/no-dynamic-require: 0`, `operator-linebreak: 0`, `implicit-arrow-linebreak: 0`
- Test files run with Mocha environment enabled

### Babel Configuration
- Target: Node.js 12+
- Test environment uses Istanbul plugin for coverage
- Output: `dist/` directory (gitignored)

### Error Handling
- Custom error class `ConfigurationError` for config-related errors
- Required field validation in Bot constructor
- Channel mapping validation before bot instantiation
- Discord.js v12 MESSAGE_UPDATE errors are caught and logged (known discord.js bug) - see `connect()` method in bot.js

### Message Handling & Webhooks
- Bot can relay via webhooks (overrides nicknames/avatars for IRC→Discord)
- Username length constraints for webhooks: 2-32 characters
- Nickname color support (12 default colors) for better IRC readability
- Command character filtering: Messages starting with specified characters (e.g., `!`, `.`) hide username prefix

### Testing Strategy
- Tests use Mocha, Chai, Sinon, and sinon-chai
- Fixtures in `test/fixtures/`
- Stubs in `test/stubs/`
- Test files: `*.test.js` in `test/` directory
- Coverage tracked via Istanbul/nyc

## Known Issues and Workarounds

### Discord.js v12 MESSAGE_UPDATE Bug
The current discord.js version (v12.5.3) has a known bug where MESSAGE_UPDATE events can occasionally fail with `Cannot read properties of undefined (reading 'cache')`. This is a discord.js internal issue that was fixed in later versions.

**Workaround implemented**: The `Bot.connect()` method in `bot.js` wraps the discord client's event emitter to catch and gracefully suppress these MESSAGE_UPDATE errors, logging them as warnings instead of crashing the bot.

If you encounter frequent MESSAGE_UPDATE errors in production, consider:
1. Upgrading discord.js to v13+ (note: this requires updating test stubs due to major API changes)
2. Adding additional discord connection monitoring/recovery logic

## Node.js Requirement

Node.js 12+ required (specified in `engines` field of package.json)
