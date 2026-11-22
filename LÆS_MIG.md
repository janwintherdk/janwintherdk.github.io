# JanW.com – hjemmeside (statisk, GitHub Pages)

Bygget 22/11 2026. Ingen byggetrin: ren HTML + `stil.css`.

- `/` forside · `/pakkeleg/` (+ `privatliv/`, `support/`) · `/misohunting/` (+ `privacy/`, `support/`)
- Kontaktmail står som `[KONTAKTMAIL]` – erstat alle steder før udgivelse:
  `grep -rl '\[KONTAKTMAIL\]' . | xargs sed -i '' 's/\[KONTAKTMAIL\]/din@adresse/g'`
- Udgivelse: GitHub-konto `janwintherdk`, offentligt repo + GitHub Pages fra `main`.
  Når JanW.com skal pege hertil: fil `CNAME` med `janw.com`, og hos DNS-udbyderen
  A-poster til 185.199.108.153 / .109.153 / .110.153 / .111.153 og `www` CNAME til `janwintherdk.github.io`.
- Lokal visning: preview-konfigurationen `janw-hjemmeside` (port 8795) viser en kopi i scratchpad.
