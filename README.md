# Scrubline

Find and mask secrets and personal data in text before it is logged, shared or sent to an AI.

> **Status: early.** Built in the open during the Qodo "Build your software factory" hackathon (Nov–Dec 2026).
> Not published to npm yet. This README only describes what exists and is tested.

## Why

You paste a stack trace into a chat to get help, attach a log to a GitHub issue, or send a user's message to an LLM.
One copied line can carry a live API key, a customer's email or your home folder name. Scrubline replaces those
values with typed, numbered placeholders, so the text still makes sense to a reader or a model:

```text
in:  curl -H "Authorization: token ghp_…" … # contact jane.doe@example.com
out: curl -H "Authorization: token [GITHUB_TOKEN_1]" … # contact [EMAIL_1]
```

The originals stay in a local map, so you can put them back into an AI's answer with `restore`.

## Try it

Requires Node.js 22.12 or later.

```sh
git clone https://github.com/Abdul-Jimoh/scrubline.git
cd scrubline
npm ci
npm run check   # typecheck + all tests; the CLI tests also build dist/
npm run build   # builds dist/ on its own (the library and dist/cli.js)
```

`npx vitest run test/cli.test.ts` runs one test file, and `npx vitest` watches. `--help` on the CLI lists its
options. The package is an ES module (`import`); `require('scrubline')` fails with `ERR_PACKAGE_PATH_NOT_EXPORTED`.

## Usage

### From code

Until the package is on npm, build a clone and install it from its folder: `npm install /path/to/scrubline` in your
project. `npm install github:Abdul-Jimoh/scrubline` doesn't work yet: `dist/` isn't committed, so it installs no code.

```ts
import { scrub, restore } from 'scrubline';

const { text, findings, map } = scrub(logLine);
// text:     the masked text, safe to share
// findings: [{ kind, placeholder, start, end }]; offsets into the input, never the values, so safe to log
// map:      { '[EMAIL_1]': 'jane.doe@…' }; keep it local

const answer = await askModel(text);
console.log(restore(answer, map)); // placeholders in the model's answer become the originals again
```

### A stream

```ts
import { scrubStream } from 'scrubline';

const { text, map } = scrubStream(process.stdin); // any async iterable of strings or UTF-8 bytes
for await (const part of text) process.stdout.write(part);
// map is complete once the stream has been read
```

`scrubStream` masks a log tail or a large file without loading it whole. The output and map are the same as
`scrub` of the whole text, with the two exceptions under Known limits. It holds back the last 128 KiB
(`window` option) until no later character can change how that text is masked, and never cuts inside a match, so a
private key block or a token split across chunks is masked as one value. Bytes are decoded as UTF-8, with a
character split between chunks kept whole. `StreamScrubber` gives the same thing with `push(chunk)` and `end()`,
each returning the text that is ready. The window is at least 64 characters. Memory is about three windows, plus any
single match still open (and a URL still open, from its scheme), plus the map, which grows with the number of
*distinct* values, not with the size of the input. Unlike `scrub`, it does not
return findings.

### From a shell

```sh
npm run build   # until the package is published; builds dist/cli.js
# mask the clipboard before pasting it into a chat, then put the originals back into the answer
pbpaste | node dist/cli.js --map ~/.scrubline/map.json | pbcopy
pbpaste | node dist/cli.js restore --map ~/.scrubline/map.json
```

`pbpaste` and `pbcopy` are macOS; use `xclip -o -selection clipboard` and `xclip -selection clipboard` on Linux, or
`Get-Clipboard` and `Set-Clipboard` in PowerShell. `scrubline` below means `node dist/cli.js` until the package is
published. The map's folder is created if it is missing (mode 0700). The map holds the originals: keep it out of git
and out of synced folders.

