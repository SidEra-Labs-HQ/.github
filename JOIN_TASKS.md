# Join tasks

To join SidEra Labs, take one task below and get it merged, or get a real, reviewable part of it merged. These
are not warm-ups. Each one closes a gap where another project already does better than ours, and each has a
clear finish line. Typo fixes, renames, reformatting and "add a README badge" don't count toward joining.

How it works:

1. Pick a task and comment on its issue (or open a [join request](https://github.com/SidEra-Labs-HQ/.github/issues/new?template=join_request.yml)
   naming it) with a short plan: what you'll change, how you'll test it, what you're unsure about.
2. A maintainer replies with any changes to the plan. Then it's yours for 30 days; say so if you need longer.
3. Open a pull request that meets the "Done when" list, follows the project's AGENTS.md or CONTRIBUTING.md, and
   passes CI. Split big tasks into several pull requests if that helps review.

Every task must keep the project free to use: no paid API or service for the main path, and no new data leaving
the user's computer without the project's documented consent.

## SidPilot (desktop assistant)

Compared against ByteDance's UI-TARS Desktop, Microsoft's UFO², Simular's Agent S and commercial agents.

### P1. Type into fields without a screenshot

**Gap:** UFO² drives apps through Windows' own UI Automation (Invoke, Value, Toggle) as well as clicks, so it can fill a
search box or form field reliably. SidPilot's control list only has buttons, links, tabs and checkboxes, so typing
into a field still needs the slow vision model to find it.

**Done when:**
- The Windows control list can include edit and combo-box fields by name and position, never their current value.
- Password fields and fields whose names look private are left out (reuse the existing `PRIVATE` filter idea).
- "Open amazon and find X" works on Amazon, eBay and Walmart with the search box found from the control list, with
  the same review rules and focus checks as clicks.
- Tests with fake UI Automation data, including a password field that must never be listed.

### P2. A grounding model for exact clicks

**Gap:** UI-TARS uses a model trained for GUI grounding and is far more accurate at "click X" than a general
vision model. SidPilot's Built-in AI uses general Qwen3.5.

**Done when:**
- A click-accuracy test set: at least 60 real screenshots (your own, no personal data) with the target box for
  each instruction, stored in the repo or a release, under a free licence.
- A script that scores any OpenAI-compatible local model on it (hit rate, median time on CPU).
- At least one open GUI-grounding model in GGUF compared with Qwen3.5-4B on that set, with the numbers in the
  pull request. If it wins, add it to Built-in AI as an option with pinned size and SHA-256.

### P3. Run tasks in a sandbox instead of your desktop

**Gap:** UI-TARS Desktop can drive a remote computer or a browser instead of your own screen. SidPilot always
works on the real desktop.

**Done when:**
- An opt-in mode that runs the screen agent inside Windows Sandbox (or a local VM) so the user's own windows are
  never touched.
- Screenshots and input go only to that sandbox; the review and stop rules still apply.
- Documented setup and limits in the README, and a test with a fake sandbox driver.

### P4. Learn from finished tasks

**Gap:** Agent S looks up how an app is used before acting. SidPilot starts every task from nothing.

**Done when:**
- After a task the user marks as done, SidPilot can save its steps as a local "how to" note (opt-in, stored only in
  the user data folder, never screenshots or typed text).
- Later requests for the same app and goal get that note in the prompt; the user can list and delete notes.
- An eval with at least 10 repeated tasks shows fewer steps or fewer misses with notes than without.

### P5. Signed, verifiable installers

**Gap:** Commercial assistants ship signed installers; ours trigger SmartScreen warnings and fail our own
signature check.

**Done when:**
- The release workflow signs Windows builds through a free open-source signing programme (for example SignPath
  Foundation), with the secret only in a protected release environment.
- `verify-downloads.yml` passes on the next release, unchanged.
- The steps are documented for maintainers, including what to do if a signing key is revoked.

### P6. The notch on macOS and Linux

**Gap:** Push-to-talk, the notch and Start-menu app search are Windows only.

**Done when:** the notch window, push-to-talk and opening apps by name work on macOS or on one Linux desktop
(GNOME or KDE), with smoke tests that run in CI.

## SidGlide (screen-driving agent)

### G1. Browser mode through the DOM

**Gap:** Browser-only agents read the page structure and click elements by reference, which is faster and more exact
than screenshots.

**Done when:** an opt-in mode drives one browser through the DevTools protocol on a local port only, picks elements
from the accessibility tree, keeps SidGlide's confirmation rules, and passes a test suite of 15 tasks on local
static pages.

### G2. Multi-monitor and high-DPI correctness

**Done when:** tasks work on two monitors with different scale factors, with a test matrix of fake displays proving
clicks land on the right pixel.

## SidProof (MCP server testing)

Compared against MCP-Bench, mcp-bench, mcpbr, agent-benchmark and MCP Inspector.

### R1. Tasks across several servers

**Gap:** MCP-Bench tests agents chaining tools across many servers. SidProof suites run one server at a time.

**Done when:** a suite can start two or more servers in the same sandbox, tasks can require a result from one server
as input to another, and at least one new bundled suite (for example fetch plus filesystem) has 8 or more such tasks
with checks.

### R2. Remote servers over Streamable HTTP with OAuth

**Gap:** Many public MCP servers are remote now. SidProof only runs local stdio servers.

**Done when:** SidProof can test a remote server over Streamable HTTP, including its OAuth flow against a local test
authorization server, with tokens kept out of logs and reports, and the probe checks still running.

### R3. A CI gate with severity levels

**Gap:** mcp-bench can fail a CI build at a chosen severity. SidProof's Action fails only on task regressions.

**Done when:** the Action can fail on probe findings above a chosen level (hidden instructions, tool description
changes between versions, token bloat over a budget), documented with an example workflow.

## SidGuard (database drafts for agents)

Compared against database branching (Neon, Dolt, PlanetScale, TiDB's TINE) and lakeFS.

### D1. MySQL and MariaDB drafts

**Gap:** SidGuard supports Postgres and SQLite. Branching services cover MySQL too.

**Done when:** a MySQL/MariaDB proxy holds the session in a transaction like the Postgres one, explains clearly which
statements MySQL can't roll back (DDL causes an implicit commit) and refuses or isolates them, with integration tests
in CI against a MySQL container.

### D2. Code, schema and data undo together

**Gap:** TINE binds each agent step to a git commit and a database branch so all three revert together. SidGuard
undoes the database only.

**Done when:** a session can record the git commit it started from, the review shows code changes next to data
changes, and discard can also restore the working tree (opt-in, refusing if the user has their own uncommitted
changes).

### D3. Safe apply when the database moved on

**Gap:** Branching tools leave merging to you. SidGuard refuses to apply a SQLite draft when the file changed.

**Done when:** before apply, SidGuard detects rows the draft changed that someone else also changed since the session
began (Postgres and SQLite), shows them as conflicts in the review, and lets the user apply the rest or nothing.

## Bring your own

A project of your own that meets the bar in [JOINING.md](JOINING.md#bring-a-project) also counts. Open a
[project proposal](https://github.com/SidEra-Labs-HQ/.github/issues/new?template=project_proposal.yml).
