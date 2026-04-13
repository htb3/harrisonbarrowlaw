# Harrison T. Barrow III — Attorney at Law, PC

Personal website for Harrison T. Barrow III, Attorney at Law, PC. Hosted via GitHub Pages.

## Structure

```
index.html                  # Main site (single page)
images/
  harrison-barrow-attorney-cape-cod.jpg   # Attorney photo
```

## Hosting on GitHub Pages

1. Push this repository to GitHub (public or private with Pages enabled)
2. Go to **Settings → Pages**
3. Under **Source**, select **Deploy from a branch**
4. Select **main** branch and **/ (root)** folder
5. Click **Save** — the site will be live at `https://yourusername.github.io/repository-name` within a minute or two

## Custom Domain (optional but recommended)

To use a domain like `harrisonbarrowlaw.com`:

1. In **Settings → Pages → Custom domain**, enter your domain
2. At your domain registrar, add these DNS records:

| Type  | Name | Value              |
|-------|------|--------------------|
| A     | @    | 185.199.108.153    |
| A     | @    | 185.199.109.153    |
| A     | @    | 185.199.110.153    |
| A     | @    | 185.199.111.153    |
| CNAME | www  | yourusername.github.io |

3. Check **Enforce HTTPS** once the domain is verified (usually within 24 hours)

## Updating the Site

Edit `index.html` directly in GitHub's web editor, or clone the repo, make changes, and push.

## Notes

- All fonts load from Google Fonts (requires internet connection to render correctly)
- No build step required — pure HTML/CSS/JS
- To swap the photo, replace `images/harrison-barrow-attorney-cape-cod.jpg` with a new file of the same name
