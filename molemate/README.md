# MoleMate landing page

Static, self-contained page served by GitHub Pages from `karlbaillie/apps`. No build step.

| URL | File |
| --- | --- |
| https://karlbaillie.github.io/apps/molemate/ | `index.html` |
| https://karlbaillie.github.io/apps/molemate/privacy/ | `privacy/index.html` |

Use this as the Play Console **Privacy policy** URL:

```text
https://karlbaillie.github.io/apps/molemate/privacy/
```

## Updating

- Policy text lives in `karlbaillie/molemate` at `docs/privacy-policy.md` and in
  `privacy/index.html`. Keep both in sync and bump the "Last updated" date.
- Icon and screenshots are copies from `karlbaillie/molemate` `store/`:

  ```bash
  cp store/icon-512.png apps/molemate/assets/
  cp store/screenshots/phone/{01-today,03-body-map,04-mole-detail}.png apps/molemate/assets/screenshots/
  ```

- Fonts are Spline Sans (SIL OFL, see `assets/fonts/OFL.txt`), same as the app.
