# patrickmjones-links

Static short links for [pmj.link](https://pmj.link), generated with
[urlzap](https://github.com/brunoluiz/urlzap) and published with GitHub Pages.

## Add a redirect

Edit `config.yml` and add entries under `urls`:

```yaml
urls:
  github: https://github.com/patrickmjones-eng
  social:
    instagram: https://www.instagram.com/example
```

Commit and push to `main`. The workflow regenerates the redirect pages and
deploys them to the `gh-pages` branch, so:

- `https://pmj.link/github/` redirects to the GitHub profile
- `https://pmj.link/social/instagram/` redirects to Instagram

## How it works

urlzap writes a small `index.html` for each key containing a
`<meta http-equiv="refresh">` redirect and a canonical link. GitHub Pages serves
the generated files from `gh-pages`.

## Local preview

Install urlzap:

```sh
brew tap brunoluiz/urlzap
brew install urlzap
```

Generate the site into `public/` and serve it:

```sh
urlzap generate
python3 -m http.server --directory public 8000
```

Then open `http://localhost:8000/<key>/`.

## Deployment setup

The workflow deploys to the `gh-pages` branch. In the repository settings, set
**Pages → Build and deployment → Source** to **Deploy from a branch**, branch
`gh-pages`, folder `/ (root)`.

The `CNAME` file sets the custom domain to `pmj.link`. If the domain is not yet
pointed at GitHub Pages, configure these DNS records at the registrar:

| Type | Name | Value                |
| ---- | ---- | -------------------- |
| A    | @    | 185.199.108.153      |
| A    | @    | 185.199.109.153      |
| A    | @    | 185.199.110.153      |
| A    | @    | 185.199.111.153      |
| AAAA | @    | 2606:50c0:8000::153  |
| AAAA | @    | 2606:50c0:8001::153  |
| AAAA | @    | 2606:50c0:8002::153  |
| AAAA | @    | 2606:50c0:8003::153  |
