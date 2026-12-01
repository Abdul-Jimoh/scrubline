# AGENTS.md

Instructions for coding agents and reviewers working on Scrubline.

## What this project is

Scrubline is a zero-dependency TypeScript library that finds secrets and personal data in text (API keys, tokens,
private key blocks, emails) and replaces them with typed, numbered masks such as `[AWS_KEY_1]`. `restore(text, map)`
puts the originals back from a map that stays on the user's machine.

People run it on logs, stack traces and pastes before sharing them or sending them to an AI, so the input is
untrusted. A missed secret is a leak that cannot be taken back.

- `src/detectors.ts`: the detectors, in priority order (first listed wins an overlap).
- `src/scrub.ts`: collects spans, assigns placeholders, builds the result; `restore`.
- `src/stream.ts`: `scrubStream` and `StreamScrubber`: chunked input with the same result as `scrub` of the whole.
- `src/cli.ts`: the `scrubline` command (stdin or a file to stdout, the map file, `restore`).
- `test/scrub.test.ts`: examples and regressions. `test/properties.test.ts`: fast-check properties on generated
  documents. `test/performance.test.ts`: crafted inputs that must scan in linear time. `test/cli.test.ts`: builds
  `dist/` and runs the command as a child process. `test/stream.test.ts`: chunk boundaries, stream limits and
  memory.
- `test/fixtures.ts`: one fake sample per detector (`FAKE`), assembled at runtime with `j()`.
- `factory/`: the scheduled agent. `agent-runner.sh` takes the oldest open issue labelled `ready-for-agent`, runs a
  headless coding agent on it with the prompts in `factory/prompts/`, checks, opens a PR, and works through Qodo's
  findings within fixed retry limits; `install-schedule.sh` runs it every 15 minutes with launchd (macOS). A Claude
  usage limit puts the ticket back in the queue and pauses the runner. `tests/usage-limit.sh` runs the runner
  against stubbed `gh`, `claude` and `npm` (CI runs it).
- `skills/verify-masking/`: an Agent Skill (`SKILL.md` plus three scripts) that verifies a detector change on
  concrete inputs. `scripts/check.mjs` checks that every character of each value is masked, that `restore` is exact,
  that a stream cut at every position matches `scrub`, and that JSON stays valid, against any build.
  `scripts/build-at.sh` builds the source of another commit, such as the base, without touching the worktree, for a
  fail-first run. `scripts/properties.sh` runs the property tests at more runs and always puts the run count back.
  For Claude Code to find it as a project skill (`/verify-masking`), link it once:
  `mkdir -p .claude/skills && ln -s ../../skills/verify-masking .claude/skills/verify-masking`.

## Setup and checks

Node.js 22.12 or later.

```sh
npm ci            # install exact pinned dev dependencies (TypeScript, Vitest, fast-check, @types/node)
npm run check     # typecheck + all tests; must pass before a PR
npm run build     # emit dist/ (only needed to try the package by hand)
```

A change is not done until `npm run check` passes. A bug fix comes with a test that fails on the code before the fix.
CI (`.github/workflows/check.yml`) runs the same `npm ci` and `npm run check` on Node.js 22.12, 22 and 24 for every pull
request to `main` and every push to it, and `main` requires that check to pass before a merge.

## Project rules

### 1. A speed trade-off names the case it gives up, and that case gets a test

**Applies to:** `src/detectors.ts` and `src/scrub.ts`: any guard, bound, length limit or skip added to keep scanning
fast or to avoid false positives.

**Do:** in a comment next to the trade-off, name the input it stops masking (for example "a JWT right after `_`").
Add a test for that input: either it is masked, or it is listed under README "Known limits" and the test pins the
behaviour.

**Why:** the JWT start guard was widened so that `eyJ-eyJ-…` could not make the scan quadratic. Nobody wrote down
that it also stopped masking `jwt_eyJ…`. Qodo found the leak in the review of PR #1.

### 2. No complete key-shaped string in the repository

**Applies to:** every file: tests, fixtures, docs, README examples, commit messages and PR descriptions.

**Do:** build fake credentials from parts at runtime (`j('ghp_', '…')`, as in `test/fixtures.ts`). In prose, cut
the value short (`ghp_…`). Never paste a real key, even a revoked one.

**Why:** secret scanners and GitHub push protection flag key-shaped strings whether or not they are live, and a
secret-masking library must not ship one.

### 3. Findings, errors and logs never carry the matched value

**Applies to:** `src/scrub.ts` (the `Finding` type), and any future CLI output, error message, debug log or
exception thrown while scanning.

**Do:** report only the kind, placeholder and offsets. The original value goes only into the `map` returned to the
caller.

**Why:** callers log findings and errors as a matter of course; a value in either one is the leak this library
exists to stop.

### 4. A new or changed detector is covered in four places

**Applies to:** adding or changing an entry in `DETECTORS` (`src/detectors.ts`).

**Do:** in the same PR,
1. add or update its fake sample in `FAKE` (`test/fixtures.ts`);
2. add its format to the `planted` generator in `test/properties.test.ts`, with the separators it can appear next to;
3. add a crafted input to `test/performance.test.ts` if it has a repeating or unbounded part;
4. add or update its row in the README table.

