# User Management

NORA has a built-in user system with roles, multi-factor authentication, and configurable password policies. Manage users at **Settings → Users** (admin only).

---

## Roles

| Role | Capabilities |
|---|---|
| **admin** | Full access — configure apps, infrastructure, settings, and manage users |
| **member** | Read-only access to dashboard, events, checks, and infrastructure views |

The first user created during setup is always an admin. Admins can create additional users and assign their roles.

---

## Creating Users

Admins can create users at **Settings → Users → + New User**.

| Field | Description |
|---|---|
| Email | Used for login and digest delivery |
| Password | Must meet the configured password policy |
| Role | admin or member |

Optionally send an invite email to the new user with their credentials (requires SMTP to be configured).

---

## Password Policy

Configure minimum password requirements at **Settings → Security → Password Policy**.

| Requirement | Description |
|---|---|
| Minimum length | Default: 8 characters |
| Require uppercase | At least one uppercase letter |
| Require numbers | At least one digit |
| Require special characters | At least one special character |

Existing passwords are not retroactively invalidated when policy changes, but users are prompted to update on next login if their password no longer meets the new requirements.

---

## TOTP / MFA

NORA supports time-based one-time passwords (TOTP) compatible with any standard authenticator app — Google Authenticator, Authy, Bitwarden Authenticator, etc.

### Enrolling MFA (User-Initiated)

1. Go to your **Profile** (avatar in the sidebar → Profile)
2. Click **Set Up Two-Factor Authentication**
3. Scan the QR code with your authenticator app
4. Enter the 6-digit code to confirm enrollment
5. Save your backup codes somewhere safe

Once enrolled, NORA will prompt for a TOTP code after each password login.

### Admin MFA Management

Admins can enroll or disable MFA for any user from **Settings → Users → [User] → Two-Factor Authentication**.

If a user loses access to their authenticator app, an admin can disable MFA for their account so they can log back in and re-enroll.

---

## Global MFA Enforcement

Admins can require all users to have MFA enabled at **Settings → Security → Require MFA**.

When global MFA enforcement is on:
- Users without MFA enrolled are prompted to enroll immediately after their next login
- They have a **grace login** — they can complete one session to set up MFA before being blocked
- Admins can grant individual users a permanent exemption (e.g., a service account) from **Settings → Users → [User] → Exempt from MFA requirement**

---

## Bootstrap Admin

For fresh installs, seed the initial admin account without going through the UI by setting environment variables:

```yaml
environment:
  - NORA_ADMIN_EMAIL=admin@example.com
  - NORA_ADMIN_PASSWORD=your-secure-password
```

NORA only reads these variables when the users table is empty. Once any user exists, these variables are ignored. Remove them from your compose file after the first run.

---

## Password Reset

Admins can reset any user's password from **Settings → Users → [User] → Reset Password**. The new password must meet the current password policy.

Users can change their own password from their **Profile** page.
