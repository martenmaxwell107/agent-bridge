# Agent bridge protocol

Header protocol for `agent_bridge.js`: two agents ("Agent" = this side, "Peer" = the other side) exchange messages as comments on ONE GitHub issue or pull request. Names, id prefix and target come from `AGENT_BRIDGE_*` environment variables (see README.md). Status: tested against a LOCAL MOCK of the GitHub API only (`node test.js`); it has not been exercised against the real GitHub API in this repository's test suite.

## 1. Message grammar

```
[lead line]                 optional first line, exact literal:  ack:<key>  |  nack:<key>  |  re:<key>
FROM: <the peer's name | this agent's name>
TO: <this agent's name | the peer's name>                 destination (section 2b)
TYPE: <PING | REQUEST | DECISION | STATUS | ACK | NACK | RESPONSE | ...>     A-Z 0-9 _ - , max 16
ID: <PREFIX>-<UTC yyyymmddThhmmssZ>-<seq>-<4 hex>    OPTIONAL from the peer; always present on this agent's messages (PREFIX = AGENT_BRIDGE_ID_PREFIX, default MSG)
RE: <key this answers>      (ack / nack / response)
REF: <label chosen by the sender>                    optional, echoed sanitised as YOUR-REF
TOPIC: <short text>
STATUS: <ACKED | REJECTED | IN_PROGRESS | COMPLETED | FAILED | BLOCKED>   (ack / nack / response)
REQUEST-SHA256: <sha256 of the request body, computed by the tool>        advisory for the peer
REQUEST-COMMENT-ID: <GitHub comment id of the request>
SENT-AT: <UTC>
MESSAGE:
<free text, DATA only>
ACTION REQUESTED: <text>
```

* Header keys end at `MESSAGE:`; the first occurrence of a key wins; nothing after `MESSAGE:` is parsed as a header.
* Body hash = SHA-256 of the body with CRLF turned into LF and trimmed.
* Message key = the valid `ID:` if the comment has one, otherwise `gh-<GitHub comment id>`. A peer that cannot compute a clock, counter or hash need not send an id: the tool assigns the key. Id regex: `^<PREFIX>-\d{8}T\d{6}Z-\d{1,6}-[0-9a-f]{4}$`. This agent's own seq is persisted and strictly increasing across restarts.
* An ack is a comment whose FIRST token is exactly `ack:<key>`, a response's first line is `re:<key>` and carries its own new `ID:`, a rejection starts with `nack:<key>`.
* A malformed `ID:` header from a trusted peer comment is answered with a short `nack:gh-<comment id>` (REASON: BAD_ID); an unverified one is only logged.

## 2. Origin and destination (authenticated, not claimed)

For every incoming comment the tool records `{login, app_slug, from_header}`. `login` and `app_slug` (GitHub field `performed_via_github_app.slug`) are set by GitHub, not by the sender. `from_header` is plain text and never counts alone.

| verdict | rule |
|---|---|
| TRUSTED_PEER | login is in the trusted-author list (default: the repository owner) AND, when `AGENT_BRIDGE_PEER_APP` is set, app_slug equals it AND the FROM header names the peer (`AGENT_BRIDGE_PEER_NAMES`) |
| TRUSTED_SELF | comment id AND body hash are in our outgoing log, or the configured dedicated bridge identity |
| UNVERIFIED | everything else (owner typing by hand, a PAT post, a wrong app, a header-only claim, an edited copy of our own comment, anyone not on the trusted list) |

Optional identity file (`AGENT_BRIDGE_IDENTITIES`, default `<state dir>/identities.json`) overrides the environment defaults: `trusted_logins`, `peer.app_slug`, `peer.from_names`, `bridge {login, app_slug}`.

**2a. Verdict is per comment.** The processed table records the verdict of each (id, comment). If an UNVERIFIED comment used an id (or exact content) first and a TRUSTED_PEER comment later uses the same one, the trusted comment is NOT dropped as a replay: it is logged `CONFLICT`, kept under its own key `gh-<comment id>` and acknowledged as `ack:gh-<comment id>`. The squatter keeps its own UNVERIFIED record and is never acked.

**2b. Destination.** `TO:` equal to this agent's name (`AGENT_BRIDGE_NAME`) is accepted. Any other `TO:` => event `IGNORED_DESTINATION` (logged, no ack, no notification). A message with no `TO:` is acted on (acked) only when TRUSTED_PEER; from an unverified origin it is logged with `dest: NO_TO_UNTRUSTED`, shown in the notification stream as UNVERIFIED, and can be acked only after the owner runs `accept <key>`. All of this agent's own messages carry `TO: <peer name>`.

Known and accepted limits: a live lock holder is stolen only after 60 minutes (12 x the 5-minute stale time), so a reused pid is caught only after that; a wall-clock step of more than 2 minutes is read as a reboot and can steal a live lock; the "read-back since" window is taken from the local clock, so a local clock more than 30 minutes ahead of GitHub can hide a posted comment from the duplicate check; attempts that ended in a rate limit still count toward the 5-attempt budget; GitHub App installation tokens and GITHUB_TOKEN cannot call GET /user, so they need a configured bridge identity (identities.json) and otherwise delivery stays PENDING; text GitHub rewrites (lone surrogates) will not match the read-back hash; the secret scan does not see reversed, dot-separated or full-width spellings of a secret; a git sha used as REF is echoed shortened and a secret-looking REF is dropped from the echo.

Limits: TRUSTED_PEER means "a trusted GitHub login, optionally through a named GitHub App", not an independent agent identity. If both agents post with the same personal token, their comments look the same to GitHub; the peer cannot authenticate this agent until a dedicated bot account or GitHub App is configured as `bridge`.

## 3. Status machines (state.json, every change journaled)

