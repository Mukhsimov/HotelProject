# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Java 21 hotel room booking management system (CLI + Telegram bot). No database — data persists to JSON files under `src/main/resources/`. Two entry points:

- **Console UI**: `uz.pdp.frontEnd.ConsoleUi` (primary, interactive CLI)
- **Telegram Bot**: `uz.pdp.frontEnd.bot.Main` (requires a valid bot token)

### Build & run

- **Build**: `mvn compile` or `mvn package`
- **Run Console UI**: `mvn -q exec:java -Dexec.mainClass="uz.pdp.frontEnd.ConsoleUi"` (interactive — requires stdin)
- **Run Telegram Bot**: `mvn -q exec:java -Dexec.mainClass="uz.pdp.frontEnd.bot.Main"` (needs valid Telegram bot token in `MainBotService.java`)
- **No test suite** exists (`src/test/` is absent)
- **No linter** is configured

### Key gotchas

- The `pom.xml` declares a custom dependency `uz.pdp:FileWriterAndLoader:1.0` that is not on Maven Central. The update script installs a stub JAR to the local Maven repo to satisfy this. The project ships its own implementation at `uz.pdp.backend.service.file.FileWriterAndLoader`.
- Pre-seeded test accounts in `src/main/resources/users.json`: Admin (`Admin`/`Admin`) and user (`user`/`user`).
- SMTP credentials and Telegram bot token are hardcoded in source files and likely expired. Email verification during sign-up will fail without valid SMTP credentials.
- The Console UI is interactive (reads from stdin via `Scanner`). Use a tmux session when running from a cloud agent so you can send keystrokes via `tmux send-keys`.
- Booking data is persisted to `src/main/resources/booking.json` inside the source tree (written at runtime).
