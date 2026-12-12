# Nachiketha H R — Beyond the Surface

Live site: https://nachikethahr.vercel.app/

Static HTML/CSS/JavaScript portfolio. No dependencies or build process.

## Deployment
1. Extract this package and upload its contents to the root of the existing GitHub portfolio repository. Replace index.html with this version; preserve other existing files. Include the hidden .well-known directory.
2. Add the original Google verification file google0436b3b7b48bc0c7.html downloaded from Search Console to the same root (not included here).
3. In the connected Vercel project use Other, root ./, empty build command and output directory `.`. Commit to the production branch. Do not create a new project/domain.
4. Check the homepage, /robots.txt, /sitemap.xml, /llms.txt, /.well-known/security.txt and the Google verification URL. Verify ownership and submit sitemap.xml in Google Search Console, then request indexing for the homepage.

## Maintenance
- Only the homepage is in the sitemap: section anchors are not independent pages.
- AI search access is allowed; GPTBot training crawling is opted out by default. Remove that group if you prefer to allow it. llms.txt is optional and does not guarantee AI discovery.
- The security contact is the existing public portfolio email. Confirm you want to accept vulnerability reports there; renew security.txt before 2027-12-01.
- CSP permits only the exact inline scripts included in index.html. If you modify script contents (including JSON-LD), regenerate SHA-256 hashes in vercel.json before deploying. Inline CSS remains allowed for animation compatibility. No external APIs or fonts are used by the current site.
- Keep the original Google verification file unchanged. No private resume, phone number, fabricated achievements, or new photographs are included.
- Signature is still approximate; final font and original photography are pending.
- Before production sharing, check preview deployment and the browser console, then test on Firefox/Safari/mobile. Indexing is not guaranteed.
