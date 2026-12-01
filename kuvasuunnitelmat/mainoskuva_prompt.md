# Mainoskuvan prompt-suunnitelma — Digitaalinen Seinäkalenteri

## 1. Ladattu Google Play -badge ja käytettävät mallit

- **Suomenkielinen Google Play -badge (ladattu):** [`mallit/google_play_badge_fi.png`](../mallit/google_play_badge_fi.png) (`646 × 250 px`, läpinäkyvä tausta, *"LATAA SE Google Playsta"*).
- **Englanninkielinen vaihtoehto (olemassa oleva):** [`mallit/googleplay-badge-01-getit.width-1440.png`](../mallit/googleplay-badge-01-getit.width-1440.png) (`880 × 572 px`, *"GET IT ON Google Play"*).
- **Puhelimen mallikuva:** [`mallit/älypuhelin_samsung`](../mallit/älypuhelin_samsung) (`1500 × 976 px`, musta Samsung-älypuhelin U-lovella).
- **Sovelluksen näyttökuva (UI-referenssi):** [`kuvasuunnitelmat/moderni_clean/moderni_1_kalenteri_pysty.png`](moderni_clean/moderni_1_kalenteri_pysty.png).

---

## 2. Googlen badge-ohjeiden vaatimukset mainoskuvalle

