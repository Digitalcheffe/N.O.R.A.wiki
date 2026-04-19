# CLI Admin Tools

NORA ships a small administrative CLI (`nora-cli`) alongside the main server binary. It runs standalone against the SQLite database — the server process does not need to be running, and no HTTP login is required. Use it for recovery tasks where the UI is unreachable (lockout, forgotten admin password, lost MFA).

---

## Where the binary lives

| Context | Path |
|---|---|
| Source | [`cmd/nora-cli/main.go`](https://github.com/digitalcheffe/nora/blob/master/cmd/nora-cli/main.go) in the N.O.R.A repo |
| Shipped Docker image | `/app/nora-cli` (copied into the final stage's `WORKDIR`) |
| Local build | wherever you ran `go build ./cmd/nora-cli` |

The CLI links the same `repo` and `migrations` packages as the server, so the database schema is guaranteed to match.

---

## Database location

By default the CLI opens `/data/nora.db` — the same path the server uses inside the container. Override with the `NORA_DB_PATH` environment variable when running outside the container (for example, against a copy of the DB on your laptop):

```bash
NORA_DB_PATH=./nora-dev.db ./nora-cli password reset -account admin@example.com -password new-one
```

Do not run the CLI against the live DB file while the server is writing to it from another process — open a maintenance window or copy the DB first.

---

## Commands

### `password reset`

Resets a user's password by email. The new password is bcrypt-hashed (default cost) and written directly to the `users` table.

```
nora-cli password reset -account <email> -password <newpassword>
```

| Flag | Required | Description |
|---|---|---|
| `-account` | yes | Email address of the account to update |
| `-password` | yes | New plaintext password — will be hashed before storage |

Notes:

- The new password is **not** checked against the UI password policy — the CLI is deliberately a recovery tool. Pick something that satisfies your policy if the user will stay on it.
- Prints `Password updated successfully for <email> (<role>)` on success.
- Returns non-zero and prints to stderr if the account is not found or the database cannot be opened.

---

## Typical usage

### Running against a container

```bash
docker exec <container-name> /app/nora-cli password reset \
  -account admin@example.com \
  -password temporary-password-123
```

Tell the user to log in with the temporary password and change it immediately from their **Profile** page.

### Running from a local build

```bash
go build ./cmd/nora-cli
NORA_DB_PATH=/path/to/nora.db ./nora-cli password reset \
  -account admin@example.com \
  -password temporary-password-123
```

---

## What the CLI does not do

- It does not disable or reset TOTP. If a user is locked out by MFA, another admin must disable it from **Settings → Users → [User] → Two-Factor Authentication**. If no other admin exists, reset the admin's password here, then have them sign in (global MFA enforcement grants a grace login to complete setup) and clear their TOTP from Profile.
- It does not create users. Use the bootstrap environment variables (`NORA_ADMIN_EMAIL`, `NORA_ADMIN_PASSWORD`) for a fresh install, or the Settings UI afterwards.
- It does not provide a shell or interactive mode. Each invocation runs one command and exits.

---

## See also

- [User Management](user-management) — roles, MFA, password policy, and bootstrap admin
- [Jobs](jobs) — in-app background tasks (not recovery operations)
