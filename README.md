# uptiqmedia-apex

Serves the bare domain `uptiqmedia.com` over GitHub Pages (which issues its certificate) and
forwards every path to `https://www.uptiqmedia.com`, where the site lives (Cloudflare Pages).
Wix could no longer renew the bare domain's certificate once `www` pointed away from it.
