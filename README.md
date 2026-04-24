# N1CE Circle — Email System Presentation

A professional pitch deck built for N1CE Circle, explaining the automated recurring email system, the AI brain's decision-making pipeline, the referral + lottery loop, and the performance analytics behind it.

## Viewing the presentation

Open `presentation.html` in any modern browser.

No server. No build step. No dependencies. Double-click the file and it runs.

```
├── presentation.html      ← open this
├── assets/
│   └── logos/
│       └── n1ce-logo-white.png
└── README.md
```

## Navigation

| Action | Effect |
|---|---|
| Scroll wheel / trackpad | Move through sections |
| ↓ / ↑ arrow keys | Jump section by section |
| PageDown / PageUp | Same as arrows |
| Home / End | Jump to first / last section |
| Right-side nav dots | Click any to jump directly |

## Sections

1. **Overview** — cover slide with the N1CE logo
2. **The pipeline** — 5-stage AI brain workflow (Research → Ideate → Select → Review → Dispatch)
3. **The cadence** — 1–2 sends per week, planned ahead on a calendar
4. **Referral loop** — viral growth with lottery rewards
5. **Analytics** — performance numbers + time-to-blast visualization
6. **Ready** — professional closing

## Design notes

- **Dark glass UI** — premium frosted panels over drifting color orbs
- **Typography** — Anton (display, N1CE brand type) · Inter (body) · JetBrains Mono (technical labels)
- **Accent color** — Mango Rush `#FF5600` from the official N1CE brand palette
- **Responsive** — stacks cleanly on tablets and phones

## Hosting publicly (optional)

### GitHub Pages

1. Push this repo to GitHub
2. Repo **Settings → Pages → Source: `main` branch, root**
3. Access at `https://<username>.github.io/<repo-name>/presentation.html`

### Any static host

Drop the three files on Netlify, Vercel, Cloudflare Pages, S3 + CloudFront, or Nginx — no special config needed.

### Email / transfer

Zip the folder and send it. Recipient unzips and opens `presentation.html`. Works offline.

## Typography fallback

Fonts come from Google Fonts CDN. On first load they fetch; once cached, the presentation runs fully offline. If no internet, Anton falls back to Impact, Inter to system sans-serif — still readable.

## License

Proprietary — built by Tibor for N1CE Circle.
