# AYAAN – Talking Funny Game (PWA)

## GitHub Pages par lagane ka tareeqa
1. GitHub par naya repo banao (e.g. `ayaan-game`).
2. Is folder ki saari files repo ke root mein upload karo:
   `index.html`, `manifest.webmanifest`, `sw.js`, `icons/`
3. Repo → Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `(root)` → Save.
4. 1-2 minute baad link milega: `https://USERNAME.github.io/ayaan-game/`
5. Phone ke Chrome mein link kholo → menu (⋮) → **Add to Home screen / Install app**.

## Notes
- Mic ke liye HTTPS zaroori hai (GitHub Pages HTTPS deta hai).
- Pehli dafa internet chahiye (three.js aur font cache hone ke liye), uske baad offline bhi chalega.
- Update dalne par `sw.js` mein `CACHE = 'ayaan-v1'` ko `v2` kar do.
