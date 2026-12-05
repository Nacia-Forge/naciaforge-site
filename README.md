# naciaforge-site

Nacia Forge public website: naciaforge.com (English) and fr.naciaforge.com (French).
One repository, two folders. Each folder is one site.

| Folder | Live address | Cloudflare Pages project | Build output directory |
| --- | --- | --- | --- |
| `en/` | naciaforge.com (+ www) | naciaforge-en | `en` |
| `fr/` | fr.naciaforge.com | naciaforge-fr | `fr` |

Build command: leave empty. Framework preset: None.

## What is where
- `en/index.html` homepage · `en/supply-chains-act/index.html` Supply Chains Act page
- `fr/index.html` accueil · `fr/loi-chaines-approvisionnement/index.html` page de la Loi
- `en/NF-1.png`, `fr/NF-1.png` logo (one copy per site)
- `en/documents/`, `fr/documents/` PDFs (see the README.txt inside each)
- `_backup-before-dec4/` previous site, incl. the old chatbot. Not published.

## How to make a change
1. On github.com, open the file and click the pencil icon. Ctrl+F finds the text.
2. Make the change, click **Commit changes**. Cloudflare publishes it in about a minute.
3. Hard-refresh (Ctrl+Shift+R) and check. Change both languages in the same session.

## Rollback
Cloudflare > Workers & Pages > project > Deployments > earlier deployment > Rollback,
or on GitHub open the commit and click Revert.
