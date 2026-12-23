# Backspace for DMs — Website

Static HTML & CSS website for **Backspace for DMs** (no frameworks, no build step, no external scripts, trackers, or fonts). Designed for GitHub Pages under a sub-path (`https://USERNAME.github.io/REPO/`) using relative links only.

## Files

- `index.html` — Landing page
- `privacy.html` — Privacy Policy
- `refund.html` — Refund Policy
- `terms.html` — Terms of Use
- `contact.html` — Contact & support page
- `style.css` — Light/dark responsive stylesheet shared by all pages
- `favicon.png` — Copied from `../icons/icon32.png`
- `screens/` — Real extension screenshots copied from `../notes/screens/`

## Placeholders & editable values to update before publishing

| Item | Where it appears | Notes |
| :--- | :--- | :--- |
| `{SUPPORT_EMAIL}` | `index.html`, `privacy.html`, `refund.html`, `terms.html`, `contact.html` | Replace with your real support email address |
| `#CHROME_STORE_LINK` | `index.html` (Hero and Pricing buttons) | Replace with your Chrome Web Store listing URL |
| `#PAYMENT_LINK` | `index.html` (Hero and Pricing buttons) | Replace with your Razorpay payment link |
| `₹499` / `₹299` · Launch price (`{PRICE}`) | `index.html` (`#pricing` section only) | Must match `PRICE_TEXT`, `REGULAR_PRICE_TEXT`, and `SHOW_LAUNCH_PRICE` in `../pricing.js` |
| `7 days` (refund window) | `refund.html` (heading and two paragraphs) | Update if you change the refund window |
| `{TODO: confirm with payment provider}` | `refund.html` (processing time bullet) | Replace with Razorpay's actual refund timeline (e.g. 5–7 business days) |
| `We reply within 2 days.` | `contact.html` (under Support email) | Editable response-time promise |

## Deploying to GitHub Pages

1. Create a new public repository on GitHub (for example, `backspace-for-dms`).
2. Copy the contents of `/site` (not the parent extension folder) into the root of that repository, then commit and push to `main`.
3. Open the repository on GitHub and go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait a minute for GitHub Pages to build. Your site will be live at `https://USERNAME.github.io/REPO/`.
