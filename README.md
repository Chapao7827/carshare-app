# CarShare

The GitHub web upload keeps selected files at the repository root. The full Supabase project tree (configuration, Edge Functions, and SQL migrations) is included in `supabase-source.zip`. Extract it at the repository root to restore the `supabase/` paths used by the setup and deploy instructions below.

Browser app for a private car-sharing group (up to six people), using Supabase Auth, Postgres RLS, Realtime, and Edge Functions. Members sign in with a one-time email code; they do not set passwords.

## Set up Supabase

1. The base tables already exist in your project, so **do not run** `202612060001_carshare.sql`; that file creates the tables from scratch.
2. Before the upgrade, check for existing active booking overlaps with the query below. If any rows appear, resolve those times first; the new database rule will reject overlapping active bookings.
3. Run `supabase/migrations/202612060002_harden_existing.sql` in the Supabase SQL Editor. It adds the server-side workflows and security rules to the existing CarShare tables.
4. If the app reports permission denied for table group_members, run supabase/migrations/202612060003_grant_member_select.sql. It grants authenticated reads while existing RLS policies continue to limit rows; invite_links stays excluded.
4. Configure Auth → URL Configuration with the eventual app URL and local development URL. Enable email OTP. Configure a working SMTP sender before inviting all members; Supabase's default email sender has low-volume limits.
5. Deploy the two Edge Functions from this repository: `invite-links` and `redeem-invite`. The Supabase function environment supplies the service-role secret. It stays server-side and must never be copied into `config.js`.
6. The project URL and `sb_publishable` key are already in `config.js`. A publishable key is intended for the browser; RLS and the server functions enforce access.

Overlap check (run in the SQL Editor):

```sql
select a.id as booking_a, b.id as booking_b, a.group_id,
       a.starts_at as a_starts_at, a.ends_at as a_ends_at,
       b.starts_at as b_starts_at, b.ends_at as b_ends_at
from public.bookings a
join public.bookings b on b.group_id=a.group_id and b.id>a.id
where a.status='active' and b.status='active'
  and tstzrange(a.starts_at,a.ends_at,'[)') && tstzrange(b.starts_at,b.ends_at,'[)');
```

The app allows at most six group members. Invite links are random, one-use links. The database stores only their SHA-256 hashes. Only the group owner can create, list, or revoke links. A recipient first verifies their email, then redeems the link through the Edge Function.

Deploy only after you're ready to publish the backend functions. From the project root, with the Supabase CLI installed:

```powershell
supabase login
supabase functions deploy invite-links --project-ref ygyznugydvuzthnoltji
supabase functions deploy redeem-invite --project-ref ygyznugydvuzthnoltji
```

The deploy commands publish these two server functions to the existing Supabase project. They do not publish the static app or create a public website URL.

## Run locally

Serve this folder over HTTP (for example with any static file server) and open its local URL. Opening `index.html` directly as a `file:` URL will not work with module imports or Supabase Auth redirects. Add that local URL to Supabase Auth's allowed redirect URLs.

## Publish later

The app is static and can be deployed from the repository root to a static web host. The site itself may have a public URL; private data remains behind email authentication, RLS, and invite redemption. Add the final host URL to Supabase Auth's redirect allow-list and configure `config.js` as the host's public build-time file. Publishing or enabling a paid service has not been done.

### GitHub Pages option

The agreed hosting option is GitHub Pages using a public repository and its free `github.io` URL. The whole repository, including the frontend and Supabase function source, will be visible publicly. The publishable key in `config.js` is designed for browser exposure; do not add a service-role/secret key, passwords, user emails, or real booking data to the repository.

The app's `index.html` and `config.js` are already at the repository root. Once the public repository and Pages URL exist, set that URL as the Supabase Auth Site URL and allow the same path for email redirects. Do this before testing the email-code flow. The Pages site being public does not make the group's database public; RLS and authenticated sessions enforce group access.

## Main paths

- `index.html`: responsive German UI, email-code sign-in, calendar, recurring bookings, profile name, requests, and invite controls.
- `supabase/migrations/202612060001_carshare.sql`: full schema for a new project only.
- `supabase/migrations/202612060002_harden_existing.sql`: additive upgrade for the existing CarShare schema, including RLS tightening, concurrency-safe overlap prevention, six-member limit, and transactional functions.
- `supabase/functions/invite-links`: owner-only creation, listing, and revocation. Raw tokens are returned only once at creation.
- `supabase/functions/redeem-invite`: authenticated redemption; validates through the database transaction and attaches the user to the group.
- `config.js`: browser configuration. It contains only the public publishable key and is safe to include in a static app deployment. Never put a service-role/secret key here.

## Checks and limitations

Source review confirms that the browser contains no service-role key, invite tokens are hashed before storage, invite redemption is transactional, the group limit is checked server-side, booking overlaps are rejected by a database constraint, and takeover responses use owner-checked RPCs. End-to-end checks need the migration applied, both functions deployed, email OTP configured, and the publishable key set. This workspace has not been connected to the Supabase project, so remote Auth, Realtime, Edge Functions, and real multi-phone sync have not been tested here.
