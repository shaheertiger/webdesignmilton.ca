# webdesignmilton.ca

Static lead-generation site. Everything that is served lives in `public/`: plain HTML and CSS, self-hosted fonts and no JavaScript.

## Before launch: set the form inbox

The quote form posts to `https://formsubmit.co/YOUR_EMAIL`. Replace `YOUR_EMAIL` in `public/index.html` with the inbox that should receive leads. The first time someone submits the form, FormSubmit sends that inbox an activation email, and the form starts delivering once you confirm it.

## Deploy on Cloudflare (Workers, same as your other sites)

\`wrangler.jsonc\` serves \`public/\` with Workers Static Assets, on \`webdesignmilton.ca\` and \`www.webdesignmilton.ca\` only. The workers.dev copy is turned off.

- Dashboard: Workers & Pages → Create → Import a repository → pick this repo. Leave the build command empty. The deploy command \`npx wrangler deploy\` is the default.
- Or from a terminal: run \`npx wrangler deploy\` in this folder.
- The domain must be a zone in the same Cloudflare account. Wrangler creates the DNS records for both custom domains.
- One-hop canonical host: add a Redirect Rule (Rules → Redirect Rules → Single Redirect):
  - When: \`(http.host eq "www.webdesignmilton.ca") or (not ssl)\`
  - Then: dynamic, \`concat("https://webdesignmilton.ca", http.request.uri.path)\`, status **301**, preserve query string.
  - Check with \`curl -sIL http://www.webdesignmilton.ca\`. You should see one 301, then a 200. If you see two hops, turn off Always Use HTTPS, because this rule already covers http.
- \`public/_redirects\` gives permanent 301s for \`/index.html\`, \`/privacy/\`, \`/privacy.html\` and the \`/thanks\` variants. Unknown URLs get \`404.html\` with a real 404 status.

## URLs

- `/` is the landing page. `/privacy` is the privacy page. `/thanks` is the form thank-you page (noindex).
- Unknown URLs return a real 404 using `404.html`.

Don't add pages until there are 6 weeks of Search Console data. Don't link to the owner's other sites. The only external link is the footer link to shaheeralikhan.com.
