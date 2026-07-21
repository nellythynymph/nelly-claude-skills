# Detection commands

Concrete commands for each check. These are starting points, not a substitute for judgment — adapt them to the project's stack. Examples lean on Postgres/Supabase and a JS/React front end because those are common, but the patterns generalise.

## Check 1 — Content honesty

**Seed / mock data in code:**
```bash
# Hardcoded record arrays and telltale keywords in data/source dirs
grep -rniE "mock|seed|sample|dummy|demo|faker|lorem|placeholder" src/ data/ --include=*.{js,jsx,ts,tsx,json}
# Arrays of objects that smell like fixtures
grep -rniE "=\s*\[\s*\{" src/ data/ --include=*.{js,ts,jsx,tsx}
# Invented social proof
grep -rniE "membersOnline|online now|followers|bookingsToday|activeNow|reviews\s*=" src/
```

**Fake rows in the live database** (hand these to the owner if you can't run them):
```sql
-- Test-looking accounts
select id, email, username, created_at from members
where email ilike '%test%' or email ilike '%example%' or email ilike '%+%@%'
   or username ilike '%test%';
-- Rows created in a single dev batch (adjust the window)
select date_trunc('minute', created_at) as batch, count(*) from members group by 1 order by 2 desc;
-- Anything feeding a public count/list — eyeball for people who don't exist
select id, username, display_name, published from members order by created_at;
```

## Check 2 — Identity and leak

**Layer A — static (files, git, metadata):**
```bash
# Legal name / personal identifiers (build the search list privately with the owner)
grep -rniF "<legal name fragment>" .
# Git authorship + deleted-but-in-history files
git log --format='%an %ae %cn %ce' | sort -u
git log --all --diff-filter=D --name-only | sort -u
# Image and document metadata
exiftool -Artist -Creator -GPS* path/to/images/*
```

**Layer B — derived identifiers:**
```bash
grep -rniE "split_part\s*\(\s*.*email|email.*split\(|localpart|local_part" .
```

**Layer B — what anon can read** (the decisive check):
```sql
-- Query as the anonymous role, then reset
set role anon;
select * from public.public_profiles limit 5;
select * from public.members limit 5;
reset role;
-- Find SECURITY DEFINER views (security_invoker not true) and functions
select relname from pg_class c join pg_namespace n on n.oid=c.relnamespace
  where relkind='v' and n.nspname='public';  -- then inspect each view's options
select proname, prosecdef from pg_proc where prosecdef;  -- prosecdef = security definer
```
```bash
# Or hit the auto-generated REST API directly with only the public/anon key
curl -s "$SUPABASE_URL/rest/v1/public_profiles?select=*&limit=5" -H "apikey: $ANON_KEY"
```
If real names, emails, or locations come back, that's a leak — regardless of what the UI shows.

## Check 3 — Secrets

```bash
# Repo working tree + known key prefixes
grep -rnE "sk_[a-zA-Z0-9]|sb_secret_|service_role|-----BEGIN|AKIA[0-9A-Z]{16}|xox[baprs]-" . \
  --exclude-dir={node_modules,.git}
# Git history (a deleted secret is still committed history)
git log -p -S 'sb_secret_' | head
# Built client bundle — nothing secret should be in what ships to browsers
grep -rnE "sk_[a-zA-Z0-9]|sb_secret_|service_role" dist/ build/ .next/ 2>/dev/null
```
A publishable/anon key in the client bundle is fine. A service-role or secret key there is not.

## Check 4 — Outsider verification

- Load the deployed URL in a logged-out/incognito session. Try to reach gated routes directly by URL. Confirm any age/access gate can't be skipped (no "skip", no reachable content before it).
- Load as a second, non-owner account. Confirm no other user's private data, admin controls, or role-gated views are visible.
- If you can't do this yourself, give the owner the exact URLs and the two roles (logged-out, second account) to check, and mark it an open verification.