**Why:** the property test only finds leaks in shapes the generator produces. Leaving `_` and `-` out of the
separators hid three leaks until Day 1's review.

### 5. The README states only what a test proves

**Applies to:** `README.md`, especially "What it detects today", "Known limits" and "How it is tested".

**Do:** each claim maps to a test named in "How it is tested". Anything planned goes under "Planned, not built yet".
A known gap goes under "Known limits" instead of being left out.

**Why:** an independent check before the first push found README claims the tests did not support. People choose a
security tool by its README.

### 6. Every spelling a format accepts is tested

**Applies to:** a detector whose target can be written more than one way, and its tests: its entry in the `planted`
generator (`test/properties.test.ts`) and its cases in `test/scrub.test.ts`. Rule 4 says to add the format to the
generator; this rule says which spellings to test, and where.

**Do:** list the spellings the detector accepts, and test each one:
- in the generator: mixed letter case (`c:\uSeRs\`, `FILE://`) wherever the system that reads the text ignores case,
  such as Windows paths, URL schemes and host names;
- in JSON-shaped inputs (a test in `test/scrub.test.ts`, or the JSON-encoded document property): JSON escapes inside
  the value, meaning `\uXXXX` for any character, plain ASCII letters included (`\u006a`), and `\/`; and the value in a
  JSON string inside another JSON string (doubled backslashes). Not in the raw-text generator: there, a JSON escape
  is text that cannot occur (`C:\Users\` followed by `\u006a` is neither a real path nor valid JSON).

A spelling the detector deliberately does not accept gets a comment saying so and a test that pins it (rule 1).

**Why:** on PR #18 (issue #5, home-directory paths) the agent's property tests passed at 10,000 runs, and Qodo's
review still found three leaks in spellings the generator never produced: `C:\uSeRs\jane`, `FILE:///Users/alice`
and a name written as `\u006aane`. On PR #13 the verification agent found the same kind of leak in URL passwords
(`\u00e9` and PHP's `\/`). A property test only finds leaks in the shapes its generator produces.

### 7. Each step of the runner's recovery gets a test where that step fails

**Applies to:** `factory/agent-runner.sh` and `factory/tests/`: any new or changed step that changes state outside
the run itself (a label or comment on the issue, a file under `$SCRUBLINE_WORK` such as the pause or a retry count, a
setting read from the environment), above all in the paths that run after something already failed.

**Do:** for each such step, add a case to `factory/tests/` where that step fails (the stub returns an error), where
the run is stopped while it runs (`kill -TERM` from the stub), and, for a setting, where its value is invalid. Each
case checks that the ticket ends in one known state: back in the queue with `ready-for-agent`, or stopped with
`agent-needs-help` and a comment, and that no pause or count file is left that would block the next run.

**Why:** on PR #34 (the usage-limit pause) the tests covered the paths the change added, and Qodo's review still found
six bugs where one of those steps failed or was interrupted: a stopped requeue left a ticket claimed, an interrupted
one resumed without help, a failed pause write allowed an early retry, an invalid delay left a ticket claimed, a
failed requeue delayed recovery, and some failed tickets retried forever. The current `factory/tests/usage-limit.sh`,
run against the runner at each commit of that PR, fails 11, 5, 2 and 1 of its cases on the four commits before the
last, and passes on the last: tests of this kind catch those bugs.

## Quality gate

A task is done only when this gate is met. It applies to Qodo's local review of uncommitted code (`qodo review`) and
to its review of a pull request (`qodo read pr-review-session findings`).

Severity is the finding's `action_level`: `action_required` is High, `remediation_recommended` is Medium,
`informational` is Low. A Rule violation is a finding whose evidence cites a Qodo rule (`app.qodo.ai/rules/…`);
others are Bugs or Requirement gaps, as the description says.

- **Fix** every valid High and Medium finding, of any type. A fix comes with a test that fails before it.
- **Dispute** a High or Medium finding only with evidence, such as a test or the code that rules it out. Report the
  dispute; a stored dismissal needs the human's OK.
- **Flag** every Low finding for the human, fixed or not. Leave Low Rule violations unchanged.
- **Done** when `npm run check` passes, the latest completed review covers the current code (for a PR, the head
  commit), and no valid High or Medium finding is open.
- **Not done** when a valid High or Medium finding is still open, checks or the review are incomplete, or the loop
  stalls: the same finding comes back after a fix, or the round limit is reached. Say what is blocking and what you
  need.

`factory/agent-runner.sh` enforces this for the scheduled agent: it loops only on open High and Medium findings
(and on any level it does not know), stops as a stall when a finding it handed over is still open after the fix, and
lists Low findings for the human when it hands over.

The final report lists each finding with its original severity and type, what was done, the checks and the latest
review result, and the Low findings for the human.

## Constraints

- No runtime dependencies. Dev dependencies are pinned to exact versions.
- Scanning must stay linear in the input size. Avoid regexes that can backtrack across a long run from many starts.
- `restore(scrub(x).text, scrub(x).map) === x` for every string `x`.
