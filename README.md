# codex-switch

A shell script to manage multiple [Codex](https://github.com/openai/codex) authenticated accounts on the same machine.

## Requirements

- [`jq`](https://stedolan.github.io/jq/) — used to parse `auth.json`
- `codex` CLI available in your `$PATH`

Install `jq` if needed:
```bash
# macOS
brew install jq

# Ubuntu/Debian
sudo apt install jq
```

## Installation

```bash
mv codex-switch.sh ~/.local/bin/codex-switch
chmod +x ~/.local/bin/codex-switch
```

Make sure `~/.local/bin` is in your `$PATH`. Add to your `~/.bashrc` or `~/.zshrc` if not:
```bash
export PATH="$HOME/.local/bin:$PATH"
```

## How it works

Profiles are stored in `~/.codex/` as `<profile>-auth.json` files. Switching a profile copies that file over `~/.codex/auth.json`, which is the active credentials file Codex reads.

The active profile is identified by comparing the `tokens.account_id` field — not the full file contents — so it works correctly even when tokens are refreshed.

### Migrating existing accounts

If you already have `work.json` and `personal.json` in `~/.codex/`, rename them to follow the profile naming convention:

```bash
mv ~/.codex/work.json ~/.codex/work-auth.json
mv ~/.codex/personal.json ~/.codex/personal-auth.json
```

## Usage

```
codex-switch <command> [profile]
```

### Commands

| Command | Description |
|---|---|
| `list` | List all saved profiles, marking the active one |
| `current` | Show which profile is currently active |
| `switch [profile]` | Switch to a profile by name, or pick interactively |
| `add` | Add a new profile via device auth login |

### `list`

Shows all saved profiles with their `account_id`, marking the active one.

```
$ codex-switch list
Available profiles:
  * work (211abe69-...)  ← active
    personal (9fa3c120-...)
```

### `current`

```
$ codex-switch current
Current account: work (211abe69-...)
```

### `switch`

Switch directly by name:
```bash
codex-switch switch personal
```

Or run without a name for an interactive numbered picker:
```
$ codex-switch switch
Available profiles:
  1) personal
  2) work
Choose a profile: 1
Switched to profile: personal
```

### `add`

Walks through adding a brand new profile interactively:

1. If the current `auth.json` is not yet saved as a profile, asks you to name and save it first
2. Asks for a name for the new profile
3. Asks for confirmation before logging out
4. Runs `codex logout`
5. Runs `codex login --device-auth` — complete the device auth flow in your browser
6. Saves the resulting credentials as `<newprofile>-auth.json`

```
$ codex-switch add
Current account (211abe69-...) is not saved as a profile yet.
Enter a name for the current profile: work
Saved current account as profile: work

Enter a name for the new profile: personal
You will be logged out of the current account. Continue? [y/N] y
Running: codex logout
Running: codex login --device-auth
...
New profile 'personal' saved (9fa3c120-...)
```

## File structure

```
~/.codex/
├── auth.json           ← active credentials (read by Codex)
├── work-auth.json      ← saved profile
└── personal-auth.json  ← saved profile
```
