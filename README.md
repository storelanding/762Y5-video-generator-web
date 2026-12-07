# Ai Video Generator website

The static site lives at the repository root. Preview it with any static HTTP server. There is no build command.

- **Cloudflare Pages** — In Workers & Pages, connect the Git repository and select the None framework preset. Leave the build command empty and set the output directory to `/`. Add the domain under Custom domains.
- **Vercel** — Import the repository and select the Other framework preset. Leave the build command empty and set the output directory to `.`. Add the domain under Settings → Domains.

Use the same domain for `/app-ads.txt` and the developer website in Google Play. Use `/policies.html` on that domain as the Privacy Policy URL in Google Play.

The ad file contains the configured comment. When seller records are supplied, copy the configured lines into the file verbatim.