Lähde: [Google Partner Marketing Hub – Lockups, icons, & badges](https://partnermarketinghub.withgoogle.com/brands/google-play/google-play/lockups-icons-badges/#badges)

1. **Käytä badgea, älä lockupia:** Sovelluksen lataamiseen ohjaavassa mainonnassa tulee käyttää *"Get it on Google Play"* / *"Lataa se Google Playsta"* -badgea, ei pelkkää Google Play -logoa/lockupia.
2. **Lokalisointi:** Kun mainos on suomenkielinen, käytä suomenkielistä badgea (`google_play_badge_fi.png`).
3. **Vähimmäiskoko:**
   - Digitaalisessa mainoksessa badgen korkeuden on oltava vähintään **28 px**.
   - Painetussa materiaalissa korkeuden on oltava vähintään **7,6 mm (0,3 tuumaa)**.
4. **Suoja-alue (Clear space):** Badgen kaikilla neljällä sivulla on oltava tyhjää tilaa vähintään **1/4 (25 %) badgen korkeudesta**.
5. **Tausta ja kontrasti:** Badgen saa sijoittaa vain **yksiväriselle tai yksinkertaiselle taustalle**, joka tarjoaa riittävän kontrastin mustalle badgelle (esim. puhdas vaalea tai pehmeä vaaleansininen/valkoinen tausta). Ei kuvioita tai kiireistä valokuvaa badgen taakse.
6. **Ei muokkauksia:** Badgen värejä, mittasuhteita tai elementtejä ei saa muuttaa, venyttää, rajata tai tehostaa (ei varjoja, hehkuja tai ääriviivoja). Google Play -logoa ei saa myöskään sijoittaa puhelimen näytön sisälle.
7. **Tärkeä työnkulkuohje tekoälykuvageneraattorille:** Koska kuvageneraattorit muuttavat tai vääristävät helposti virallisten badgejen tekstiä ja prisma-ikonia (mikä rikkoisi Googlen ohjeita), **jätä generoitavaan kuvaan selkeä, rauhallinen tila badgelle** ja liitä virallinen `mallit/google_play_badge_fi.png` lopulliseen kuvaan sellaisenaan jälkikäsittelyssä (tai käytä tarkkaa kuvakompositointia).

---

## 3. Pääprompti mainoskuvan luomiseen (Vaaka 16:9 / 1200×628 px)

Sopii käytettäväksi kuvareferenssien kanssa (`mallit/älypuhelin_samsung` + `moderni_1_kalenteri_pysty.png`).

```text
Create a clean, modern, high-converting digital advertisement banner (16:9 aspect ratio) for a Finnish mobile calendar app called "Digitaalinen Seinäkalenteri".

COMPOSITION & LAYOUT:
- Split two-column layout on a clean, minimal, solid soft off-white to very pale frost-blue gradient background (#F8FAFC to #EEF4FA) with plenty of breathing room.
- RIGHT SIDE (45% width): Place a realistic, sleek black Samsung smartphone based strictly on the provided reference image (mallit/älypuhelin_samsung — slim black bezel, small top U-notch, rounded corners), tilted slightly at a subtle, dynamic 3D angle facing left, casting a soft, natural studio shadow on a clean surface. Inside the phone screen, display the crisp calendar app UI from the reference screenshot (moderni_1_kalenteri_pysty.png: Finnish winter landscape header "Tammikuu", clean white monthly calendar grid with Finnish name days, red holidays, blue flag-day highlights, moon phases, and the blue "+" button).
- LEFT SIDE (55% width): Clean, uncluttered editorial layout on the solid light background.
  - Top-left: Minimalist app headline in crisp, modern dark-navy sans-serif typography:
    "Selkeä suomalainen seinäkalenteri"
  - Below headline: Short, clean subtitle in medium slate gray:
    "Nimipäivät, pyhät, kuunvaiheet ja omat muistiinpanot yhdellä silmäyksellä."
  - Below subtitle: Three subtle, minimal pill badges or clean bullet points with tiny monochrome icons:
    "100 % yksityinen • Ei tilejä • Toimii offline"
  - BOTTOM-LEFT RESERVED ZONE: Leave a completely empty, flat, solid light-colored area (at least 320x140 px equivalent visual space) with generous clear space around it for placing the official Google Play badge in post-production. Do NOT generate or draw any Google Play logo, badge, or store button inside the image.

STYLE & LIGHTING:
- Modern Clean Nordic UI aesthetic, bright soft studio lighting, crisp edges, high contrast, zero visual clutter, no busy background patterns or textures.
- Keep the phone screen sharp and legible. Do not place any Google Play icons on the phone screen.
```

---

## 4. Pystymallinen some-mainos (4:5 tai 9:16) — Vaihtoehtoinen prompti

```text
Create a clean, modern vertical mobile advertisement graphic (4:5 aspect ratio) for a Finnish calendar app "Digitaalinen Seinäkalenteri".

COMPOSITION & LAYOUT:
- Solid, clean, soft off-white background (#F8FAFC) with a subtle, smooth frost-blue upper glow—no patterns or distracting textures.
- TOP SECTION: Crisp dark-navy sans-serif headline centered:
  "Perinteisen seinäkalenterin selkeys puhelimessasi"
  Followed by a concise subtitle:
  "Nimipäivät • Pyhäpäivät • Muistiinpanot • 100 % yksityinen"
- CENTER SECTION: A realistic black Samsung smartphone matching the reference model (mallit/älypuhelin_samsung, thin black frame with U-notch) standing upright with a subtle 3D perspective and soft studio shadow, displaying the Finnish "Tammikuu" calendar interface (moderni_1_kalenteri_pysty.png).
- BOTTOM SECTION: A completely clean, flat, solid off-white footer area with ample empty margin on all sides, reserved for compositing the official Finnish Google Play badge ("LATAA SE Google Playsta") afterward. Do NOT generate any store badge, logo, or button text in the bottom area.

STYLE:
- Minimalist Scandinavian design, sharp typography, studio product photography look, high legibility.
```

---

## 5. Tarkistuslista ennen julkaisua (Google Play Badge Compliance)

- [ ] Käytetty virallista, ajantasaista suomenkielistä badgea ([`mallit/google_play_badge_fi.png`](../mallit/google_play_badge_fi.png)).
- [ ] Badge on lisätty kuvaan muokkaamattomana (ei väri-, mittasuhde-, rajaus- tai varjostusmuutoksia).
- [ ] Badgen korkeus on vähintään **28 px** (digitaalisena) tai **7,6 mm** (painettuna).
- [ ] Badgen ympärillä on suoja-aluetta vähintään **25 % badgen korkeudesta** joka suuntaan.
- [ ] Badgen tausta on tasainen ja riittävän kontrastinen.
- [ ] Puhelimen näytöllä ei ole Google Play -logoa.
