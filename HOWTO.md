# HOW-TO: install and update hl7.lt

How to set up the server behind [hl7.lt](https://hl7.lt), and how to publish changes to the site. Page syntax and local preview are described in the [README](.github/README.md).

## How the site is served

The server stores no site files. nginx terminates HTTPS and proxies every request to GitHub Pages at `hl7lt.github.io`:

| URL on hl7.lt | GitHub Pages path | Repository | Published by |
|---|---|---|---|
| `/` | `/hl7lt-website/` | `hl7lt-website` (this one) | GitHub Actions, on every push to `main` |
| `/fhir/` | `/publication/` | [`publication`](https://github.com/HL7LT/publication) | GitHub Pages, from `docs/` on `main` |
| `/packages/` | `/publication/` | `publication` | same as `/fhir/` |

Content updates therefore never need a change on the server.

Do not set a custom domain or add a `CNAME` file in either repository. The [README](.github/README.md#deployment) explains the redirect loop this causes.

## Install the server

The live server runs Ubuntu 24.04 with nginx 1.24.0. The steps need root access, and ports 80 and 443 must be open.

1. Point the DNS `A` record of `hl7.lt` to the server. Certbot needs this to issue the certificate.

   ```bash
   dig +short hl7.lt
   ```

2. Install nginx and Certbot:

   ```bash
   sudo apt update && sudo apt install -y nginx
   sudo snap install --classic certbot
   sudo ln -sf /snap/bin/certbot /usr/bin/certbot
   ```

3. Copy [`ops/nginx/hl7lt.conf`](ops/nginx/hl7lt.conf) to `/etc/nginx/conf.d/hl7lt.conf` on the server.

   The config uses the `systemd-resolved` DNS resolver at `127.0.0.53`, the Ubuntu default. On other systems, change the `resolver` line.

4. Check the config and load it:

   ```bash
   sudo nginx -t && sudo systemctl reload nginx
   ```

5. Issue the certificate and turn on HTTPS:

   ```bash
   sudo certbot --nginx -d hl7.lt --redirect
   ```

   Certbot edits `/etc/nginx/conf.d/hl7lt.conf`. On the live server, `listen 80;` in the main block is replaced by:

   ```nginx
   listen 443 ssl; # managed by Certbot
   ssl_certificate /etc/letsencrypt/live/hl7.lt/fullchain.pem; # managed by Certbot
   ssl_certificate_key /etc/letsencrypt/live/hl7.lt/privkey.pem; # managed by Certbot
   ```

   and a second block redirects HTTP to HTTPS:

   ```nginx
   server {
       if ($host = hl7.lt) {
           return 301 https://$host$request_uri;
       } # managed by Certbot

       server_name hl7.lt;
       listen 80;
       return 404; # managed by Certbot
   }
   ```

   Certbot may also add lines for its default TLS options.

6. Check that automatic renewal works:

   ```bash
   sudo certbot renew --dry-run
   systemctl list-timers | grep certbot
   ```

7. Run the [checks](#check-the-live-site) below.

### Change the nginx config later

Edit the file on the server, then run `sudo nginx -t && sudo systemctl reload nginx`. Make the same change in `ops/nginx/hl7lt.conf`. Do not copy the repository file over the live one, because that removes the HTTPS lines.

## Set up GitHub Pages

This is already done. It is needed again only if the repository is recreated.

1. In **Settings → Pages**, set **Source** to **GitHub Actions**.
2. Leave **Custom domain** empty.
3. Run the **Publish site** workflow from the **Actions** tab.

## Push a change to the site

A push to `main` goes live without any further approval, so work on a branch and preview first.

1. Create a branch from the latest `main`:

   ```bash
   git fetch origin
   git switch --no-track -c my-change origin/main
   ```

2. Edit the pages in `source/pages/`. Update the English and the Lithuanian page together.

3. Preview the site (needs Node 20 or later):

   ```bash
   npx github:helex-solutions/mdbook dev --project .
   ```

   This runs the newest mdbook. The live site uses the version pinned in [`mdbook.yml`](.github/workflows/mdbook.yml).

4. Commit, push the branch and open a pull request:

   ```bash
   git add source
   git commit -m "Describe the change"
   git push -u origin my-change
   gh pr create --base main
   ```

5. Merge the pull request. This starts the **Publish site** workflow, which usually takes about a minute:

   ```bash
   gh run list --workflow mdbook.yml --limit 3
   ```

6. Check the page on hl7.lt. Browsers and the GitHub CDN may keep the old copy for up to 10 minutes.

To undo a change, revert its pull request and merge the revert. To publish again without a change, run `gh workflow run mdbook.yml`.

Implementation guides under `/fhir/` are released from the `publication` repository. See its [HOWTO](https://github.com/HL7LT/publication/blob/main/HOWTO.md).

## Check the live site

```bash
for page in / /lt/ /build /fhir/ /packages/package-feed.xml /no-such-page; do
  curl -s -o /dev/null -w "%{http_code} $page\n" "https://hl7.lt$page"
done
curl -s -o /dev/null -w "%{http_code} %{redirect_url}\n" http://hl7.lt/
```

Every path returns `200`, except `/no-such-page`, which returns `404`. The last command prints `301 https://hl7.lt/`.

## Known issues

Seen on the live site on 2026-12-21:

- **Some redirects leave hl7.lt.** Folder URLs without a trailing slash, such as `/lt`, `/packages` and `/fhir/base`, redirect to `https://hl7lt.github.io/...`. nginx does not rewrite these redirects by default when `proxy_pass` contains a variable. Adding one line to each `location` fixed it in a local nginx 1.24 test over plain HTTP. It is not applied to the live server:

  | Location | Line to add |
  |---|---|
  | `/fhir` | `proxy_redirect https://hl7lt.github.io/publication/ /fhir/;` |
  | `/packages` | `proxy_redirect https://hl7lt.github.io/publication/ /packages/;` |
  | `/` | `proxy_redirect https://hl7lt.github.io/hl7lt-website/ /;` |

- **`https://www.hl7.lt` shows a certificate error.** The name points to the server, but the certificate and `server_name` cover only `hl7.lt`.
