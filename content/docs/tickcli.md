+++
title = "Tickcli"
description = "Command-line client for Tickbuddy"
weight = 2
+++

This page describes Tickcli 0.4.0, released 18 December 2026.

## NAME

`tickcli` - the command-line client for Tickbuddy, the daily habit and event tracker for Nextcloud. Pronounced "tickly".

## SYNOPSIS

```
tickcli [-d date] [--private] [--archived]
tickcli login <url> [--paste] [--qr] [--insecure-http]
tickcli logout [--local]
tickcli status

tickcli tick <track> [-d date] [note options]
tickcli untick <track> [-d date] [note options]
tickcli set <track> <value> [-d date] [note options]
tickcli add <track> [n] [-d date] [note options]
tickcli note <track> (<text> [--append [--force-duplicate]] | --clear) [-d date]

tickcli tracks [--private] [--archived]
tickcli ticks [track] [-d date | --from date [--to date] | --year YYYY]
tickcli week [--private]
tickcli notes [--from date] [--to date]
tickcli stats [track] [--from date] [--to date] [--year YYYY]
tickcli goals [track] [--needed | --needed-at-start]
tickcli export [--private]

tickcli help [command]
tickcli --version
```

The note options are `--note text [--append [--force-duplicate]]` or `--append-note text [--force-duplicate]`.

## DESCRIPTION

Tickcli reads and writes your Tickbuddy tracks from the command line. Use it from scripts, cron jobs and home automation to log what happens ("nightly backup finished"), or instead of the web app or Tickdroid when you're at a terminal. It is also the building block of TickLLMe, which signs in with the same credentials.

Run without a command, Tickcli shows today's tracks with their values and notes.

### Tracks

Name a track by its exact name, ignoring case (`exercise` for "Exercise"), or by its id as `#n` (`#12`). `tickcli tracks` lists the ids. When you're at a terminal, a unique prefix also works (`cups` for "Cups of coffee"). Scripts always need the full name or the id, so a new track can never be hit by accident. Quote a name with spaces: `"Nightly backup"`.

Archived and private tracks can always be named directly. Lists leave them out unless you add `--archived` or `--private`.

Tickbuddy has four types of track, and each takes its own commands:

- **Yes/No:** `tick` and `untick`.
- **Counter:** a whole number. `set` sets it and `add` adds to it.
- **Number:** a reading such as 10.4 km, with the track's unit and decimal places. `set` sets it.
- **Choice:** one of the track's options, such as Happy. `set` sets it.

Using the wrong command for a track's type is bad usage (exit status 2). `tickcli tracks` shows each number track's unit and decimal places and each choice track's options.

### Dates

Most commands work on today, the machine's local date, not the server's. Use `-d` to choose another day:

- `YYYY-MM-DD`, such as `2026-11-23`
- `today` or `yesterday`
- `-N` for N days ago, such as `-2`

The same forms work for `--from` and `--to`. A day in the future is refused.

### Numbers and choices

- A number uses a point as the decimal separator and no grouping: `10.4`, not `10,4` or `1,204.5`.
- The server rounds a number to the track's decimal places, half away from zero. On a track with 1 decimal place, `tickcli set Run 10.46` stores 10.5. Tickcli shows the value the server stored.
- A number below 0 needs a track that allows negative values. `tickcli tracks` says which do.
- A choice's option is its label, ignoring case (`happy`), or `'#2'` for the second option. Quote `'#2'`, since `#` starts a comment in a shell. A bare `2` is always a label, never a place.
- `""` clears a number or choice day. An empty variable in a script does the same: `tickcli set Run "$km"` with `$km` empty leaves Run without a value rather than failing.

### Notes

Each track can have a note for each day, of up to 500 characters. `tick`, `untick`, `set` and `add` can set the note in the same request, and `note` sets it on its own.

- `--note text` replaces the day's note. `--note ""` deletes it.
- `--append-note text`, or `--note text --append`, adds the text to the note on a new line instead.
- When appending, text the note already holds is skipped, so running the same command again changes nothing. `--force-duplicate` appends it anyway.

### Goals

