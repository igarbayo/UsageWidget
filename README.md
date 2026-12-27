# UsageWidget

An iPhone widget that shows how much you have used of the limits of up to four AI accounts: Claude, Codex, GitHub Copilot and Antigravity.

[Leer en español](README.es.md)

![The widget in its three sizes with two and four accounts](docs/widget-en.png)

*Simulated picture with example data.*

The clock is the current session, and the calendar is the week or the month. Below each number is the time it resets. Orange starts at 70% and red at 90%.

## How it works

```mermaid
flowchart LR
  C[Claude, Codex and Copilot] -->|every 15 minutes| S[usage.py on your server]
  A[Antigravity] -->|by hand| S
  S --> J[usage.json in a secret folder]
  J -->|HTTPS| W[Scriptable widget]
```

The server keeps your sign-ins. The iPhone only downloads a file of about 1 KB with names, percentages and reset times.

## What you need

**A machine that is always on**, with:
- Linux or macOS, Python 3.8 or later and cron. There are no Python packages to install.
- A web server that already serves a folder over HTTPS.
- The command line tool of each provider you use, signed in (see the next section).

**An iPhone** with iOS 17 or later and [Scriptable](https://apps.apple.com/app/id1405459188), version 1.8 or later. The clear background needs iOS 27.2.

## Providers

| Provider | How it is read | Status |
|---|---|---|
| Claude | `claude -p /usage`, which does not call the model | Tested with real accounts |
| Codex | `codex app-server` | **Untested** with a real account |
| Copilot | GitHub billing API | **Untested** with a real account |
| Antigravity | You import it by hand | Reading format tested |

**Claude.** Sign in once per account, each in its own folder:

```bash
CLAUDE_CONFIG_DIR=~/.claude-work claude
```

**Codex.** The folder must exist before you sign in:

```bash
mkdir -p ~/.codex-work
CODEX_HOME=~/.codex-work codex login --device-auth
```

**Copilot.** Create a [fine-grained token](https://github.com/settings/personal-access-tokens/new) with the user permission **Plan: read**. GitHub gives the requests used, not a percentage, so the setup also asks for the monthly requests in your plan.

**Antigravity.** Google staff say that [querying it automatically is not supported on personal plans](https://discuss.ai.google.dev/t/203369) and carries a risk for the account, so this project never does it. When you want to update it, run this on the computer where you use it:

```bash
agy -p /usage --output-format json | ssh you@your-server 'python3 ~/UsageWidget/usage.py import "Google"'
```

`Google` is the name you gave the account. In Git Bash on Windows, put `MSYS_NO_PATHCONV=1` before `agy`. Without it, `/usage` turns into a path and is sent to the model as a question.

## Install

On the server:

```bash
git clone https://github.com/igarbayo/UsageWidget.git ~/UsageWidget
cd ~/UsageWidget
python3 configure.py
```

It asks for the accounts, the folder and its public address. Then it takes a first reading, adds one line to your crontab and prints a link. Open that link on your iPhone and follow the steps: the page and the script are already filled in with your data.

If you use Caddy, this is enough to serve the folder:

```
files.example.com {
    root * /srv/files
    file_server
}
```

Do not turn on directory listing (`browse`): the folder name is what keeps the link private.

## Change things

Everything is in `~/.config/usage-widget/config.json`:

```json
{
  "language": "en",
  "accounts": [
    { "name": "Work", "provider": "claude", "home": "~/.claude-work" },
    { "name": "Codex", "provider": "codex", "home": "~/.codex-work" },
    { "name": "Copilot", "provider": "copilot", "username": "octocat", "quota": 300,
      "token_file": "~/.config/usage-widget/copilot-3.token" }
  ],
  "output_dir": "/srv/files/SECRET",
  "url": "https://files.example.com/SECRET/"
}
```

- Changes in the accounts reach the iPhone after the next reading.
- After changing the language or the address, run `python3 configure.py --generate` and copy the script again.
- To show only some accounts in a widget, write their names in its *Parameter* field, for example `Work, Codex`.

## Privacy

Anyone with the link can see your account names and percentages, so do not share it. Tokens and sign-ins stay on the server and are never written to the public folder.

## If something fails

| What you see | What to do |
|---|---|
| A crossed-out cloud | The reading is more than one hour old. Look at `~/.config/usage-widget/last-error.log` |
| A dash instead of a number | There is no reading yet, or the last one is too old to trust |
| No connection | Open `usage.json` at your link. If it does not load, check the web server |
| Update Scriptable | The rings need version 1.8 or later |
| It works by hand but not with cron | Run `python3 usage.py`, then check that the provider's tool is in `~/.local/bin` or `/usr/local/bin` |

iOS decides when a widget refreshes. It can take longer than 15 minutes.

## Tests

```bash
python3 -m unittest discover -s tests
```

**Tested**
- On an iPhone 13 with iOS 27.2.1 and a real server: the earlier version this project comes from, with two Claude accounts, the medium widget and a plain background.
- The full setup, in a clean Linux container with Python 3.12 and a stand-in for the `claude` command.
- The reader with a real Claude account, on Windows. On Windows only the reader works; use WSL for the setup.

**Not tested yet**
- This version of the widget on an iPhone. The other sizes, other numbers of accounts, the Lock Screen and the clear background have only been simulated.
- `configure.py` on a real server.
- Codex and Copilot with a real account, the Antigravity command over SSH, macOS, and Python versions before 3.12.

## License

[MIT](LICENSE). This project is not affiliated with Anthropic, OpenAI, GitHub, Google or Apple. Questions and bugs go in [Issues](https://github.com/igarbayo/UsageWidget/issues).
