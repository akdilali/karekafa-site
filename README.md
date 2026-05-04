# KareKafa — Release Site

Static privacy policy and support pages for the KareKafa iOS app.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page |
| `privacy.html` | Privacy Policy (TR + EN summary) |
| `support.html` | Support page + FAQ |
| `styles.css` | Shared stylesheet |

No JavaScript. No external dependencies. No tracking.

## GitHub Pages Setup

1. Push this folder to a GitHub repository (or use the `/docs` folder of the existing repo).
2. Go to **Settings → Pages**.
3. Under **Source**, select **Deploy from a branch**.
4. Choose branch `main` (or `master`) and folder `/root` (or `/docs` if placed there).
5. Click **Save**.
6. GitHub assigns a URL: `https://<username>.github.io/<repo-name>/`

Wait ~1 minute for the first deployment to complete.

## App Store Connect URLs

Once GitHub Pages is live, enter these URLs in App Store Connect under the app's listing:

| Field | URL |
|---|---|
| **Privacy Policy URL** | `https://<username>.github.io/<repo-name>/privacy.html` |
| **Support URL** | `https://<username>.github.io/<repo-name>/support.html` |

Replace `<username>` and `<repo-name>` with actual values.

## Contact

karekafaapp@gmail.com
