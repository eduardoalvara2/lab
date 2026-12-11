# lab

Static site served at `https://lab.eduardoalvara2.com` by GitHub Pages (branch `main`, root).
A place to publish prototypes and experiments and share them by direct link.

## Publish an artifact

1. Create `artifacts/<slug>/index.html` (lower case, hyphens). Keep it self-contained: its own
   CSS, JS and images inside that folder, no build step.
2. Commit and push to `main`. It is live a minute later at
   `https://lab.eduardoalvara2.com/artifacts/<slug>/`.

## Rules

- Everything here is public: the repository and the site. No secrets, no personal data, no
  private material from other people or teams.
- Pages are not listed on the home page and `robots.txt` asks crawlers to stay out. That keeps
  them out of search results; it does not make them private.
- `.nojekyll` turns Jekyll off, so files and folders are served exactly as committed.

## DNS

`CNAME` holds the custom domain. In Cloudflare, `lab` is a CNAME to `eduardoalvara2.github.io`,
DNS only (not proxied), so GitHub can issue and renew the certificate. Removing this repository
or its Pages site without removing that record leaves the name open to takeover: delete the DNS
record first.
