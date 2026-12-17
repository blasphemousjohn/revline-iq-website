RevLine.IQ website — Cloudflare Workers Static Assets

Files:
- public/index.html: website homepage
- wrangler.jsonc: tells Cloudflare to publish the public folder as static assets

Cloudflare Git deployment settings:
- Build command: leave blank
- Deploy command: npx wrangler deploy
- Path / root: /
- Do not add API tokens or environment variables for this static site.

Before launch, replace the empty Google Forms and LinkedIn URLs in the CONFIG object at the bottom of public/index.html. The contact email is already set to revline.iq@proton.me.
