# Seinäkalenteri – Kotisivut

Staattinen kotisivusto **Seinäkalenteri**-Android-sovellukselle (GitHub Pages + Cloudflare).

## Tiedostot
- `index.html` – Etusivu (esittely, ominaisuudet, vaalea/tumma teema ja 2D/3D-puhelinmallit)
- `tietoturva.html` – Tietoturva- ja tietosuojaseloste
- `yhteystiedot.html` – Yhteydenottolomake (Web3Forms)
- `css/style.css` – Sivuston tyylit
- `assets/mockups/` – Viralliset 2D- ja 3D-puhelinmallit

## Viimeistely ennen julkaisua
1. **Gmail-lomake (`yhteystiedot.html`):** Hae ilmainen `access_key` osoitteesta [web3forms.com](https://web3forms.com) ja korvaa sillä `YOUR_WEB3FORMS_ACCESS_KEY`.
2. **Oma domain (`CNAME`):** Luo juureen `CNAME`-tiedosto, jonka sisältönä on oma domainisi (esim. `seinakalenteri.fi`).
3. **Google Play -linkki (`index.html`):** Kun sovellus on julkaistu Google Playssa, päivitä hero-osion `Tulossa Google Playhin` -painikkeen `href`-osoite oikeaan Play-kauppalinkkiin.

## Julkaisu GitHub Pagesiin
1. Luo uusi repositorio GitHubiin ja vie tiedostot sinne:
   ```bash
   git add .
   git commit -m "Julkaise Seinäkalenteri-kotisivut"
   git branch -M main
   git remote add origin https://github.com/<kayttajatunnus>/<repo>.git
   git push -u origin main
   ```
2. Avaa GitHub-repositoriossa **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)**
3. **Cloudflare DNS:**
   - Lisää juuridomainille (`@`) GitHub Pagesin `A`-tietueet (`185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`) tai `CNAME` → `<kayttajatunnus>.github.io`.
   - Pidä proxy-tila aluksi **DNS only** (harmaa pilvi), kunnes GitHubin **Enforce HTTPS** on aktivoitu. Jos kytket oranssin pilven päälle myöhemmin, aseta Cloudflaren SSL-tilaksi **Full (strict)**.
