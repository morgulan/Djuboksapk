Flatni setup za SOUNDBOX PRO:
1. U korijen repozitorija stavi svoj index.html, package.json i capacitor.config.json.
2. GitHub Actions zahtijeva da workflow bude u .github/workflows/build-apk.yml (to se ne moze zaobici).
3. Workflow sam kopira index.html u _web/index.html tijekom builda.
