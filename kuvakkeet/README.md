# Kalenterisovelluksen käyttöliittymäikonit ja -symbolit

Tämä kansio sisältää kaikki kalenterisovelluksen käyttöliittymässä tarvittavat 29 symbolia ja kuvaketta ohjeen [`suunnitelma/16_vektorikuvakkeiden_ja_symbolien_lista.md`](../suunnitelma/16_vektorikuvakkeiden_ja_symbolien_lista.md) mukaisesti.

## Kansiorakenne

- [`png/`](./png/): Kaikki 29 symbolia korkearesoluutioisina (512×512 px) PNG-kuvina läpinäkyvällä taustalla.
- [`vektori_svg/`](./vektori_svg/): Kaikki 29 symbolia W3C SVG -vektorimuodossa (`viewBox="0 0 24 24"` / `viewBox="0 0 108 108"`).
- [`vektori_android_xml/`](./vektori_android_xml/): Kaikki 29 symbolia suoraan Android Studio / Jetpack Compose -yhteensopivina Android VectorDrawable XML -tiedostoina (`res/drawable/`).

---

## Luettelo tuotetuista kuvakkeista (29 kpl)

### Kategoria A: Toiminto-, painike- ja indikaattorikuvakkeet (13 kpl)
| # | Tunniste | Kuvaus | PNG | SVG | Android XML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 1 | `ic_chevron_left` | Vuosi- ja kuukausivalitsimen vasen nuoli | [PNG](png/ic_chevron_left.png) | [SVG](vektori_svg/ic_chevron_left.svg) | [XML](vektori_android_xml/ic_chevron_left.xml) |
| 2 | `ic_chevron_right` | Vuosi- ja kuukausivalitsimen oikea nuoli | [PNG](png/ic_chevron_right.png) | [SVG](vektori_svg/ic_chevron_right.svg) | [XML](vektori_android_xml/ic_chevron_right.xml) |
| 3 | `ic_action_add` | Päätoimintopainike `+` (uusi muistiinpano) | [PNG](png/ic_action_add.png) | [SVG](vektori_svg/ic_action_add.svg) | [XML](vektori_android_xml/ic_action_add.xml) |
| 4 | `ic_action_delete` | Tyhjennä / poista (roskakori) | [PNG](png/ic_action_delete.png) | [SVG](vektori_svg/ic_action_delete.svg) | [XML](vektori_android_xml/ic_action_delete.xml) |
| 5 | `ic_action_close` | Peruuta / sulje risti (`✕`) | [PNG](png/ic_action_close.png) | [SVG](vektori_svg/ic_action_close.svg) | [XML](vektori_android_xml/ic_action_close.xml) |
| 6 | `ic_action_check` | Tallenna / hyväksy valintamerkki (`✓`) | [PNG](png/ic_action_check.png) | [SVG](vektori_svg/ic_action_check.svg) | [XML](vektori_android_xml/ic_action_check.xml) |
| 7 | `ic_bell_reminder` | Muistutuksen ja hälytyksen kello | [PNG](png/ic_bell_reminder.png) | [SVG](vektori_svg/ic_bell_reminder.svg) | [XML](vektori_android_xml/ic_bell_reminder.xml) |
| 8 | `ic_lock_encrypted` | Paikallisen tietokannan salauksen riippulukko | [PNG](png/ic_lock_encrypted.png) | [SVG](vektori_svg/ic_lock_encrypted.svg) | [XML](vektori_android_xml/ic_lock_encrypted.xml) |
| 9 | `ic_search` | Kuntavalintaikkunan hakukentän suurennuslasi | [PNG](png/ic_search.png) | [SVG](vektori_svg/ic_search.svg) | [XML](vektori_android_xml/ic_search.xml) |
| 10 | `ic_location_pin` | Kotipaikkakunnan karttapisara | [PNG](png/ic_location_pin.png) | [SVG](vektori_svg/ic_location_pin.svg) | [XML](vektori_android_xml/ic_location_pin.xml) |
| 11 | `ic_theme_mode` | Ulkoasuteeman valitsin (aurinko / kuu) | [PNG](png/ic_theme_mode.png) | [SVG](vektori_svg/ic_theme_mode.svg) | [XML](vektori_android_xml/ic_theme_mode.xml) |
| 12 | `ic_flag_finland` | Suomen lippu (liputuspäiväindikaattori) | [PNG](png/ic_flag_finland.png) | [SVG](vektori_svg/ic_flag_finland.svg) | [XML](vektori_android_xml/ic_flag_finland.xml) |
| 13 | `ic_note_paperclip` | **Klemmari** (tallennetun muistiinpanon symboli kalenterin päiväruutuun) | [PNG](png/ic_note_paperclip.png) | [SVG](vektori_svg/ic_note_paperclip.svg) | [XML](vektori_android_xml/ic_note_paperclip.xml) |

