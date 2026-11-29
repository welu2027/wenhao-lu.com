# Add the hidden birthday pages to wenhao-lu.com

This zip holds two prebuilt, static folders. Add them to the site exactly as they are.

| Folder | Served at | What it is |
| --- | --- | --- |
| `topsecret/` | `/topsecret/` | Passcode screen. A correct passcode unlocks and redirects to `/happybirthdayanya/`. |
| `happybirthdayanya/` | `/happybirthdayanya/` | Birthday game page. Visiting without the passcode redirects to `/topsecret/`. |

How it works: the personal photos are only in `happybirthdayanya/photos.bin`, encrypted (AES-GCM, key derived from the passcode with PBKDF2). The passcode itself is not stored anywhere in these files. The cartoon images in `happybirthdayanya/art/` are public-domain clip art.

## Steps

1. Copy `topsecret/` and `happybirthdayanya/` into the repository root, next to `ucl/`. Keep every file byte-for-byte. Do not edit, reformat, re-encode or optimize anything inside them (changing `photos.bin` or the inline scripts breaks the unlock).

2. `.prettierignore`: append these two lines so the pre-commit Prettier run leaves the folders alone:

   ```
   happybirthdayanya/
   topsecret/
   ```

3. `_config.yml`, three small edits:
   - Under `jekyll-minifier:` → `exclude:`, add the two folders so their HTML is not minified:
     ```yaml
     exclude: ["robots.txt", "assets/js/search/*.js", "happybirthdayanya/*", "topsecret/*"]
     ```
   - Under the existing `defaults:` list (the "Sitemap settings" block), add two scopes so the pages stay out of `sitemap.xml`:
     ```yaml
     - scope:
         path: "happybirthdayanya"
       values:
         sitemap: false
     - scope:
         path: "topsecret"
       values:
         sitemap: false
     ```
   - Nothing else in `_config.yml` changes. The folders have no front matter, so Jekyll copies them as static files (same as `ucl/`).

4. Do **not**: add nav links, add the paths to `robots.txt`, mention the passcode in any file, commit message or PR, or touch `worker/` or `wrangler.jsonc`. No worker changes are needed.

5. Verify locally (`docker compose up --build`, or `bundle exec jekyll build`):
   - `_site/topsecret/index.html`, `_site/happybirthdayanya/index.html`, `_site/happybirthdayanya/photos.bin` and `_site/happybirthdayanya/art/*` exist and are identical to the source files (`cmp` each one).
   - `_site/sitemap.xml` does not contain `topsecret` or `happybirthdayanya`.
   - In a browser at `http://localhost:8080/happybirthdayanya/` you are redirected to `/topsecret/`. (Unlocking needs the passcode, which the site owner has; Web Crypto only works on https or localhost.)

6. Commit with a plain message such as `Add hidden birthday page` and push to the main branch so the normal deploy runs.

## Notes

- To change the passcode or photos, the files must be rebuilt (the photos are encrypted with the passcode). Don't try to patch them by hand.
- Fonts load from Google Fonts; everything else is local to the two folders.
