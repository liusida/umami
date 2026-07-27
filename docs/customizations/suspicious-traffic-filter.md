# Suspicious Traffic Filter

This deployment customizes `src/lib/prisma.ts` to exclude likely automated
traffic from analytics queries.

## Detection rules

A visit is excluded when it matches either pattern:

- At least 25 pageviews within 15 minutes, with at least 20 distinct paths or
  20 views of one path.
- No more than two pageviews, only on `/`, from a country/browser/OS/device
  combination seen at least 20 times across at least 14 days.

The second rule targets recurring homepage probes while preserving ordinary
one-off bounces.

## Configuration

The filter is enabled by default. Disable it with either environment variable:

```text
EXCLUDE=false
EXCLUDE_SUSPICIOUS_TRAFFIC=false
```

Restart Umami after changing the environment.

## Deployment

Commit and push changes from the deployment branch:

```bash
git pull --ff-only
git add <changed-files>
git commit -m "Describe the change"
git push
```

Update the server checkout and rebuild:

```bash
git pull --ff-only
pnpm install --frozen-lockfile
pnpm build
sudo systemctl restart umami
systemctl status umami --no-pager
```

Review any local server modifications before pulling. Do not commit database
dumps, environment files, dependencies, or build output.

## Limitations

- The filter supports PostgreSQL/Prisma, not ClickHouse.
- Recurrence detection adds query cost because it groups visits over the
  selected date range.
- Detection is behavior-based because analytics records do not contain raw IP
  addresses or raw user-agent strings.
