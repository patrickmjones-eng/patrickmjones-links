# patrickmjones-links

Static short links for [pmj.link](https://pmj.link), generated with
[urlzap](https://github.com/brunoluiz/urlzap) and deployed to Cloudflare Pages.

## Add a redirect

Edit `config.yml` and add entries under `urls`:

```yaml
urls:
  github: https://github.com/patrickmjones-eng
  social:
    instagram: https://www.instagram.com/example
```

Commit and push to `main`. The workflow regenerates the redirect pages and
deploys them to Cloudflare Pages, so:

- `https://pmj.link/` redirects to `https://patrickmjones.com`
- `https://pmj.link/github/` redirects to the GitHub profile
- `https://pmj.link/social/instagram/` redirects to Instagram

The empty key (`''`) controls the root redirect.

## How it works

urlzap writes a small `index.html` for each key containing a
`<meta http-equiv="refresh">` redirect and a canonical link.

## Local preview

Download the archive for your OS and architecture from the
[urlzap releases page](https://github.com/brunoluiz/urlzap/releases), extract it,
and put the `urlzap` binary on your `PATH` (for example in `~/.local/bin`).

The tap referenced by urlzap's own README (`brunoluiz/urlzap`) no longer exists.
The current tap is `brunoluiz/tap`, but its formula is still v1.0.0 and only
ships a macOS amd64 binary, so use the release binary on Apple silicon.

Generate the site into `public/` and serve it:

```sh
urlzap generate
python3 -m http.server --directory public 8000
```

Then open `http://localhost:8000/` or `http://localhost:8000/<key>/`.

## Deployment setup

Add these in the repository’s **Settings → Secrets and variables → Actions**:

- Secret: `CLOUDFLARE_API_TOKEN` — token with Cloudflare Pages edit permission,
  plus Zone read and DNS edit if the workflow should manage the `pmj.link` record
- Secret: `CLOUDFLARE_ACCOUNT_ID`
- Variable: `CLOUDFLARE_PAGES_PROJECT` — defaults to `pmj-links` if unset

The workflow deploys to the Cloudflare Pages project named `pmj-links`
(override it with the `CLOUDFLARE_PAGES_PROJECT` variable) and attaches
`pmj.link` as a custom domain. If the token can access the `pmj.link` zone, it
also creates the proxied CNAME to `pmj-links.pages.dev`. Otherwise, add that
CNAME manually in the Cloudflare DNS dashboard. DNS and certificate activation
can take a few minutes, occasionally longer; use
`https://pmj-links.pages.dev/` in the meantime.
