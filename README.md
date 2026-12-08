# Projektová stránka diplomovej práce

Statická stránka (HTML + CSS, bez externých požiadaviek) k práci
"Automatická detekcia a extrakcia údajov realitných inzerátov", FMFI UK, Projektový seminár 2.
Zdrojový kód práce nie je súčasťou repozitára a nie je verejný.

## Publikovanie cez GitHub Pages

1. Vytvorte na GitHube nový repozitár a pridajte ho ako remote
   (`git remote add origin <url>`), potom `git push -u origin main`.
2. V repozitári otvorte Settings -> Pages.
3. Source: "Deploy from a branch", Branch: `main`, priečinok `/ (root)`, Save.
4. Po minúte-dvoch je stránka na `https://<užívateľ>.github.io/<repozitár>/`.

Súbor `.nojekyll` vypína spracovanie Jekyllom. Materiály pridávajte do `materials/`
a uveďte ich v poli `READY` v `index.html` (viď `materials/README.md`).
