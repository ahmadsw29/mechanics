# Putting the mechanics app online

This folder is the complete website. It is plain static files: no build step, no server code.
User accounts and saved progress are handled by Supabase (free tier), which you connect in step 1.

Until `config.js` is filled in, the site still works, but without accounts: each visitor's
progress is saved only in their own browser.

## 1. Create the database and accounts backend (Supabase)

1. Create a free account at https://supabase.com and create a new project.
2. In the project, open the SQL Editor, paste the whole contents of `supabase.sql`, and run it.
   This creates one private row of progress per user. Each user can read and write only their own row.
3. Open Settings > API Keys. Copy the Project URL and the **publishable** key
   (it starts with `sb_publishable_`). If you only see a "Create new API keys" button, press it first.
   Never use a secret key in this site.
4. Open `config.js` in a text editor and replace the two placeholder values with them. Save.
5. Sign-up emails: by default Supabase asks each new user to confirm their email address, and the free
   plan sends only a few emails per hour. For a small launch, either turn off "Confirm email" in the
   project's Authentication settings (Email provider), or connect your own email sender there.

## 2. Put the folder online (any static host)

Upload this whole folder as it is. Any static hosting works, for example Netlify, Cloudflare Pages,
Vercel or GitHub Pages. Most of them let you drag the folder in or connect a GitHub repository.
`index.html` must stay at the top level, next to `config.js`.

## 3. Tell Supabase your site address

In the Supabase project's Authentication settings, under URL Configuration, set the Site URL to your
website's address (for example https://your-site.netlify.app). Confirmation emails link back to it.

## 4. Check it

1. Open the site, go to the "התקדמות" tab, and sign up with an email and password.
2. Answer a few questions.
3. Open the site on a second device, sign in with the same email, and check that the XP matches.

## On a phone

On iPhone: open the site in Safari, tap Share, then "Add to Home Screen". It gets its own icon and
opens full screen like an app. Android's browsers offer the same from their menu.

## What is stored

Per user: email and password (held by Supabase's sign-in system, not by this site's code), and one row with
XP, streak days, completed lessons, and per-question review history. Nothing else.
Signing out clears the progress from that device; it stays in the account.

## Files

- `index.html` – the whole app (lessons, practice engine, animations)
- `config.js` – your two Supabase values (the only file you edit)
- `supabase.sql` – run once in Supabase
- `supabase.js`, `katex.*`, `three.min.js`, `OrbitControls.js`, `fonts/` – libraries and fonts, bundled so the site has no outside dependencies
- `manifest.webmanifest`, `icon-*.png` – home-screen icon and app name
