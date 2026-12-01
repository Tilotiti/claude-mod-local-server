# local-server

The Symfony server (CLI or `php -S`) of the session's folder, above the prompt: its address,
Docker services, Messenger workers, logged errors and git state. The mod draws nothing outside a
Symfony project.

Its sibling, [heroku-pipeline](https://github.com/Tilotiti/claude-mod-heroku-pipeline), shows the
repository's Heroku pipeline. With both installed, the local server sits above the pipeline, in the
same style.

## Install

At the prompt of a terminal session:

```
/plugin install local-server --marketplace Tilotiti/claude-mod-local-server
```

From a shell:

```bash
claude plugin install local-server --marketplace Tilotiti/claude-mod-local-server
```

In the desktop app, where `/plugin` does not run: click + next to the prompt box, then Plugins,
Add marketplace with `Tilotiti/claude-mod-local-server`, then Add plugin.

## Start, stop, take over

“Start” wakes Docker Desktop when `bin/server` needs it, runs `bin/server`, then stays on
“Starting…” until the site answers with its services and workers. After 3 minutes the row says
“Incomplete start” and names what is missing. A project whose Messenger queues nothing
(`sync://`) expects no worker. The mod starts no worker itself: `bin/server` does. Without a
`bin/server`, “Start” runs `symfony server:start -d`.

When another folder holds the port that `.env*` names in `SERVER_PORT`, the row names it before
you press anything. “Take over” asks for a confirmation, stops that folder's server, then starts
yours. It ends that folder's `bin/server`, `symfony` or `php -S` server and nothing else.

A click on “Server” opens the session's folder. “Errors” puts the latest logged errors in the
prompt box without sending them.

## Requirements

- macOS (the mod uses `open`, `lsof` and `pgrep`).
- Claude Code with mods; built and tested on 2.1.331.
- The Symfony CLI; Docker when the project uses it.

## What it touches

It reads git, Docker, the processes of your computer and the project's logs. It changes something
only on your press: start, stop or take over the server.

Links open in Google Chrome, or in the default browser without it.

## License

MIT
