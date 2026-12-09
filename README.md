# webdesignmilton.ca

Static lead-generation site. Everything that is served lives in `public/`: plain HTML and CSS, self-hosted fonts and no JavaScript.

## Before launch: set the form inbox

The quote form posts to `https://formsubmit.co/YOUR_EMAIL`. Replace `YOUR_EMAIL` in `public/index.html` with the inbox that should receive leads. The first time someone submits the form, FormSubmit sends that inbox an activation email, and the form starts delivering once you confirm it.

## Deploy on Cloudflare (live as a Worker)

Live at https://webdesignmilton.ca/ as the Worker `webdesignmilton-ca`.

- `build-worker.mjs` bundles `public/` into one Worker script (`dist/worker.js`). `wrangler deploy` runs it automatically.
- The Worker does the whole URL policy, in one hop:
  - `http://` and `www.` get a 301 to `https://webdesignmilton.ca/`.
  - `/index.html`, `/privacy/`, `/privacy.html` and the `/thanks` variants get a 301 to the clean URL.
  - Unknown URLs get `404.html` with a real 404 status.
  - `/thanks` sends `X-Robots-Tag: noindex`.
  - `workers.dev` is turned off.
- To redeploy after editing anything in `public/`, run this in the repo folder:

  ```bash
  npx wrangler deploy
  ```

  Or connect the repo under Workers & Pages → the Worker → Settings → Builds, and every push to the production branch deploys.
- `public/_headers` and `public/_redirects` are kept for reference only. The Worker applies the same rules.

## URLs

- `/` is the landing page. `/privacy` is the privacy page. `/thanks` is the form thank-you page (noindex).
- Unknown URLs return a real 404 using `404.html`.

Don't add pages until there are 6 weeks of Search Console data. Don't link to the owner's other sites. The only external link is the footer link to shaheeralikhan.com.