A track can have a goal: a target it should meet in each period, such as "At least 3 times per week" or "At most 30 per week". Each period is met or missed, and a goal streak counts the periods met in a row, in the goal's unit ("3-week goal streak"). "Streak" alone means days.

A goal's next period can also start when the goal is met, such as "At least 1 time within 10 days". The period then ends on the day the goal is met, and the next starts the day after. A goal not met in time is overdue until it is met, and its period counts as missed. Its goal streak counts periods ("3-period goal streak"). These goals need a server with the feature flag `goalsUntilMet`.

The today view, `tracks`, `week` and `stats` show goals, and `goals` lists them. Goals are set and changed in Tickbuddy on the web or in Tickdroid. They need a server with goals (feature flag `goals`).

### Retries

A request that is safe to repeat is retried up to 3 times, after 1, 2 and 4 seconds, when the server can't be reached. `--retries n` changes how many times. Two kinds of request could log the same thing twice if the server got the first one and only the answer was lost:

- `add`.
- An append with `--force-duplicate`.

A server that recognises retries (feature flag `idempotencyKey`) answers a retry of these with its first answer, so Tickcli retries them too. On a server without it they are never retried: when `add` fails with exit status 5, check with `tickcli` before adding again.

### Installation

Download the binary for your system from the [releases page](https://github.com/martinhammer/tickcli/releases), make it executable and put it on your `PATH`. Binaries are published for Linux (amd64, arm64, armv7), macOS (amd64, arm64) and Windows (amd64). With Go installed, you can instead run:

```
go install github.com/martinhammer/tickcli/cmd/tickcli@latest
```

macOS may block the downloaded binary because it isn't signed. Run `xattr -d com.apple.quarantine tickcli` once, or allow it under System Settings → Privacy & Security.

## COMMANDS

### tickcli

Show today's tracks with their values and notes. Use `-d` for another day, and `--private` and `--archived` to include those tracks.

At a terminal, a track with a goal adds its goal line, as on Tickbuddy's Today: `◎ At least 3 times per week · 1 of 3 this week · Needed today · 3-week goal streak`. The goal line is always today's, even with `-d`. Piped and `--json` output don't change.

### login *url*

Sign in to a Nextcloud that has Tickbuddy. A URL without a scheme gets `https://`. Plain `http://` is refused except for `localhost` and private addresses.

By default, Tickcli uses Nextcloud's [Login Flow v2](https://docs.nextcloud.com/server/stable/developer_manual/client_apis/LoginFlow/index.html#login-flow-v2). It prints a link: open it in a browser, sign in and grant access. Nextcloud then creates an app password named "Tickcli on *hostname*".

- `--paste`: type a user and an app password you created yourself, instead of opening a link. Use an **app password**, never your account password. When standard input isn't a terminal, the user and the app password are read as two lines from it.
- `--qr`: also show the link as a QR code, to sign in from a phone.
- `--insecure-http`: allow plain `http://` to a public address.

Tickcli stores the credentials in the system keychain when there is one, otherwise in an encrypted file (see FILES), and says which it used. Only one account is signed in at a time.

### logout

Forget the stored credentials. If Tickcli created the app password through `login`, it also revokes it on the server. An app password you pasted is forgotten but not revoked: remove it in Nextcloud under Settings → Security → Devices & sessions if nothing else uses it.

- `--local`: only forget the credentials, without revoking the app password.

`logout` doesn't touch the `TICKBUDDY_*` environment variables. When they are set, it still forgets what is stored and reminds you that Tickcli keeps using them.

### status

Show who is signed in, at which server, the Tickbuddy version, and where the credentials come from. If the server lacks features Tickcli uses, `status` lists them by their feature flag, such as `goals` or `idempotencyKey`, and says what that affects.

```
$ tickcli status
Signed in as martin at https://cloud.example.com · Tickbuddy 3.4.0 · credentials in keychain
```

### tick *track*, untick *track*

Tick or untick a Yes/No track on a day (default: today). Both take the note options.

### set *track* *value*

Set a track's value on a day (default: today). Takes the note options.

- **Counter:** a whole number. `0` removes the count.
- **Number:** a number such as `10.4` or `-1.5`. The server rounds it to the track's decimal places.
- **Choice:** an option's label, ignoring case, or `'#2'` for the second option.

`""` clears a number or choice day.

### add *track* [*n*]

Add *n* (default 1) to a counter. A negative *n* takes away, never going below 0: `tickcli add coffee -2`. Takes the note options.

`add` is for counters only. To add to a number track, read the day with `tickcli ticks` and set the new total with `tickcli set`. `add` is retried only on a server that recognises retries (see Retries).

### note *track* *text*

Set or replace a day's note, on a track of any type.

- `--append`: add the text to the note on a new line instead, unless the note already holds it.
- `--force-duplicate`: with `--append`, append the text even if the note already holds it.
- `--clear`: delete the note, instead of giving a text.

### tracks

List tracks with their ids and types, each number track's unit and decimal places, each choice track's options, and each track's goal. `--archived` and `--private` add those tracks. With `--json`, a track with a goal adds `goal`.

### ticks [*track*]

Show a track's value on a day (default: today), or on every day of a range:

- `--from date`: the first day of the range. The range runs to today, or to `--to`.
- `--to date`: the last day of the range. Needs `--from`.
- `--year YYYY`: 1 January to 31 December of that year, up to today in the current year.

`-d` and a range can't be combined. Every day in the range is listed: an unticked day as `no` or `0`, and a number or choice day without a value as `·` (an empty field when piped).

Without a track, `ticks` shows the tracks of the today view for each day. `--private` and `--archived` add those tracks.

### week

Show the last 7 days of every track, today first, with the current streak or break. At a terminal, each day's column is 2 characters wide, or wide enough for the longest number when a number or choice track is shown. Longer choice labels are cut. Piped and with `--json`, every value is in full.

At a terminal, `◎` after a track's name marks a goal, in bold when the goal needs a tick today or is overdue.

### notes

List the notes of the last 7 days, or of a range:

- `--from date`: the first day. Default: 6 days before `--to`.
- `--to date`: the last day. Default: today.

### stats [*track*]

Show the statistics Tickbuddy shows on Analytics: the total, the weekly mean, the last 7 days against the previous 7, the current streak or break, and the longest streak and break. Without a track, it shows them for every track.

By default the statistics cover all time. To cover a period, use `--from` and `--to` (either alone), or `--year`, but not both:

- `--from date`: the first day of the period. Default: the first tick. `--from -30` is the last 30 days and today.
- `--to date`: the last day of the period. Default: today.
- `--year YYYY`: 1 January to 31 December of that year.

For a period, "Last 7 days" and "Previous 7" are the period's last two weeks. A period that ended before today shows its streak or break as of its last day, labelled "At the end". A period needs a server with period statistics (feature flag `statsPeriod`).

On number and choice tracks, every count is a count of days with an entry.

With a track that has a goal, `stats` adds the Goal section, as on Analytics: the goal and when it started, the periods met ("Weeks met: 9 of 13"), and the current and longest goal streak, in the goal's unit. For a period that ended before today, the goal streak is the one at its end. Piped, the goal adds the fields `goal`, `goalState`, `periodsMet`, `periodsEvaluated`, `goalCurrent` and `longestGoalStreak`. With `--json`, `goals` holds Tickbuddy's answer as it came.

### goals [*track*]

List every track with a goal and how its goal stands today: the goal, the progress in the open period, the state ("Needed today", "Met this week", "3 days overdue", …) and the goal streak, as Tickbuddy's Today shows them.

- `--needed`: only the goals that still need a tick today, overdue ones included. A goal ticked this morning drops out.
- `--needed-at-start`: only the goals that needed a tick when the day began, as the "Needed today" filter on the web. A goal ticked this morning stays, reading "Met today".

Either way the exit status is 0, also when no goal is listed. `--private` and `--archived` add those tracks.

With a track, `goals` shows its Goal tab: the current goal, when it started, the open period, how it stands, and the earlier goals with the periods each one met. A track can't be combined with `--needed` or `--needed-at-start`.

### export

Write the server's JSON export to standard output, unchanged. It is the same file as an export from Tickbuddy's settings, so it works as a backup: `tickcli export > backup.json`. `--private` includes private tracks. A backup with goals, imported into a server without goals, loses its goals without an error.

### help [*command*]

Show help for Tickcli or for one command. `tickcli command --help` does the same.

## OPTIONS

These options work with every command, wherever they apply.

- `-d` *date*, `--date` *date*: the day to read or write. Default: today. See Dates.
- `--json`: write JSON instead of text. See OUTPUT.
- `--numeric`: show a choice by its place instead of its label (`2` for Happy), and Yes/No days as `1` and `0`. Applies to the today view, `ticks`, `week` and `set`. `--json` output doesn't change.
- `--private`: include private tracks in lists.
- `--archived`: include archived tracks in lists.
- `--retries` *n*: how many times to retry a safe request when the server can't be reached. Default: 3.
- `-h`, `--help`: show help.
- `-v`, `--version`: show Tickcli's version.

Options can come before or after the arguments: `tickcli tick exercise --json`. A bare negative number is read as a value, not an option, so `tickcli add coffee -2` and `tickcli set "Greenhouse low" -1.5` work.

## OUTPUT

Tickcli writes in one of three ways.

- **At a terminal:** formatted, in colour. Set `NO_COLOR` (any value) or `TERM=dumb` to turn colour off.
- **Piped:** tab-separated lines, with dates as `YYYY-MM-DD`. A write prints nothing when it succeeds, so a script's log stays quiet.
- **With `--json`:** JSON, on every command.

Errors always go to standard error, as `tickcli: message`, or with `--json` as `{"error": "message", "code": n}`, where `n` is the exit status.

### Piped `ticks`

Each line is the date, the track, the value, and the note if there is one, oldest day first. The value is:

- `yes` or `no` on a Yes/No track (`1` or `0` with `--numeric`)
- the count on a counter
- the number on a number track, at the track's decimal places and without the unit (`10.4`)
- the option's label on a choice track (its place with `--numeric`)
- an empty field on a number or choice day without a value

### Piped `goals`

Each line is one goal, in journal order: the track, the goal, the state (Tickbuddy's name for it, such as `neededToday` or `met`), the progress, what remains, the days left, the open period's first and last day, the goal streak in periods (`streak 3`, `break 1` or `none`), the periods met and the periods evaluated. Amounts on a number track are at its decimal places, without the unit. On a goal whose next period starts when it's met, the last day is the expected one. A field without a value is empty, and so are the goal and the state of a goal Tickcli can't read.

```
Exercise	At least 3 times per week	met	3	0	4	2026-12-07	2026-12-13	streak 3	9	13
```

### JSON from `ticks`

```json
{"from": "2026-11-17", "to": "2026-11-23",
 "tracks": [{"track": "Run", "trackId": 4, "type": "number",
             "days": [{"date": "2026-11-23", "value": 10.4, "unit": "km", "note": "Easy pace"}]}]}
```

Every day of the range is listed, even for a single day. `note` appears only when there is one. A number day adds `unit` and gives the value exactly as stored; a choice day gives the option's place as `value` and adds its `label`.

### JSON from a write

`tick`, `untick`, `set` and `add` answer with `{"track", "trackId", "date", "value"}`. The `value` is:

- `true` or `false` on a Yes/No track
- the count on a counter
- the stored number on a number track, with `unit` when the track has one
- the option's place on a choice track, with its `label`
- `null` after clearing a day

When the command set or appended a note, `note` holds the whole note afterwards.

## ENVIRONMENT

`TICKBUDDY_URL`, `TICKBUDDY_USER`, `TICKBUDDY_APP_PASSWORD`
: The server, the user and an app password. When all three are set, Tickcli uses them instead of stored credentials, and stores nothing. Use them for containers and CI, or to reach another account for one run.

`NO_COLOR`
: Any value turns colour off.

`TERM`
: `dumb` turns colour off.

`XDG_CONFIG_HOME`
: Where the credentials file is kept, when Tickcli uses one. Default: `~/.config`.

## FILES

Tickcli looks for credentials in this order:

1. The `TICKBUDDY_*` environment variables.
2. The system keychain: Keychain on macOS, Credential Manager on Windows, and the Secret Service (GNOME Keyring, KWallet) on Linux desktops.
3. The file `~/.config/tickcli/credentials` (or `$XDG_CONFIG_HOME/tickcli/credentials`), on Linux and the BSDs when there is no keychain, such as on a headless server.

The file is encrypted. Where per-user `systemd-creds` works (systemd 256 or newer, such as Debian 13 and Ubuntu 24.10 and later), it is encrypted with that, bound to the TPM if there is one and otherwise to a host key only root can read. Elsewhere it is encrypted with a key derived from `/etc/machine-id` and your user id.

The encryption means a copy of the file that leaks, through a backup or a dotfiles repository for example, can't be read on another machine. It does **not** protect against someone who can log in as you on the same machine: they can run Tickcli as you, or derive the same key.

TickLLMe reads the same credentials.

## EXIT STATUS

| Status | Meaning |
|---|---|
| 0 | Success. |
| 1 | Error, including a server too old for the command. |
| 2 | Bad usage: an unknown command or option, wrong arguments, a bad date, the wrong command for the track's type, a value that isn't a number on a number track, an option the choice track doesn't have, or a track of a type this version of Tickcli doesn't know. Nothing was sent. |
| 3 | Not signed in, or the server refused the credentials. |
| 4 | The track wasn't found, or the name matches several tracks. |
| 5 | The server or the network can't be reached. |
| 6 | The track is read-only (archived), so nothing was changed. |

## EXAMPLES

Tick a track, and add to a counter with a note:

```
$ tickcli tick exercise
✓ Exercise · Mon 23 Nov

$ tickcli add coffee 2 --note "one decaf"
Cups of coffee: 5 · Mon 23 Nov  📝 one decaf
```

Set a number and a choice:

```
$ tickcli set run 10.4
Run: 10.4 km · Mon 23 Nov

$ tickcli set "mum's mood" happy
Mum's mood: Happy · Mon 23 Nov
```

Log a nightly backup from cron, with the time it finished as the note:

```
30 2 * * * restic backup /srv && tickcli tick "Nightly backup" --note "$(date +%H:%M)"
```

Log a sensor reading every morning. An empty reading clears the day:

```
0 7 * * * tickcli set "Greenhouse low" "$(read-sensor)"
```

Add each activity's link to the day's note. Running it again for the same activity changes nothing:

```
tickcli tick Exercise --append-note "https://www.strava.com/activities/…"
```

Read values in a script:

```
$ tickcli ticks "Nightly backup" -d yesterday | cut -f3
yes

$ tickcli ticks Exercise --year 2025 --json | jq '[.tracks[].days[] | select(.value)] | length'
212
```

Compare a track year on year:

```
tickcli stats Exercise --year 2025
tickcli stats Exercise --year 2026
```

See how your goals stand today:

```
$ tickcli goals
Exercise        ◎ At least 3 times per week · 1 of 3 this week · Needed today · 3-week goal streak
Cups of coffee  ◎ At most 15 per week · 13 of at most 15 this week · 2 under the limit · 4-week goal streak
Floss           ◎ At least 1 time per day · Met today · 12-day goal streak
```

Get a reminder at 8 in the evening of the goals that still need a tick today:

```
0 20 * * * tickcli goals --needed | cut -f1 | xargs -r -d '\n' notify-send "Still to do today"
```

Handle failures in a script by exit status:

```
tickcli tick "Nightly backup" --note "$(date +%H:%M)"
case $? in
  0) ;;
  5) echo "Tickbuddy unreachable; try again later" >&2 ;;
  6) echo "Nightly backup track is read-only; nothing was recorded" >&2 ;;
  *) echo "tickcli failed" >&2 ;;
esac
```

## SEE ALSO

- [TickLLMe](@/docs/tickllme.md), which uses Tickcli's sign-in
- [API reference](@/docs/api.md)
- [Tickcli on GitHub](https://github.com/martinhammer/tickcli)
