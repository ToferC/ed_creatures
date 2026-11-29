# Rust Web Starter — Plan

Goal: turn `ed_creatures` into a generic, up-to-date Rust web app boilerplate.

## Phase 0 — New repo (this step)
1. Create new GitHub repo.
2. Push `ed_creatures` history into it (keeps provenance).
3. Stop for review.

## Phase 1 — Strip Earthdawn domain
Remove:
- **Models:** `creature`, `attack`, `power`, `maneuver`, `talent`, `mask`, `spell`, empty `google_auth`.
- **Handlers:** `creatures`, `attacks`, `powers`, `maneuver`, `talents`, `masks`, `to_do`; domain forms in `forms.rs`; `search`, `creature_by_location`, `creature_by_tag` in `base.rs`.
- **Other:** `steps.rs`, `AppData.steps`, `database::pre_populate_creatures`.
- **Templates:** `attacks/`, `creatures/`, `maneuvers/`, `masks/`, `powers/`, `talents/`, `search_results.html`; domain links in `base.html`/`index.html`.
- **i18n:** domain strings in `*.ftl`.

Keep (the engine):
- Actix-web app, Tera templates, static files, Fluent i18n (en/fr), language toggle.
- Diesel/Postgres pool + embedded migrations.
- Users, roles, admin bootstrap, auth (login/logout/register), email verification, password reset.
- Error handling and error pages.

## Phase 2 — Database reset
- Squash migrations into one clean initial migration: `users`, `email_verification_code`, `password_reset_token`, `user_roles` enum.
- Regenerate `schema.rs` with `diesel print-schema`.

## Phase 3 — Upgrade dependencies (latest stable)
- Edition `2024`, current stable toolchain.
- `cargo upgrade --incompatible` then fix breakages, notably:
  - `actix-identity` / `actix-session` majors.
  - `rand` 0.9 API (`rng()`, `distr::Alphanumeric`).
  - `derive_more` 1.x/2.x (explicit features).
  - `dotenv` → `dotenvy`; `lazy_static` → `std::sync::LazyLock`.
  - `env_logger`, `strum`, `diesel`/`diesel-derive-enum`.
  - `rust-argon2` → `argon2` (RustCrypto) with `password-hash`.
  - Pin `fluent-templates` (no `*`).
- Drop unused crates: `deepl-api` (git dep), `Inflector`, `shrinkwraprs`, `regex` if unused, `serde_derive` (use `serde` `derive` feature).
- Email: replace `sendgrid` with `lettre` (SMTP, provider-agnostic) or keep behind a trait — decide in phase.
- Update Bootstrap static assets to latest 5.x.

## Phase 4 — Generic config & docs
- Rename crate/app (`APP_NAME`, binary, Dockerfile, docker-compose, Procfile).
- Clean `.env.example`, README (setup, structure, how to add a model).
- Add a minimal example resource (optional) showing model → handler → template pattern.

## Phase 5 — Quality gates
- `cargo fmt`, `cargo clippy -- -D warnings`, `cargo build --release`.
- Smoke test: run against Postgres in Docker, register/login/verify flows.
- GitHub Actions CI: fmt, clippy, build, test.

## Open decisions
- Email provider: `lettre` SMTP vs. keep SendGrid.
- GraphQL (`async-graphql`) endpoint alongside server-rendered pages?
- Keep Bootstrap or move to a lighter CSS approach?
