# Social Lock website

Static website (no build step) for the Social Lock Android app.

| Route | File |
|---|---|
| `/` | `index.html` |
| `/privacy-policy/` | `privacy-policy/index.html` |
| any unknown URL | `404.html` |

## Publish on GitHub Pages
1. Create a repository and upload **everything in this folder** to the root of the `main` branch.
2. Repo **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)`** → Save.
3. After a minute the site is live at `https://<username>.github.io/<repo>/`
   and the policy at `https://<username>.github.io/<repo>/privacy-policy/`.

Use the policy URL in the Google Play Console (App content → Privacy policy).

All links are relative, so it works on a project URL, a user site or a custom domain.

## Updating the APK
Replace `downloads/SocialLock-1.0.apk`, then update the version, size and SHA-256 in the `#download` section of `index.html` (`sha256sum file.apk`). GitHub's web uploader accepts files up to 25 MB; use git for larger ones (limit 100 MB).

## Things to review before publishing
- When the app is on Google Play, swap the Download buttons for your Play link.
- Contact email `meteorlab75@gmail.com`.
- Policy dates in `privacy-policy/index.html`; keep them current when you change anything.