`scrubline [file] [--map <file>] [--summary]` masks a file or stdin to stdout; every other byte is left as it was,
also bytes that are not valid UTF-8 (a binary log, a file in another encoding).
`--map` keeps the originals in a JSON file (mode 0600) and adds to it on each run, so a value keeps its placeholder
across pastes. Runs that share a map take turns (a `.lock` file next to it holds the running process's id and start time; a lock left
by a run that was stopped is taken over, and a paused run that lost its lock writes nothing), a symlinked map is written through to its target, and placeholder text you typed yourself is recorded as standing for itself, so no later run gives it a value.
`--summary` prints a count per kind to stderr. `scrubline restore [file] --map <file>` puts the originals back.
Usage and file errors exit with code 2, an unexpected error with 1, and neither shows input text, map values, arguments or file names; a reader that stops early
(`| head`) is not an error. From code, the same is `scrub(text, { map })`.

### Behaviour

- The same value always gets the same placeholder; distinct values of one kind are numbered `_1`, `_2`, ….
- If the input already contains placeholder-shaped text such as `[EMAIL_1]`, numbering skips it, so
  `restore(scrub(x).text, scrub(x).map)` returns `x` exactly.
- With a map from earlier runs (`scrub(x, { map })`, or the CLI's `--map`), a placeholder in the input that is in that
  map stands for its value, so `restore` turns it into the value: a follow-up paste that quotes `[EMAIL_1]` restores
  to the address. A `CARD_NUMBER_JSON` placeholder written in quotes (`"[CARD_NUMBER_JSON_1]"`), as `scrub` writes it,
  restores to the bare number without the quotes.
- Zero runtime dependencies.

## What it detects today

| Kind | Format |
|---|---|
| `PRIVATE_KEY` | PEM and PGP private key blocks, including a truncated block with no end line |
| `JWT` | JSON Web Tokens (`eyJ….….…`) |
| `ANTHROPIC_KEY`, `OPENAI_KEY` | `sk-ant-…`, `sk-…` / `sk-proj-…` |
| `GITHUB_TOKEN`, `GITLAB_TOKEN` | `ghp_`/`gho_`/`ghu_`/`ghs_`/`ghr_`, `github_pat_`, `glpat-` |
| `AWS_KEY` | access key IDs (`AKIA…`, `ASIA…`) |
| `GOOGLE_API_KEY`, `SLACK_TOKEN`, `STRIPE_KEY` | `AIza…`, `xox[abprs]-…`, `sk_live_`/`rk_live_`/`whsec_` |
| `NPM_TOKEN`, `HUGGINGFACE_TOKEN`, `SENDGRID_KEY`, `DIGITALOCEAN_TOKEN`, `TELEGRAM_BOT_TOKEN` | their published formats |
| `URL_PASSWORD` | the password in a URL or connection string (`postgres://app:[URL_PASSWORD_1]@db:5432/prod`); scheme, user, host and path stay readable; a drive letter in a `file:` URL (`file://C:/Users/…`) is not read as a user name and password |
| `HOME_USER` | the user name in a home-directory path: `/Users/…`, `/home/…`, `C:\Users\…` on any drive, also as `C:/Users/…`, JSON-escaped `C:\\Users\\…` and JSON that escapes slashes (`\/home\/…`, `C:\/Users\/…`, as PHP writes it) (`at (/Users/[HOME_USER_1]/app/index.js:3:9)`); the rest of the path stays readable, and shared folders (`Shared`, `Public`, `Default`, `All Users`) are kept |
| `EMAIL` | email addresses (an SSH remote like `git@github.com:…` is kept) |
| `CARD_NUMBER` | payment card numbers: 13 to 19 digits starting with 2 to 6 that pass the Luhn check, as one run or grouped by spaces or dashes the way cards are printed (`4111 1111 …`, Amex `3782 822463 …`), also with two spaces, a tab, a no-break space or a URL-encoded space (`4111+1111+…`, `4111%201111%20…`); numbers that fail the check, such as most order IDs, and millisecond timestamps are kept |
| `CARD_NUMBER_JSON` | a card written as a bare JSON number, the value of an object member: masked as a JSON string, `{"id":"[CARD_NUMBER_JSON_1]"}`, so the document stays valid, and `restore` takes the added quotes away again |

Keys are found at token boundaries: after whitespace, punctuation, `_` or quotes; after an escape (`\n`, `\t`,
`\uXXXX`), a URL-encoded byte (`%3D`, `%20`) or an ANSI colour code; and in Telegram's `…/bot<token>/…` URLs.
A complete private key block (BEGIN to END) is masked whatever its armour lines hold. A scrubbed JSON document
stays valid JSON: a card stored as a number becomes a string (`CARD_NUMBER_JSON`), no mask starts inside an escape,
and a mask right after a lone backslash (`DOMAIN\jane@…`) takes that backslash with it. A mask that starts on an
escape letter or an escape takes the whole run of backslashes before it: `\n` + `pm_…`, `\r@a.co`, `\u0072@a.co`. Where the run could be a path separator or an inner `\n`, the
rule is that the output stays decodable at every layer of JSON inside JSON, and `restore` gives the run back
exactly: `C:\\npm_…` becomes `C:[NPM_TOKEN_1]` (issues #21 and #24). A local part may hold `\uXXXX`
escapes for its own characters (`x\u0072@a.co` is `xr@a.co`), and the whole address is masked. One exception is under
Known limits.

A home path is found only where a path starts: `/Users` or `/home` after whitespace, punctuation, a quote, an escape
or `file://` (in any case), not inside another path (`/opt/home/x`, `foo/Users/x`); a drive letter not glued to a
letter or digit, with `Users` in any case. The name runs to the next separator, whitespace, quote, `:` or the end of
the text, and a dot that ends a sentence is left out; in JSON, a letter written as `\uXXXX` (ASCII or not) is part of
it. The same name gets the same placeholder in every form of path. A Windows separator is kept outside the mask.

Planned, not built yet, each an issue in the [backlog](https://github.com/Abdul-Jimoh/scrubline/issues): labelled
secrets (`password=…`), phone numbers, IP addresses, high-entropy strings and custom rules. The CLI does
not stream yet: it reads its whole input.

## Known limits

- A key glued to a letter or digit on either side (`xAKIA…`), other than in the cases above, is not treated as a key.
- About one in ten numbers of 13 to 19 digits starting with 2 to 6 passes the Luhn check by chance, so some order IDs
  and account numbers are masked as `CARD_NUMBER`; where two such readings overlap in one run of digits, both are
  masked as one. A card glued to a letter (`x4111…`) or to other digits (one run of more than 19 digits), written
  with mixed separators (`4111-1111 1111-…`), grouped in a way no card network prints (a first group other than four
  digits, or a later group shorter than three or longer than six: `41 1111 1111 …`), with its digits as JSON `\uXXXX`
  escapes, with a tab or no-break space between groups escaped more than three layers of JSON deep, or starting with
  1, 7, 8 or 9 (some airline and fuel cards) is not masked. A card that is a bare JSON
  number other than an object member's value (an array element, or a number with a fraction or a minus sign), more
  than six layers of JSON deep, or with more than eight whitespace characters before it or more than 32 after it, is
  masked as `CARD_NUMBER` and leaves that JSON invalid.
- A token that runs straight into a JWT (`xoxb-12-eyJ….….…`) is masked as the JWT, which takes priority; a prefix
  left too short for its own format (`xoxb-12-`) stays visible. Real tokens of these kinds contain no dots, so this
  needs an unusual paste.
- Values glued to each other with no separator, or to a stray `@` (`<jwt>a@b.co`, `a@b.co_c@d.co-@e.com`), can be
  split differently from what was meant, and a fragment such as `@b.co` or a second JWT's last two segments can stay
  visible.
- Any `git@…` address is kept, so a real mailbox named `git` is not masked. Addresses with `%` in the local part
  are masked only from after the last `%` (from after `%XX` when the `%` is followed by two hex digits); one whose
  local part ends in `%XX` (`jane%3D@…`) is not masked at all.
- URL-encoded addresses with no literal `@` (`?email=jane%40example.com`) are not detected.
- In JSON, an escape letter right before an address-shaped `@…` is masked with it: `foo\n@bar.com` (a newline, then
  `@bar.com`) becomes `foo[EMAIL_1]`, because `\n@bar.com` can also be read as text holding the address `n@bar.com`.
  The line break is hidden until `restore`, which puts it back.
- A mask that starts on an escape letter or an escape (`\npm_…`, `\r@`, `\u0072@`) takes at most 32 of the
  backslashes before it, so a stream still holds them when the match is found. In JSON nested up to six layers every
  layer stays valid; deeper, the innermost layer may not parse. The value is still masked, and `restore` is exact.
- In JSON inside JSON, an address whose local part holds a `\uXXXX` escape (`x\u0072@a.co`, which is `xr@a.co`) is
  masked from the first escape, so the characters before it (`x`) stay visible. In plain JSON the whole address is
  masked.
- In plain text, a mask right after a lone backslash (`DOMAIN\jane@…`) includes the backslash, so that value gets
  its own placeholder, separate from the same address elsewhere, and `restore` puts the backslash back with it.
- A URL password holding whitespace, a control character, `"` (also `\"` in JSON), `<`, `>`, `` ` ``, `{`, `}`, `|`
  or a backslash (other than `\\` and `\uXXXX` for a non-ASCII letter in JSON) is not masked. URL parsers require
  those characters to be percent-encoded (`%20`, `%22`), and an encoded password is masked.
- A raw `/`, `?` or `#` in a password is masked, except when everything between the `:` and that character is
  digits, which reads as a port (`postgres://u:1234/x@host`), or that `:` is inside an IPv6 host
  (`http://[::1]:…`). Such a password that also holds a raw `@`, in either order, is masked only up to one of its
  `@`s, and the rest stays visible. The other way round, a
  port that is not digits, or empty, followed by an `@` later in the path (`http://host:port/?to=a@b.co`), is masked
  as a password up to that `@` (over-masking).
- A URL password starting with the text `[URL_PASSWORD_N]`, alone or right after a key (it reads as
  already-scrubbed output), holding `://`, or starting with `//`, is not masked.
- A URL's password runs to the last `@` before the host ends, as URL parsers read it. Text glued to the host by any
  character that does not end a URL (anything but whitespace, a control character, `"`, `` ` ``, `<`, `>`, `{`, `}`,
  `|`, a backslash, `/`, `?` or `#`; a `'` does not end it), and holding a later `@`
  (`url='postgres://…@db',email='jane@example.com'`), is masked with the password, host included; an address glued on
  that way loses its name into the mask and its domain stays visible.
- A key whose own characters include `_` or `-` (JWT, Anthropic, OpenAI, GitHub fine-grained, GitLab, Slack, SendGrid)
  runs on through a `_` or `-` into whatever follows. A SendGrid key or a Telegram token after such a key is masked
  whole: both are matched first.
- A key whose body holds another format's prefix after a `-` (`xoxb-…-sk-…`) is split between the two kinds. When
  the part before is too short for its own format, it stays visible: at most the prefix and 9 characters
  (`xoxb-1234-`); the rest is masked.
- `user:password@host` with no `scheme://` in front (`curl -u`, some config formats) is not detected.
- The CLI keeps a byte that is not valid UTF-8 as the lone surrogate U+DC00 plus the byte, and writes such a
  surrogate back as the byte. A map edited by hand to hold `\udc80` to `\udcff` restores those as single bytes.
  The map stores such a byte as the JSON escape `\udcXX`; it stays valid UTF-8 JSON, but only `scrubline restore`
  writes the byte back. Other JSON tools show a different value: `jq -r` prints U+FFFD (`ef bf bd`) where the byte
  was, and Python's `json.load` keeps the lone surrogate, which raises `UnicodeEncodeError` when encoded as UTF-8.
  The map is not corrupt; use `scrubline restore` to see the original bytes.
- A private key block is masked from BEGIN to the next END line within 64 KB, even when the BEGIN belonged to a
  truncated paste and the END to a later block: everything in between is masked too (over-masking, not a leak).
- With no END line within 64 KB, a block is masked up to the first character a key block cannot hold, such as the
  quote that closes a JSON string.
- A block whose BEGIN sits in a JSON object key and whose END comes later breaks that JSON (the key material is
  still masked). Between two string values the JSON stays valid, but the fields in between are masked with it.
- A Windows user name holding a space, `'`, `(` or `)` (`C:\Users\Jane Doe`, `O'Brien`) is masked only up to that
  character; the rest stays visible.
- Home paths that are not detected: relative ones (`../home/jane`, `x//home/jane`), a Windows path that mixes `/` and
  `\` (`C:/Users\jane`), `/Users` in another case (`/users/jane`; on Windows paths any case is matched), and other home roots (`~`, `/root`,
  `C:\Documents and Settings\…`), and a separator with more backslashes than three layers of JSON give it (more than
  7 before `/`, more than 8 for `\`). A person whose user name is `shared`, `public` or `default` (in any case) is not
  masked, and a name that really ends in `.` keeps that dot visible.
- Streams (`scrubStream`, `StreamScrubber`): placeholder-shaped text that arrives after this stream gave that
  placeholder to a value is masked as `[PLACEHOLDER_n]`, so `restore` still gives the input back; `scrub` of the
  whole text would have numbered the value around it instead. A value that is recognised only more than `window`
  characters after it starts (an address or URL password longer than 128 KiB) can be written out before it is known,
  so its start stays visible. A URL password after a user name of any length is masked.

## How it is tested

`npm run check` runs the typecheck and all tests. CI runs it on Node.js 22.12, 22 and 24 for every pull request and
every push to `main` (`.github/workflows/check.yml`), and a pull request cannot be merged until it passes.

| Claim | Proof |
|---|---|
| Each format above is masked with its typed placeholder | `test/scrub.test.ts`: "every built-in detector" |
| The boundary cases above, JSON validity, and complete PGP/PEM blocks with armour lines (also in PHP-style `\/` JSON) | `test/scrub.test.ts`: "token boundaries", "private key blocks" |
| `restore(scrub(x)) === x` for any string | `test/properties.test.ts`: fast-check on arbitrary Unicode and on generated documents |
| In generated documents (fake keys of every format, armoured key blocks, emails, card numbers in every grouping, URLs with passwords, home paths in every form, placeholder look-alikes; separated by whitespace, punctuation, escapes, control characters, ANSI codes and URL-encoded bytes), no planted value survives, as plain text or JSON-encoded, and the JSON stays valid; separated by whitespace, quotes or escapes, every character of every planted value is inside a mask | `test/properties.test.ts` |
| URL passwords: any scheme, only the password masked, encoded passwords and ones holding a raw `@`, `:`, `/`, `?` or `#`, ports, IPv6 hosts and path or query look-alikes kept, JSON (slash-escaped, `\u`-escaped, nested) stays valid, a key as the user name or inside the password keeps its type and does not hide the password, and the limits above | `test/scrub.test.ts`: "passwords in URLs" |
| A drive letter in a `file:` URL (issue #30): not a user name and password, so the path is masked as it is without the scheme and no part of an address in it stays visible; other schemes and longer user names unchanged; restore, and a stream's text and map | `test/scrub.test.ts`: "a drive letter in a file:// URL" |
| Home paths: `/Users`, `/home`, `X:\Users` on any drive, `X:/Users`, JSON-escaped, slash-escaped (`\/`) and JSON inside JSON; at the end of a path; shared folders and an empty `/home/` kept; `Users` and `file://` in any case; names written with `\uXXXX` escapes in JSON; only at a path boundary (and after `file://`, an escape, or a key that ran into the drive letter); one placeholder per name across forms; restore and JSON validity; the limits above | `test/scrub.test.ts`: "home-directory paths" |
| The CLI: bytes kept (BOM, CRLF, non-ASCII, no final newline, and bytes that are not valid UTF-8, also inside a masked value and through restore), file or stdin, the map file (mode 0600 new or rewritten, merged across runs and across 8 overlapping runs, never reassigned, symlinks followed, leftover temporary files removed), typed placeholders kept, a stopped run's lock taken over and a live one waited for, restore, `--summary`, `--`, exit codes, `\| head`, and errors that show no input, map value or argument | `test/cli.test.ts` (runs the built `dist/cli.js`); `test/scrub.test.ts`: "continuing from an earlier map" |
| How other JSON tools read a byte that is not valid UTF-8 in the map (see Known limits) | By hand, not in the tests: `jq -r` on a map value holding `\udcff` printed `ef bf bd`; Python's behaviour is as reported in issue #36 |
| Card numbers: grouped and ungrouped, with plain, double, no-break or URL-encoded spaces or tabs, Amex grouping, a card next to a date, a year or other digits, after `%`, in JSON inside JSON; Luhn failures, timestamps, and glued, mixed-separator or unprinted groupings kept | `test/scrub.test.ts`: "masks card numbers" |
| A card that is a bare JSON member value becomes a JSON string, one to three layers deep, compact or pretty-printed, and `restore` gives the number back; whitespace around the `:`; an array element, a fraction, seven layers or a gap past the bounds keeps the plain placeholder; a quoted look-alike the CLI records as itself keeps its quotes | `test/scrub.test.ts`: "masks a card written as a bare JSON number"; `test/properties.test.ts`: "cards written as bare JSON numbers"; `test/cli.test.ts`: "a quoted look-alike of a CARD_NUMBER_JSON placeholder" |
| Findings never contain the values | `test/scrub.test.ts`, `test/properties.test.ts` |
| Scan time stays linear: forty-nine crafted 200,000-character inputs, three for `restore`, and a 4 MB input with 160,000 findings | `test/performance.test.ts` (1.5 s budget; under 40 ms and 140–200 ms on an M-series laptop) |
| A 12 MB key block with no END line is masked rather than throwing | `test/performance.test.ts`: "very large input" |
| A stream cut at any points (mid-key, mid-escape, mid-character) gives the same text and map as `scrub` of the whole, restores exactly and loses every planted value; a key block arriving line by line and a token cut at every position are masked as one value; a home path with each separator length, up to the three-layer bound and past it, cut at every position; a URL password after a user name longer than the window; placeholder text cut by a chunk boundary; a string between the bytes of one character; the stream limits above | `test/properties.test.ts`: "a stream …"; `test/stream.test.ts` |
| Stream memory stays within three windows plus a chunk on 64 MB with a fixed set of secrets. By hand: 1 GiB in 64 KiB chunks peaked at 120 MB resident with 3 map entries (Node 26, M-series laptop, 85 s) | `test/stream.test.ts`: "keeps memory bounded" |

Every key in the tests is fake and is assembled at runtime, so the repository never holds a complete key-shaped string.

## How this repo is built

Scrubline is also the test bed for a software factory: tickets go to a coding agent, and every change passes local
checks, a Qodo review and CI before the owner merges it. You don't need any of this to use the library or the CLI.
[AGENTS.md](AGENTS.md) holds the rules the agent and reviewers follow, and describes each part:

- `factory/agent-runner.sh` takes the oldest open issue labelled `ready-for-agent` that the repository owner wrote,
  runs Claude Code headless on it, runs `npm run check`, opens a PR, and fixes Qodo's High and Medium findings within
  fixed retry limits. It never merges. Run it by hand from a clone: `bash factory/agent-runner.sh`.
  `bash factory/install-schedule.sh` runs it every 15 minutes with launchd (macOS only); `--remove` stops that.
- It needs `jq`, the GitHub CLI (`gh auth login`), Claude Code (`claude`) and the Qodo CLI (`qodo login`; install it
  from [Qodo's docs](https://docs.qodo.ai)), each signed in as the repository owner, and the Qodo app on the
  repository. Nothing is stored in the repo. Create its three labels once:
  `for l in ready-for-agent agent-working agent-needs-help; do gh label create "$l"; done`.
- On a fork, set `SCRUBLINE_REPO=you/scrubline`: the runner then takes only issues written by the fork's owner.
- Try it without any account: `bash factory/tests/usage-limit.sh` runs the runner end to end against stubbed `gh`,
  `claude` and `npm` (it needs `git`, `jq` and `perl`).
- After a Claude usage limit the runner takes no ticket until the time in `~/.scrubline-factory/paused-until` (Unix
  seconds); delete that file to resume sooner. Run logs are in `~/.scrubline-factory/runs/`.
- `skills/verify-masking/` is an Agent Skill that checks a detector change on concrete inputs; AGENTS.md says how to
  link it for Claude Code.
- On a fork, require the CI check in branch protection yourself: forks don't inherit that setting.

## Prior work

The detector patterns, and most of the fake test values and keep-cases, started from a redactor in an earlier tool by the same author.
Here they are split into typed detectors with explicit token boundaries and rebuilt around reversible masks.

## Licence

[MIT](LICENSE)
