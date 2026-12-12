# RLL — RednoxX Levels List

This is the first database-backed RLL website starter. It uses a static HTML frontend, Supabase Auth + PostgreSQL, and can be hosted on Vercel's free Hobby plan for a personal/non-commercial project.

## What's included

- Public demonlist backed by Supabase.
- Visitor sign-up and login.
- Signed-in users can submit completion records with evidence links.
- Records start as `pending`.
- Only the account you promote to `admin` can add/edit/delete demons and approve/reject submissions.
- Row Level Security (RLS) policies enforce permissions in the database, not just in the UI.

## Step 1 — Create Supabase project

1. Go to https://supabase.com/ and create a free project.
2. Save your database password somewhere private.
3. Open **SQL Editor** → **New query**.
4. Paste all of `supabase-schema.sql` and run it.
5. Go to **Project Settings → API** (or **Data API / API Keys**, depending on dashboard version). Copy the Project URL and the **publishable key** (or legacy `anon` key). Never use `service_role` or a secret key in the website.

## Step 2 — Configure the website

1. Make a copy of `config.example.js` named `config.js`.
2. Put your Supabase Project URL and publishable/anon key into `config.js`.
3. Do not publish `service_role` or database passwords. The publishable/anon key is designed to be used in the browser when RLS is configured correctly.

## Step 3 — Create your owner account

1. Open the site locally after configuring it.
2. Go to Account and create an account with the email you want to use as the RLL owner.
3. Confirm your email if Supabase asks you to.
4. In Supabase **SQL Editor**, run this query, replacing the email with your exact signup email:

```sql
update public.profiles p
set role = 'admin'
from auth.users u
where p.id = u.id
  and lower(u.email) = lower('YOUR_OWNER_EMAIL_HERE');
```

5. Sign out and sign in again. The Admin tab should appear.

Important: only run the owner-promotion query for your own account. Do not expose the Supabase dashboard credentials. Do not add an admin signup form.

## Step 4 — Publish free with Vercel

1. Create a GitHub account if you don't already have one.
2. Create a new repository, for example `rednoxx-levels-list`.
3. Upload `index.html`, `config.js` and the other project files. Do not upload private passwords or service-role keys.
4. Go to https://vercel.com/ and sign in with GitHub.
5. Choose **Add New → Project**, import your repository and deploy.
6. Vercel will give you a public `*.vercel.app` address.

For a static HTML project, no build command is needed. Set the output directory to `.` if Vercel asks.

## Step 5 — Configure Supabase Auth URLs

In Supabase **Authentication → URL Configuration**:
- Set Site URL to your deployed Vercel URL.
- Add the deployed URL to Redirect URLs.
- During local testing, add the local URL you use as well.

You may also need to configure email confirmation and SMTP settings. Supabase's default email service has sending limits; for a public launch, review its current Auth limits and email configuration.

## Security notes

- Never put the Supabase `service_role` key or database password in `config.js`.
- RLS is enabled on all tables.
- New accounts are always created as `user`; the browser cannot choose its own role.
- Admin permissions are checked by PostgreSQL policies.
- The website is an early starter. Before a public community launch, add rate limiting / anti-spam protections, moderation rules, record appeal/audit tools, and test the policies with a non-admin account.
- The current admin approval action changes record status only. It does not automatically award points or alter demon placements; those rules should be designed and agreed before enabling automatic scoring.

## Files

- `index.html` — website and admin UI
- `config.example.js` — safe configuration template
- `supabase-schema.sql` — database tables, trigger and RLS policies
