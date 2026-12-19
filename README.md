<div align="center">

<img src="mobile/macos/Runner/Assets.xcassets/AppIcon.appiconset/app_icon_256.png" width="96" height="96" alt="RustAdmin Logo" />

# RustAdmin

**Full-stack Rust + React admin console with dual-token JWT auth, RBAC, and responsive UI**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/RustAdmin?color=007aff&label=Release)](https://github.com/wangchaozhi/RustAdmin/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/RustAdmin?style=flat&color=f59e0b)](https://github.com/wangchaozhi/RustAdmin/stargazers)

**English** | [简体中文](README.zh-CN.md) | [日本語](README.ja.md)

[Download Latest](https://github.com/wangchaozhi/RustAdmin/releases/latest)

</div>

Harbor Admin Console — a full-stack Rust + React management dashboard with responsive desktop and mobile layouts.

## Features

- **Dual-token JWT authentication**: 15-minute Access Token + 7-day Refresh Token with hashed storage and token rotation.
- **RBAC permissions**: Built-in `admin` / `editor` / `viewer` roles, custom role creation with granular permission checkboxes, and endpoint-level authorization checks.
- **User management**: Search, pagination, create, edit, disable, and delete users (with self-protection guards).
- **Profile & sessions**: Edit profile, change password (verifies old password and revokes all active sessions upon change), view and revoke active login sessions.
- **System announcements**: Tiered severity levels (Notice / Important / Urgent), draft and publish workflow, per-user read tracking, and unread indicator badge in navigation.
- **Data export**: One-click CSV export for user lists and audit logs based on current search filters (with UTF-8 BOM for Excel compatibility).
- **Audit logs**: Automatically records logins and all write operations along with client IP addresses.
- **Dashboard**: User statistics, 7-day login trends, and recent activity feed.
- **Responsive UI**: Sidebar layout on desktop (`>=1024px`), top bar + bottom tabs on mobile, and automatic table-to-card transformation.

## Architecture

```text
backend/                      Rust (Axum 0.7 + SQLx + SQLite)
├── migrations/               SQL migrations run automatically on startup (0001 init / 0002 sessions & devices / 0003 announcements)
└── src/
    ├── main.rs               Bootstrap: logging, DB pool, migrations, CORS, routes
    ├── config.rs             Environment variable configuration
    ├── error.rs              Unified ApiError -> HTTP responses
    ├── state.rs              AppState (DB pool + config)
    ├── auth.rs               Argon2 hashing, JWT (with session sid) issue/verify, auth middleware, permission checks
    ├── perms.rs              Permission catalog (used by role editor and validation)
    ├── csv.rs                Minimal CSV generator (RFC 4180 escaping + UTF-8 BOM)
    ├── models.rs             Entities and request/response DTOs
    ├── repo/                 Data access layer (users / roles / tokens / audit / announce)
    └── routes/               HTTP handlers (auth / users / role / announce / export / misc)

frontend/                     React 18 + TypeScript + Vite
└── src/
    ├── api/client.ts         Fetch wrapper: token injection, automatic 401 refresh & retry, authenticated downloads (CSV)
    ├── store/auth.tsx        Auth Context: login, logout, session restore, refresh, permission checks
    ├── layouts/AdminLayout   Responsive shell (sidebar / bottom tabs, unread announcement badge)
    ├── pages/                Login · Dashboard · Users · Roles · Audit · Announcements · Profile
    └── styles.css            Design tokens + responsive styles
```

## Local Development

Backend (requires Rust 1.75+):

```bash
cd backend
cp .env.example .env        # Change JWT_SECRET!
cargo run                   # http://localhost:8080
```

Frontend (requires Node 18+):

```bash
cd frontend
npm install
npm run dev                 # http://localhost:5173, /api proxied to 8080
```

On first startup, a default admin account `admin / Admin@12345` is created automatically. Please change the password immediately after logging in.

## Docker

```bash
docker compose up --build
# Frontend: http://localhost:5173, Backend: http://localhost:8080
```

## Switching to PostgreSQL

1. In `Cargo.toml`, replace the `sqlite` feature of `sqlx` with `postgres`.
2. In `main.rs`, switch to `PgPoolOptions`, and update `AppState` to use `PgPool`.
3. Replace SQLite date functions in migration scripts (such as `date('now')`) with their PostgreSQL equivalents.
4. Set `DATABASE_URL=postgres://user:pass@host/db`.

Repository SQL queries are parameterized, so almost no repository changes are needed.

## Production Deployment Checklist

- [ ] Replace `JWT_SECRET` with a random string of at least 32 bytes
- [ ] Run `npm run build` for the frontend and serve it via Nginx/Caddy with `/api` reverse-proxied
- [ ] Enable HTTPS site-wide and set `FRONTEND_ORIGIN` to the production domain
- [ ] Add rate limiting to login endpoints (e.g., `tower-governor`)
- [ ] Configure periodic database backups; enable WAL mode if staying on SQLite
