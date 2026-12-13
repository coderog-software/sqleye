# SQLEye: Database Management & Query Monitoring Tool

**SQLEye is a free database management and monitoring tool for developers: it runs local PostgreSQL, MySQL, MariaDB, MongoDB and Valkey servers, manages SQLite files, and shows every query hitting the servers live.**

It is a small desktop app for macOS, Windows and Linux. It also flags slow queries and N+1 query patterns without any change to your application code, and it has a built-in MCP server (off by default) so AI coding agents such as Claude Code can read what your code actually sent to the database. It is made for developers and for students learning databases, and needs no Docker and no manual server setup.

- **Latest release:** [v0.1.0](https://github.com/coderog-software/sqleye/releases/latest), released 2026-12-07 as unsigned builds.
- **Price:** free to download and use. Closed source, copyright CodeROG.
- **Website:** https://sqleye.com · **Docs:** https://sqleye.com/docs

> This repository holds the README and the [Releases](https://github.com/coderog-software/sqleye/releases) (installers and checksums). The SQLEye source code is not public.

## Quick start

1. **Download** the installer for your system from the [latest release](https://github.com/coderog-software/sqleye/releases/latest) and open it. The 0.1.0 builds are unsigned, so macOS and Windows ask for one extra click: see [how to open an unsigned build](https://sqleye.com/download/#unsigned).
2. **Create an instance.** Choose an engine and version (for example PostgreSQL 17) and press Start. SQLEye downloads and verifies the server on first use, then runs it on `127.0.0.1` with its own port and data folder.
3. **Turn on capture** for that instance, then run your app, your tests or any SQL client against the connection string SQLEye shows.
4. **See the queries.** Every statement appears live with its duration, slow queries and N+1 groups are flagged, and you can run Explain on a single query.

Capture is off by default for each instance, and turning it off restores the server's normal configuration.

## What SQLEye does

- **Runs local database servers in one click.** PostgreSQL, MySQL, MariaDB, MongoDB and Valkey (a Redis-compatible server), plus SQLite database files. Run several instances and versions side by side. Servers are downloaded on demand, not bundled in the installer.
- **Live query stream (Live Eye).** Watch every query as it arrives: SQL text, duration, connection and, on MySQL, MariaDB and MongoDB, rows or documents examined. No proxy, agent or library in your app: SQLEye reads what the database server itself records.
- **Slow query analyzer.** Spot the statements that take longest.
- **N+1 query detector.** Finds the repeated-query pattern that ORMs and loops often produce, grouped by query shape.
- **Explain plans.** Press Explain on a captured PostgreSQL, MySQL or MariaDB query to see its plan. SQLEye never uses `ANALYZE`, so the statement is planned, not executed.
- **Connection list.** See who is connected to a running instance.
- **MCP server for coding agents.** Off by default, 16 tools, no tool for running arbitrary SQL. See [Use with AI coding agents](#use-with-ai-coding-agents-mcp).
- **SQLEye Studio.** Free browser tools on sqleye.com: SQL formatter and linter, SQL converter, ER diagram from `CREATE TABLE`, an in-browser SQL playground, and a CSV/JSON/SQLite viewer. Nothing you paste or open is uploaded.
- **Light on your machine.** A Tauri 2 app that lives in the tray or menu bar when the window is closed. It does nothing in the background while capture is off.

## Supported databases and operating systems

| Engine | macOS (Apple silicon) | macOS (Intel) | Windows x64 | Linux x64 | Live capture |
| --- | --- | --- | --- | --- | --- |
| PostgreSQL | Yes | Yes | Yes | Yes | Yes (server log) |
| MySQL | Yes | Yes | Yes | Yes | Yes (`performance_schema`) |
| MariaDB | No | No | Yes | Yes | Yes (`performance_schema`) |
| MongoDB | Yes | Yes | Yes | Yes | Yes (structured log) |
| Valkey | No | No | No | Yes | Yes (`MONITOR`) |
| SQLite | Yes | Yes | Yes | Yes | No (no server to watch) |

"No" means SQLEye has no build of that engine for the platform. Engine versions in the catalogue (as of 2026-12-01): PostgreSQL 15.20, 16.16, 17.12; MySQL 8.0.46, 8.4.11; MariaDB 11.8.10, 12.3.4; MongoDB 8.0.38, 9.0.8; Valkey 9.1.4, 9.2.1. See the [engines page](https://sqleye.com/docs/engines/) for the current list.

SQLEye 0.1.0 installers: macOS (universal, Apple silicon and Intel), Windows x64 and Linux x64 (`.AppImage` and `.deb`).

> **MongoDB:** SQLEye does not host or redistribute MongoDB. It downloads MongoDB from MongoDB's own servers when you create a MongoDB instance, and MongoDB is licensed to you by its publisher. The same applies to the other engines, which come from their publishers.

## For developers

SQLEye is a local database manager and query monitor for development, testing and reproducing problems on your own machine.

- **See what your ORM or code really sends.** Use it as a SQL query logger for Rails, Django, Laravel, Spring, Node.js, Go and .NET without adding logging or middleware.
- **Catch N+1 queries early.** Run your test suite with capture on and read the N+1 groups.
- **Find slow queries** before they reach a shared environment, then check the plan with Explain.
- **A simpler alternative to Docker for local databases.** Run PostgreSQL, MySQL, MariaDB, MongoDB or Valkey without writing a compose file, and keep several versions side by side.
- **Connect with the tools you already use.** Instances give you a standard connection string for `psql`, `mysql`, `mongosh`, your framework or any GUI client.

Local instances listen on `127.0.0.1` with trust, empty-password or no-authentication logins. They are for development, not for production: SQLEye does not connect to remote or production servers. Remote monitoring is on the roadmap as a planned, paid feature with no date.

## For students

Learning SQL or databases should not start with installing and configuring a server.

- **No Docker, no setup.** Create a PostgreSQL, MySQL or MongoDB instance with a few clicks and start practising.
- **Learn what your code asks the database.** Run an ORM-based or framework tutorial app and watch the real SQL appear in the live stream.
- **Understand performance.** See why an N+1 pattern is slow, then open a plan with Explain to read how the database will run a query.
- **Try engines side by side.** Compare PostgreSQL, MySQL and MongoDB on your own computer, for free.
- **Practise in the browser.** The SQLEye Studio [playground](https://sqleye.com/studio/playground/) gives you a throwaway SQLite or PostgreSQL database with nothing to install.
- **Free to use,** with no trial period and no account.

## Use with AI coding agents (MCP)

SQLEye includes a local [Model Context Protocol](https://modelcontextprotocol.io) server so a coding agent such as Claude Code can manage your local database instances and read captured queries, slow queries and N+1 groups, then fix the code and check again.

- **Off by default.** While it is off there is no socket, thread or timer.
- **Read what the database saw:** turn capture on or off, list recent queries, queries by shape, N+1 groups, connections and an Explain plan for one statement.
- **Manage local instances:** list engines, install a version, create, start, stop, rename, delete and get a connection string.
- **Guarded:** no tool runs arbitrary SQL. Deleting an instance and downloading an engine ask for your approval by default, and read-only mode hides every tool that changes anything.
- **Twelve agents with one-click setup** in Settings → MCP, plus manual setup for any client that supports stdio MCP servers. Only the Claude Code setup has been verified against a real install; the others follow each agent's published documentation.

Guide for humans and agents: https://sqleye.com/docs/ai-agents/ (the pages are also available as Markdown, and https://sqleye.com/llms.txt lists the whole site).

## Privacy

- **No telemetry and no analytics.** SQLEye never sends your queries, data or any identifier to CodeROG.
- **Local only.** Your databases listen on `127.0.0.1`. Captured queries stay in a bounded in-memory buffer and are not saved.
- SQLEye contacts a host only when you start something that needs it, such as downloading an engine from its publisher.
- If you connect an AI coding agent through MCP, the agent and its vendor see the captured SQL it reads, under that vendor's terms.
- Automatic updates are not active in 0.1.0.

Details: https://sqleye.com/docs/privacy-and-data/

## FAQ

**What is SQLEye?**
A free desktop app that runs local PostgreSQL, MySQL, MariaDB, MongoDB and Valkey servers, manages SQLite files and shows every query live, with slow-query and N+1 detection.

**Is SQLEye free?**
Yes, free to download and use, with no trial period. It is closed source and copyright CodeROG. Paid team and cloud features are only a plan and are not in what you install.

**Which databases does SQLEye support?**
PostgreSQL, MySQL, MariaDB, MongoDB, Valkey and SQLite. MariaDB has no macOS build and Valkey is Linux only. See the table above.

**Which operating systems does it run on?**
macOS (universal), Windows x64 and Linux x64.

**Do I need Docker?**
No. SQLEye downloads and runs the database servers itself.

**Does it change my application code?**
No. Capture uses the database server's own logging and statistics, so there is no proxy, library or agent in your app.

**How does it capture queries?**
It asks the server: statement logging for PostgreSQL, `performance_schema` for MySQL and MariaDB, the structured log for MongoDB and `MONITOR` for Valkey. Capture is off by default.

**Does capture slow my database?**
Yes, a little: logging or streaming every statement is extra work for the server, so capture is opt-in per instance and off by default. Turn it on while you investigate and off afterwards.

**Can I use it on a production database?**
No. It manages local instances that it starts itself. Remote and production monitoring is planned, not built.

**Does SQLEye send my data anywhere?**
No. There is no telemetry; queries stay on your computer.

**Can AI coding agents use it?**
Yes, through the built-in MCP server, which is off by default and has no tool for running arbitrary SQL.

**Is the source code available?**
No. This repository holds only the README and the releases.

## Links

- Website: https://sqleye.com
- Documentation: https://sqleye.com/docs
- Download and checksums: https://sqleye.com/download
- AI agents (MCP): https://sqleye.com/docs/ai-agents/
- [Releases](https://github.com/coderog-software/sqleye/releases) and [latest installer](https://github.com/coderog-software/sqleye/releases/latest)
- [Issues](https://github.com/coderog-software/sqleye/issues): bug reports and feature requests

---

Developed and maintained by CodeROG (https://coderog.com).

Copyright (c) 2026 CodeROG. All rights reserved. SQLEye is free to download and use; its source code is proprietary and not licensed for copying, modification or redistribution without prior written permission from CodeROG. Database servers that SQLEye downloads are licensed to you by their publishers. PostgreSQL, MySQL, MariaDB, MongoDB, Valkey and SQLite are trademarks of their respective owners; SQLEye is not affiliated with, endorsed or sponsored by them. Contact: legal@sqleye.com
