# nagarajy.com: portfolio site

Plain static site, no build step.

- `index.html` home, `builds.html` all builds (served at `/builds`)
- `styles.css`, `favicon.svg`, `robots.txt`, `sitemap.xml`, `vercel.json`
- `assets/` screenshots, `og.jpg` (social preview), `Nagaraj_Yekkala_Profile.pdf`

## Go live: GitHub + Vercel + nagarajy.com

1. **GitHub:** create a new repository (e.g. `nagarajy-site`), then upload all files in this folder (Add file > Upload files) and commit.
2. **Vercel:** vercel.com > Add New > Project > import the repo. Framework Preset: Other. Leave build command and output directory empty. Deploy.
3. **Domain:** Vercel > Project > Settings > Domains > add `nagarajy.com` and `www.nagarajy.com`. Vercel shows the exact DNS records to add.
4. **Hostinger DNS:** hPanel > Domains > nagarajy.com > DNS / Nameservers > DNS records. Add what Vercel shows. Typically:
   - A record, name `@`, value `76.76.21.21`
   - CNAME record, name `www`, value `cname.vercel-dns.com`
   Delete any existing A or CNAME record for `@` or `www` that points to parking pages. Use the values Vercel displays if they differ.
5. Wait a few minutes to a few hours, then open https://nagarajy.com. Vercel issues HTTPS automatically.

## Updating
Edit a file on GitHub (or upload a new one) and commit. Vercel redeploys in about a minute.
- **Add a build:** copy a `<a class="card build">` block in `builds.html`, edit it, and update the counts (section heading, filter button, home page area card).
- **New PDF:** replace `assets/Nagaraj_Yekkala_Profile.pdf`.
- Open every build link once before launch.