### Kategoria B: Kuunvaihesymbolit (4 kpl)
| # | Tunniste | Kuunvaihe | PNG | SVG | Android XML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 13 | `ic_moon_new` | Uusikuu (tumma sisus, kontrastirengas) | [PNG](png/ic_moon_new.png) | [SVG](vektori_svg/ic_moon_new.svg) | [XML](vektori_android_xml/ic_moon_new.xml) |
| 14 | `ic_moon_first_quarter` | Ensimmäinen neljännes / kasvava puolikuu | [PNG](png/ic_moon_first_quarter.png) | [SVG](vektori_svg/ic_moon_first_quarter.svg) | [XML](vektori_android_xml/ic_moon_first_quarter.xml) |
| 15 | `ic_moon_full` | Täysikuu (kirkas valoisa, kontrastirengas) | [PNG](png/ic_moon_full.png) | [SVG](vektori_svg/ic_moon_full.svg) | [XML](vektori_android_xml/ic_moon_full.xml) |
| 16 | `ic_moon_last_quarter` | Viimeinen neljännes / vähenevä puolikuu | [PNG](png/ic_moon_last_quarter.png) | [SVG](vektori_svg/ic_moon_last_quarter.svg) | [XML](vektori_android_xml/ic_moon_last_quarter.xml) |

### Kategoria C: Ilmatieteen laitoksen sääsymbolit (9 kpl)
| # | Tunniste | Säätila | PNG | SVG | Android XML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 17 | `ic_weather_clear` | Selkeää / Aurinkoista (FMI 1) | [PNG](png/ic_weather_clear.png) | [SVG](vektori_svg/ic_weather_clear.svg) | [XML](vektori_android_xml/ic_weather_clear.xml) |
| 18 | `ic_weather_partly_cloudy` | Puolipilvistä (FMI 2) | [PNG](png/ic_weather_partly_cloudy.png) | [SVG](vektori_svg/ic_weather_partly_cloudy.svg) | [XML](vektori_android_xml/ic_weather_partly_cloudy.xml) |
| 19 | `ic_weather_cloudy` | Pilvistä (FMI 3) | [PNG](png/ic_weather_cloudy.png) | [SVG](vektori_svg/ic_weather_cloudy.svg) | [XML](vektori_android_xml/ic_weather_cloudy.xml) |
| 20 | `ic_weather_fog` | Sumua / Utua (FMI 91, 92) | [PNG](png/ic_weather_fog.png) | [SVG](vektori_svg/ic_weather_fog.svg) | [XML](vektori_android_xml/ic_weather_fog.xml) |
| 21 | `ic_weather_rain_light` | Heikko vesisade / sadekuuro (FMI 21, 31, 41) | [PNG](png/ic_weather_rain_light.png) | [SVG](vektori_svg/ic_weather_rain_light.svg) | [XML](vektori_android_xml/ic_weather_rain_light.xml) |
| 22 | `ic_weather_rain` | Kohtalainen tai runsas vesisade (FMI 22, 23, 32, 33...) | [PNG](png/ic_weather_rain.png) | [SVG](vektori_svg/ic_weather_rain.svg) | [XML](vektori_android_xml/ic_weather_rain.xml) |
| 23 | `ic_weather_sleet` | Räntäsade (FMI 71-73, 81-83) | [PNG](png/ic_weather_sleet.png) | [SVG](vektori_svg/ic_weather_sleet.svg) | [XML](vektori_android_xml/ic_weather_sleet.xml) |
| 24 | `ic_weather_snow` | Lumisade / lumikuuro (FMI 51-53, 61-63) | [PNG](png/ic_weather_snow.png) | [SVG](vektori_svg/ic_weather_snow.svg) | [XML](vektori_android_xml/ic_weather_snow.xml) |
| 25 | `ic_weather_thunder` | Ukkonen / ukkoskuuro (FMI 64, 65) | [PNG](png/ic_weather_thunder.png) | [SVG](vektori_svg/ic_weather_thunder.svg) | [XML](vektori_android_xml/ic_weather_thunder.xml) |

### Kategoria D: Sovellus- ja ilmoituskuvakkeet (3 kpl)
| # | Tunniste | Kuvaus / Tyyppi | PNG | SVG | Android XML |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 26 | `ic_launcher_foreground` | Android Adaptive Icon etuala (108×108) | [PNG](png/ic_launcher_foreground.png) | [SVG](vektori_svg/ic_launcher_foreground.svg) | [XML](vektori_android_xml/ic_launcher_foreground.xml) |
| 27 | `ic_launcher_monochrome` | Android 13+ teemoitettu aloituskuvake (108×108) | [PNG](png/ic_launcher_monochrome.png) | [SVG](vektori_svg/ic_launcher_monochrome.svg) | [XML](vektori_android_xml/ic_launcher_monochrome.xml) |
| 28 | `ic_stat_calendar_notification` | Android tilapalkkikuvake (`#FFFFFF` + läpinäkyvä) | [PNG](png/ic_stat_calendar_notification.png) | [SVG](vektori_svg/ic_stat_calendar_notification.svg) | [XML](vektori_android_xml/ic_stat_calendar_notification.xml) |