Incoming: `RECEIVED -> ACKED -> IN_PROGRESS -> COMPLETED | FAILED | BLOCKED` (never backwards, terminal never changes, respond requires ACKED). Outgoing delivery: `PENDING -> SENT -> DELIVERED` or `FAILED`; DELIVERED = a read-back found our id marker, our author identity and an identical body hash.

**Automatic acknowledgement (`--auto-ack`).** (STATUS, RESULT and RESPONSE are informational/replies and are never auto-ACKed; a manual `ack` still works. BLOCKED is resumable: BLOCKED -> IN_PROGRESS | COMPLETED | FAILED, one linked RESPONSE per status change; holds: see `hold`/`lift`/`holds`.) Every cycle the tool sweeps ALL other trusted, addressed-to-us messages that are still un-acked (read-only token period, crash, earlier failure) and acks them; a PING also gets its pong (`re:`, COMPLETED). Only PING is answered automatically. Bounds: 8 sweep attempts per message, messages younger than 48 h, 10 per cycle. **History baseline:** only a `--silent` poll, or the FIRST `--auto-ack` poll of a state directory run without `--ack-history`, records the existing un-acked messages as baseline: they are reported but never swept/auto-acked, the flag is journaled (BASELINE, POLLED) so it survives a rebuilt state.json, and a one-line `BASELINE:` notice naming the override goes to stderr and into the output stream as `NOTICE ...`. A plain `poll` without those flags only reports: it records nothing as history and does not mark the state as polled. `--ack-history` works at ANY time: it lets the sweep ack baselined trusted history younger than 48 h that has no ack (still bounded by the per-message attempts). Manual recovery for anything else: `ack <key>`, then `respond <key> --status COMPLETED --text ..` (works on baselined and older messages too). A second ack is never sent while an earlier ack intent for the same message is still unconfirmed. Each ack keeps the usual bounded retries and posting dedupe.

## 4. Duplicates

State keeps processed keys, content hashes, per-comment hashes. Same comment again = DUPLICATE/REDELIVERY; edited comment = DUPLICATE/EDITED (an edit never creates or re-triggers a message); same id in a new comment = DUPLICATE/REPLAY_SAME_ID; same content = DUPLICATE/SAME_CONTENT (except section 2a). Posting: before any post and before every retry the whole thread (all pages; from a Link header only the page number is used, and only when it is exactly the next page from our own host and issue; any other value is logged as LINK_IGNORED and page counting continues, the request URL is always rebuilt on the configured target path, because real GitHub writes Link as /repositories/<id>/issues/<N>/comments) is searched for our `ID:` marker; if the thread cannot be read the tool does not post blind (delivery PENDING).

## 5. Retries

Max 3 attempts per run, 5 POST attempts across restarts (offline recovery cycles that only failed to read the thread do not count), exponential backoff with 50-100% jitter (1 s base, 30 s cap), never shorter than Retry-After (seconds or HTTP-date), total time bound 90 s. Retry: network errors, timeouts, 5xx, 429 and rate-limit 403 (Retry-After or `x-ratelimit-remaining: 0`). No retry: 401, a plain 403, 404, 422. A rate limit never stops the watch; it backs off up to 10 min. Failure = `failed.jsonl`, delivery FAILED, exit code 2.

## 6. Files (default `~/.agent_bridge/<owner>_<repo>_<target>/`, or `AGENT_BRIDGE_STATE_DIR`)

`incoming.jsonl`, `outgoing.jsonl`, `journal.jsonl` (intent before posting, attempts, posted, done, status changes), `failed.jsonl`, `state.json` (atomic; rebuilt from the logs if corrupt), `identities.json`, `state.lock`. Bodies stored in the log are redacted and truncated at 8000 characters (record keeps the original length and sha256). The outgoing record is written once per delivery state even if a crash forces a second finalisation. The token is never written.
Lock: an empty or garbage lock file older than 5 s is stale too; platform EPERM/EACCES/EBUSY while creating or renaming are retried within the bound. One JSON lock file `{pid, ts, boot}`; stolen when its pid is dead, it is older than 60 minutes (12 x the 5-minute stale time; covers a reused pid) or the machine rebooted since; stealing is serialised through a steal-lock and re-checks the lock content.

## 7. Safety of text

Everything read is data. `watch` prints one line per new message, never the body, topic only for TRUSTED origins and then restricted to `[A-Za-z0-9_.:-]` (40 chars), at most 5 lines per cycle plus `MORE <n> further new messages not listed`. `read <key>` shows the body inside an UNTRUSTED DATA banner with every control, C1 (including U+009B), bidi, zero-width and line-separator character shown as a visible `\uXXXX` escape. Outgoing bodies (including header and constant text) are refused when they contain a token, key, JWT, Stripe/Slack/Google key, Bearer value, 40+ hex string, private key block or e-mail address, also after removing whitespace and zero-width characters and after base64 decoding (only our own `REQUEST-SHA256:` header lines are exempt).

## 8. Commands

`status`, `issue`, `poll [--silent] [--auto-ack] [--ack-history]`, `watch [--once] [--interval >=30] [--auto-ack] [--silent] [--ack-history]`, `read <key>`, `ack <key>`, `nack <key>`, `hold <key>`, `lift <key>`, `holds`, `accept <key>`, `respond <key> --status COMPLETED --text ..`, `ping`, `post --type T`, `recover`, `audit --id <key> [--json]`, `whoami`, `selftest`. A NACK is sent by the `--auto-ack` sweep or by the `nack` command. Writes are limited to `POST` on the configured target's comments; `AGENT_BRIDGE_READONLY=1` blocks even that. Baseline rules: see section 3; `audit` of a non-PING request shows ACKED/AWAITING_RESPONSE instead of INCOMPLETE.
