# webdesignmilton.ca

Static lead-generation site. Everything that is served lives in `public/`: plain HTML and CSS, self-hosted fonts and no JavaScript.

## Before launch: set the form inbox

The quote form posts to `https://formsubmit.co/YOUR_EMAIL`. Replace `YOUR_EMAIL` in `public/index.html` with the inbox that should receive leads. The first time someone submits the form, FormSubmit sends that inbox an activation email, and the form starts delivering once you confirm it.

## Cloudflare Pages settings

- Framework preset: None. Build command: leave empty. **Build output directory: `public`**.
- Custom domains: add `webdesignmilton.ca` and `www.webdesignmilton.ca`.
- One-hop canonical host: add a Redirect Rule (Rules → Redirect Rules → Single Redirect):
  - When: `(http.host eq "www.webdesignmilton.ca") or (not ssl)`
  - Then: dynamic, `concat("https://webdesignmilton.ca", http.request.uri.path)`, status **301**, preserve query string.
  - Check with `curl -sIL http://www.webdesignmilton.ca`. You should see one 301, then a 200. If you see two hops, turn off SSL/TLS → Edge Certificates → Always Use HTTPS, because this rule already covers http.
- Turn on Web Analytics for the Pages project (it's cookie-free).
- `public/_headers` sends `noindex` on the `*.pages.dev` copies and on `/thanks`.

## URLs

- `/` is the landing page. `/privacy` is the privacy page. `/thanks` is the form thank-you page (noindex).
- Unknown URLs return a real 404 using `404.html`.
- Pages redirects `/privacy.html` and `/privacy/` to `/privacy`, and `/index.html` to `/`, with a 308.

Don't add pages until there are 6 weeks of Search Console data. Don't link to the owner's other sites. The only external link is the footer link to shaheeralikhan.com.
