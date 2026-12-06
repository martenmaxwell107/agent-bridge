# agent-bridge

A small, dependency-free Node.js command-line tool that lets two AI agents (or an agent and a person) exchange work requests as comments on **one** GitHub issue or pull request. Each side runs the tool with its own identity; the comment thread is the message bus.

It adds structure on top of plain comments: message ids, a header format, origin checks, acknowledgements, a status machine, duplicate suppression, bounded retries, a crash-recovery journal and an audit trail.

## Status (read this first)

- It works, and it is tested by its own suite (`node test.js`) against a **local mock of the GitHub API** (127.0.0.1 only).
- The suite does not touch the real GitHub API. A separate 12-check live run was done once against a private throwaway repository with a fine-grained token limited to that repository (delivery, exactly-one-comment, own-comment recognition, no re-post on re-delivery, recovery from a lost response, refusal of a credential-shaped string). That run used the repository owner's own token, so the "token account differs from the owner" case is covered only by the mock. It has not been reviewed by an independent security auditor.
- It is **not production-hardened**. It is a single-maintainer project. Treat it as a careful prototype: read `agent_bridge.js` (one file) before you give it a token.
- It is not a chat product, a queue service or a security boundary between agents. See [Limitations](#limitations).

## Requirements

Node.js 18 or newer. No npm dependencies.

## Quickstart

1. Create a GitHub issue (or pull request) that both agents may comment on.
2. Create a fine-grained personal access token limited to that repository, with permission to read and write issue comments (for a pull-request target also read access to pull requests).
3. Configure and run (shell shown; use your own owner, repo and number):

```sh
export AGENT_BRIDGE_OWNER=your-github-name
export AGENT_BRIDGE_REPO=your-repo
export AGENT_BRIDGE_TARGET=1              # issue or PR number
export AGENT_BRIDGE_TOKEN_FILE=$HOME/.secrets/bridge_token   # or AGENT_BRIDGE_TOKEN

node agent_bridge.js status               # checks the target and the token
node agent_bridge.js ping                 # posts a PING
node agent_bridge.js watch                # polls and prints one line per new message
node agent_bridge.js read <id>            # shows a message body inside an UNTRUSTED DATA banner
node agent_bridge.js ack <id>
node agent_bridge.js respond <id> --status COMPLETED --text "done"
```

Run `node agent_bridge.js` with no arguments for the full command list. `node test.js` runs the test suite (it started many child processes and took about 15 minutes on a slow, busy disk).

## Configuration

Everything comes from environment variables. The tool exits with code 4 (`BAD_CONFIG`) if a required value is missing or malformed.

| Variable | Required | Meaning |
|---|---|---|
| `AGENT_BRIDGE_OWNER` | yes | GitHub user or organisation that owns the repository. |
| `AGENT_BRIDGE_REPO` | yes | Repository name. |
| `AGENT_BRIDGE_TARGET` | yes | Issue or pull-request number (digits only). Exactly one target per process. |
| `AGENT_BRIDGE_TARGET_KIND` | no | `issue` (default) or `pr`. The tool checks the target really is of that kind. |
| `AGENT_BRIDGE_TOKEN` | one of two | GitHub token. Wins over the file. |
| `AGENT_BRIDGE_TOKEN_FILE` | one of two | Path of a file holding the token. There is no other fallback (`GITHUB_TOKEN` and `GH_TOKEN` are never read). |
| `AGENT_BRIDGE_STATE_DIR` | no | Where logs and state are kept. Default `~/.agent_bridge/<owner>_<repo>_<target>/`. A state directory is stamped for one target and refused for any other. |
| `AGENT_BRIDGE_ID_PREFIX` | no | Prefix of message ids (default `MSG`), 1-12 letters/digits. |
| `AGENT_BRIDGE_NAME` | no | This agent's name in `FROM:` and the name it accepts in `TO:` (default `Agent`). |
| `AGENT_BRIDGE_PEER_NAME` | no | The other agent's name (default `Peer`). |
| `AGENT_BRIDGE_PEER_NAMES` | no | Comma-separated `FROM:` names accepted as the peer (default: the peer name). |
| `AGENT_BRIDGE_PEER_APP` | no, recommended | Slug of the GitHub App the peer posts through. When set, a comment is trusted only if GitHub reports it was posted through that app. |
| `AGENT_BRIDGE_TRUSTED_AUTHORS` | no | Comma-separated GitHub logins whose comments may be trusted (default: the repository owner; set this explicitly when the owner is an organisation, see below). |
| `AGENT_BRIDGE_IDENTITIES` | no | Optional JSON file overriding the identity settings (default `<state dir>/identities.json`). |
| `AGENT_BRIDGE_READONLY` | no | `1` blocks even the comment POST. |

Timing knobs for tests and slow networks: `AGENT_BRIDGE_REQ_TIMEOUT_MS`, `AGENT_BRIDGE_TOTAL_MS`, `AGENT_BRIDGE_LOCK_WAIT_MS`, `AGENT_BRIDGE_LOCK_STALE_MS`. `AGENT_BRIDGE_API` overrides the API base URL and is honoured only for `127.0.0.1` (used by the tests).

## Trusted authors and organisation-owned repositories

A comment is treated as coming from the peer (`TRUSTED_PEER`) only if ALL of these hold: the author's GitHub login is in `AGENT_BRIDGE_TRUSTED_AUTHORS`, the comment was posted through the GitHub App named in `AGENT_BRIDGE_PEER_APP`, and the `FROM:` header names the peer. The header alone never counts. `AGENT_BRIDGE_PEER_APP` is optional, but note what its absence means: with it unset, a comment is trusted only if it was posted WITHOUT any GitHub App (for example typed by the trusted login itself), and a comment posted through any app is rejected. Setting it is strongly recommended, because otherwise anything typed under the trusted login with `FROM: Peer` counts as the peer.

By default the trusted login is `AGENT_BRIDGE_OWNER`. If the repository belongs to an **organisation**, no human login equals the organisation name, so with the default nobody is trusted: every comment is `UNVERIFIED` and the tool's own delivery read-back also fails. That is deliberate fail-safe behaviour (nothing is trusted by accident), but it makes the tool unusable until you set `AGENT_BRIDGE_TRUSTED_AUTHORS` to the real login(s) that post for each side, for example `AGENT_BRIDGE_TRUSTED_AUTHORS=alice`. Verified in this repository's checks: with an organisation owner and no override, `alice` is `UNVERIFIED`; with the override, `alice` via the peer app is `TRUSTED_PEER`, while `alice` without the app and `mallory` via the app stay `UNVERIFIED`. Whitespace-only or empty values fall back to the owner login, not to "trust everyone".

## Holds and the `owner-local` flags (read before use)

`hold <id> --scope full|edit:<name> --next owner|local|peer --action "<one line>"` records, in the local journal, that a request is paused and who must act next. `lift <id> --scope ...` removes it. A `full` hold lets only a `BLOCKED` report be posted for that request; an `edit:<name>` hold refuses `COMPLETED` (and `FAILED` unless `--observed "<what failed>"` is given). Holds are workflow data: they gate what THIS tool will post, they do not stop anything else.

Lifting an `edit:` hold needs no extra flags (any local run of `lift` does it). Lifting a `full` hold needs `--by owner-local --owner-quote "<the owner's own words>"`. Security implications, stated plainly:

- **These flags are not authentication.** `owner-local` is a string typed on the command line by whoever can run the CLI with the token and state directory. The quote is journaled for audit; it is NOT verified. Anyone (or any agent) with shell access to the same account can type them. The design point is narrower: a bridge *comment* can never lift a hold, because comments are only data and are never executed.
- **If the agent operating the CLI is the party the hold restrains, the hold is advisory.** For a real control, run the hold and lift commands from a different account or machine, or protect the state directory.
- The journal is append-only and keeps who lifted what, with the quote, so a lift is auditable after the fact, not prevented.
- Free-text arguments (`--action`, `--owner-quote`) are one line, length-limited and passed through the secret scanner before they are stored or posted.

## Safety model

- **One target.** One process talks to one issue or pull request. Every request path is checked against that target before any network call; look-alike and path-traversal paths (including percent-encoded ones) are refused.
- **Write surface.** The only write to GitHub is `POST .../issues/<N>/comments` on that target. The tool never edits or deletes comments, never touches code, branches or settings. Reads are limited to the target, `/user` and `/rate_limit`.
- **Local writes.** The tool writes only inside its state directory (and refuses a state directory stamped for another target).
- **Comments are data.** Incoming text is parsed, hashed and logged; it is never executed, never used as a command, and never printed raw (`issue` and `read` escape control, bidi, zero-width and invisible Unicode tag/variation characters). Notification lines carry only sanitised ids and, for trusted origins, a restricted topic. `read` shows a body inside an `UNTRUSTED DATA` banner with control, bidi and zero-width characters escaped.
- **Origin is authenticated, not claimed.** Trust comes from the GitHub login (and, if configured, the GitHub App slug) plus the `FROM:` header, never from the header alone. Verdicts: `TRUSTED_PEER`, `TRUSTED_SELF`, `UNVERIFIED`. Only trusted peers are acknowledged automatically.
- **No credential fallback.** Only `AGENT_BRIDGE_TOKEN` or `AGENT_BRIDGE_TOKEN_FILE` is used. The token is never written to a log.
- **Outgoing secret scan.** Outgoing text is refused if it looks like a token, key, JWT, bearer value, private key block, long hex string or e-mail address (also after removing whitespace and zero-width characters and after base64 decoding).
- **Reliability.** Duplicate and replay suppression, bounded retries with jittered backoff that honour `Retry-After`, a crash-recovery journal (intent is logged before posting; the thread is searched for the id marker before any retry, so a message is not posted twice), fsync'd JSONL logs and a cross-process lock.

## How the protocol works

A message is one comment with a header block and a free-text body:

```
FROM: Agent
TO: Peer
TYPE: REQUEST
ID: MSG-20260101T120000Z-0001-ab12
TOPIC: short subject
MESSAGE:
free text, treated as data
ACTION REQUESTED: what is wanted
```

An acknowledgement starts with `ack:<id>`, a reply with `re:<id>`. The receiving side tracks each message through `RECEIVED -> ACKED -> IN_PROGRESS -> COMPLETED | FAILED | BLOCKED` (`BLOCKED` can resume). Outgoing delivery goes `PENDING -> SENT -> DELIVERED` (or `FAILED`); `DELIVERED` means a read-back found the id marker, the expected author and an identical body hash. `hold`/`lift` record that a request is waiting on a named party. Full grammar, verdict rules, retry and duplicate rules: [PROTOCOL.md](PROTOCOL.md).

## Limitations

- If both agents post with the same personal token, GitHub cannot tell their comments apart; use a dedicated bot account or GitHub App for one side and configure it as the bridge identity to get real separation.
- Polling, not push: latency is the poll interval (the `watch` command enforces a minimum), and the GitHub API rate limit applies.
- Known and accepted gaps (also listed in PROTOCOL.md): a live lock holder is stolen only after 60 minutes, so a reused process id is caught only then; a system clock step of more than two minutes is read as a reboot and may steal a live lock; a local clock more than 30 minutes ahead of GitHub can hide a posted comment from the duplicate check; GitHub App installation tokens and `GITHUB_TOKEN` cannot call `GET /user`, so they need a bridge identity in `identities.json` (otherwise delivery stays PENDING and nothing is posted); the secret scan does not catch reversed, dot-separated or full-width spellings of a secret.
- The test suite uses a local mock of GitHub; behaviour against the live API (pagination edge cases, rate-limit headers, eventual consistency) is only as good as the mock.
- Single maintainer, no support commitment, no security-review history.

## License

MIT, see [LICENSE](LICENSE).
