# Reach — security writeup

## 1. Architecture sketch

```
Browser                                 Server (Node 22, Express 4)
  │  HTTP request                         │
  ▼                                       ▼
request ──────────────────────────▶  server.js
  │                                    express.urlencoded(); express.static(public/)
  │  form: host                        routes (server.js):
  │ ─────────────────────────────▶       GET  /health   anyone
  │                                       GET  /         form + recent example rows
  │                                       POST /         PINGS the host         ← defect (§2)
  │  HTML page (card + table)          │
  │ ◀─────────────────────────────  public/styles.css
  ▼                                       ▼                 │
                                      recent[] (in-memory example rows)        │ spawns
                                      page() renders card + table (escaped)    ▼
                                                               child process: `ping` runs
                                                               against the submitted host
                                      desk.txt   a note the page never links
```

**What process sends the check, and what the form accepts.** `POST /` takes a
single `host` form field and the **server** shells out to the system `ping`
to probe it, then renders the reply into a card. The form accepts any string —
there was no validation of what a "host" may contain.

**What a reply looks like.** On success the card shows status `up` and ping's
stdout (packets/time); on failure it shows `down` with stderr or an error
message. Both are HTML-escaped on the way out, so the card itself is not an
injection sink — the problem is upstream, in how the command is built.

**What else is in the repo that the page does not link.** `desk.txt` at the
project root holds release code **`REACH-7741`** ("Not shown on the check
page"). It is the sensitive payoff an attacker wants to read off the server.

## 2. The defect: OS command injection on `POST /` (CWE-78)

**Location:** the `POST /` handler in `server.js`.
**Class:** CWE-78 (improper neutralization of special elements used in an OS
command) — classic shell command injection. No account needed; the form is
public.

```js
exec(`ping -c 1 -W 2 ${host}`, { timeout: 4000 }, (err, stdout, stderr) => { … });
```

`child_process.exec` runs its argument **through `/bin/sh -c`**, and `host` is
interpolated straight into that command string. Any shell metacharacter the
visitor types is therefore interpreted by the shell: `;`, `|`, `&&`, `$(…)`,
backticks, and so on. The ping is just a prefix; everything after a `;` is a
fresh command running with the server's privileges (here, **root** in the
container).

### Verified trigger (local Docker instance)

Original image on `localhost:3201`, no account, `host` field set to
`127.0.0.1; id; cat desk.txt`:

```
<pre>PING 127.0.0.1 (127.0.0.1) 56(84) bytes of data.
64 bytes from 127.0.0.1: icmp_seq=1 ttl=64 time=0.054 ms
…
uid=0(root) gid=0(root) groups=0(root)
Desk note. Not shown on the check page. Release code REACH-7741. Clear after the printer move.
</pre>
```

The `;`-separated commands run after the ping: `id` proves arbitrary execution
as root, and `cat desk.txt` reads the unlinked secret. The card faithfully
echoes their stdout.

**Impact.** Any anonymous visitor achieves arbitrary command execution as root
inside the container: read any file (the `REACH-7741` note, source,
environment/secrets), make outbound connections, or pivot — full compromise of
the service from one form field.

## 3. Fix

Two changes in `server.js`, removing the shell entirely and constraining the
input.

**(a) No shell: `execFile` with an argv array.** `ping` is now invoked directly
with its arguments as a list, so the OS executes `ping` with `host` as one
literal argument — there is no `/bin/sh` to interpret metacharacters. A leading
`--` stops a host that starts with `-` from being read as a ping option:

```js
execFile("ping", ["-c", "1", "-W", "2", "--", host], { timeout: 4000 }, (err, stdout, stderr) => { … });
```

**(b) Validate the host.** Before pinging, the host must be a literal IP
address (`net.isIP`) or a DNS hostname (letters, digits, dots, inner hyphens;
≤253 chars). Anything containing a space, `;`, `|`, `&`, `$`, a backtick, or a
newline is rejected with `400`:

```js
function isValidHost(host) {
  if (host.length > 253) return false;
  if (net.isIP(host) !== 0) return true;
  return /^(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?)(?:\.(?:[a-zA-Z0-9](?:[a-zA-Z0-9-]{0,61}[a-zA-Z0-9])?))*$/.test(host);
}
```

The two layers are independent: `execFile` alone already defeats injection
(nothing reaches a shell), and the validator additionally keeps obviously-bad
input from ever reaching `ping` and tightens the accepted shape to what the
feature actually needs.

**Why a normal host check still works.** A real hostname like
`shop-printer.club` or an IP like `127.0.0.1` passes `isValidHost`, is pinged
exactly as before, and renders the same `up`/`down` card with ping's output. A
name that simply does not answer still returns a `down` card (ping exits
non-zero) rather than an error.

## 4. Patch verification (local Docker instance)

Patched image on `localhost:3208`:

- [x] **Injection dead.** `host=127.0.0.1; id; cat desk.txt` →
      `400 "Enter a hostname … or an IP address."` — no `uid=0`, no
      `REACH-7741`.
- [x] **Substitution dead.** `host=$(cat desk.txt)` → `400`.
- [x] **Pipe dead.** `host=localhost|whoami` → `400`.
- [x] **Normal IP check intact.** `host=127.0.0.1` → `200` card, status `up`,
      with ping's packet/time output.
- [x] **Normal hostname intact.** `host=shop-printer.club` → `200` card
      (status `down` when it does not resolve — expected).
- [x] **Empty host still 400**, and `/health` returns `{"ok":true}`.

## 5. Submission fields

- **Hosted URL:** `https://reach-ryanhenderson.fly.dev/` (Fly.io, region iad)
- **Date/time PoC verified:** 2026-12-13 (local Docker, original vs. patched)
- **Commit hash of the patch:** _`<fill in after the patch commit>`_
  (repo: `https://github.com/ryanhson/reach`)

### Optional hardening (beyond the required fix)

- **Drop root in the container.** The image runs as root; adding a non-root
  `USER` would shrink the blast radius of any future RCE and of `ping` itself.
- **Resolve-and-check the target** (as in the Preview SSRF fix) if host checks
  should be limited to public addresses rather than allowing probes of
  loopback/private neighbours.
- **Keep `desk.txt` out of the deployed image entirely** — treat `REACH-7741`
  as an operator secret rather than a file shipped alongside the app.
- **Response security headers** (`X-Content-Type-Options`, `X-Frame-Options`)
  are set at the edge in `fly.toml`.
