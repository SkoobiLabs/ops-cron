# ops-cron

The studio's cron **watchdog**. Since 2026-10-25 the scheduled jobs themselves (ask@ triage, AI pre-triage, domain and connector health, daily-ops, finance-weekly, cost-snapshot) run on admin's Vercel cron (`admin/vercel.json`); each run stamps a heartbeat row. This workflow calls `admin.skoobilabs.com/api/cron/watchdog`, which answers 503 when any job's last good run is older than its allowance — and a failed run emails the repo owner. GitHub's scheduler is too unreliable to *run* a 15-minute job (it delivered 6–8 of 96 a day) but fires often enough to *notice* hours of silence, and it does not run on Vercel, so it can see Vercel stop.

Lives in its own **public** repo because GitHub Actions minutes are free and unlimited on public repos. Nothing secret lives here: endpoint auth is the `CRON_SECRET` Actions secret.

See `.github/workflows/ops-cron.yml` for the full history (2026-07 Vercel outage, 2026-08 private-minutes incident, 2026-10 move back to Vercel with a watchdog).
