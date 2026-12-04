# sidenote.md website

The public website for [SideNote](https://sidenote.md): collaborative Markdown publishing with comments, organizations and AI agents.

> **Don't edit this repository by hand.** It is generated. The source lives in the `site/` folder of the private monorepo `sidenote-md/sidenote`, and every publish replaces everything here.

## How it works

1. Someone changes `site/` on `main` in `sidenote-md/sidenote`.
2. The workflow `.github/workflows/pages.yml` there copies `site/` into this repo (`sidenote-md/sidenote-md.github.io`, branch `main`).
3. GitHub Pages serves this repo at https://sidenote.md (and https://sidenote-md.github.io).

The site is plain static HTML. There is no build step.

## Waitlist

The "Join the waitlist" form is a plain HTML form that posts to the server's `/waitlist`. The server stores the address in the `waitlist` table (email and when they joined) and redirects to the home page with `?waitlist=joined`, `invalid` or `busy`, which the page shows as a message.

In production the app lives at sidenote.md, so the form and the redirect are same-origin and need no setting. Until then this page is on GitHub Pages and the app on app.sidenote.md, so the form posts to `https://app.sidenote.md/waitlist`, the server needs `WAITLIST_SITE_URL=https://sidenote.md` in `deploy/.env` to send people back here, and `deploy/set-password.sh` keeps `/waitlist` outside the test server's password. When the app moves to sidenote.md, change the form's `action` to `/waitlist` and remove `WAITLIST_SITE_URL`.

Spam protection is a hidden `website` field (bots fill it in and are quietly ignored) and 10 sign-ups per IP per hour.

At launch, export the list and import it into a Resend audience, then send the launch email as a Resend broadcast, which adds the unsubscribe link the form promises:

```sh
docker compose -f deploy/docker-compose.yml exec -T postgres \
  psql -U sidenote -c "\copy (SELECT email, created_at FROM waitlist ORDER BY created_at) TO STDOUT CSV HEADER" > waitlist.csv
```

To remove someone who asks: `DELETE FROM waitlist WHERE email = '...';`

## Setup (already done, kept here for reference)

| What | Where |
| --- | --- |
| Deploy key `pages-deploy`, write access | This repo → Settings → Deploy keys (public half) |
| Secret `PAGES_DEPLOY_KEY` | `sidenote-md/sidenote` → Settings → Secrets → Actions (private half) |
| Deploy keys allowed | Org settings → Member privileges → Deploy keys |
| Pages source | This repo → Settings → Pages → Deploy from a branch, `main`, `/ (root)` |
| Custom domain | `CNAME` file (comes from `site/CNAME`) + DNS below |

To rotate the key, generate a new pair (`ssh-keygen -t ed25519 -C pages-deploy -f pages_deploy`), replace the deploy key and the secret, and delete the local files.

## DNS for sidenote.md

| Type | Name | Value |
| --- | --- | --- |
| A | `@` | `185.199.108.153` |
| A | `@` | `185.199.109.153` |
| A | `@` | `185.199.110.153` |
| A | `@` | `185.199.111.153` |
| AAAA | `@` | `2606:50c0:8000::153` |
| AAAA | `@` | `2606:50c0:8001::153` |
| AAAA | `@` | `2606:50c0:8002::153` |
| AAAA | `@` | `2606:50c0:8003::153` |
| CNAME | `www` | `sidenote-md.github.io` |

Then tick **Enforce HTTPS** in this repo's Pages settings.
