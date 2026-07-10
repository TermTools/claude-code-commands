# RESURRECT — youtube/prompts/claude-code-commands

**Mothballed:** 2026-07-10 · **Why:** TermTools content brand, dormant — cmac triage 2026-07-10
**Canonical remote:** git@github.com:TermTools/claude-code-commands.git

## Fire it back up
```bash
git clone git@github.com:TermTools/claude-code-commands.git && cd claude-code-commands

# Restore secrets from the fleet vault (needs ~/.config/fleet/age.key):
FLEET=~/code/fleet
# (no env files were vaulted for this project)
```

## Stack & pins
- Stack: unknown · Runtime: <runtime>
- Package manager: <composer / npm / uv> · Lockfile: <lockfile> (committed)

## Build & run
```bash
<install command>
<run command>
```

## Database
- Engine: PostgreSQL · DB name: <db>
- Restore: `createdb <db> && <migrate/seed command>`   (regenerable — no dump vaulted)
  — OR, if mothballed `--with-db`:
  `createdb <db> && age -d -i ~/.config/fleet/age.key $FLEET/vault/youtube/prompts/claude-code-commands/db.sql.age | psql <db>`

## External services it talked to
- S3 bucket: `youtube/prompts/claude-code-commands-uploads` (EC2 instance-role creds, no keys in .env) — if used
- Sentry: flipvo-llc org (DSN in vaulted .env) — if wired
- Domains/DNS: <domain(s)> · Cron/scheduled: <none / artisan schedule / timers>

## Deploy target (if it ever shipped)
- Deploy: never deployed
- Branches: staging→smoke→prod same-SHA (fleet release convention)

<!-- bin/mothball filled what it could observe; top up the <…> placeholders. -->
