# E-paper-kalenteri Home Assistantiin (ESPHome)

7,5 tuuman e-paper-seinäkalenteri, joka näyttää Home Assistantin kalenterit ja
sään. Kalenteri toimii suoraan Waveshare-näytön mukana tulevalla ESP32-ohjainkortilla
ilman Raspberry Pitä tai pilvipalvelua.

🇬🇧 [In English](README.md)

![E-paper-kalenteri 3D-tulostetussa kotelossa pöytäjalustalla](docs/cover.jpg)

**Ominaisuudet**

- Seuraavan 7 päivän tapahtumat yhdestä tai useammasta HA:n kalenterista päivittäin ryhmiteltynä
- Iso päivämäärä- ja sääpaneeli: lämpötila, sää, tuuli, kosteus ja ilmanpaine
- Kolmivärisessä paneelissa tämä päivä ja viikonloput näkyvät punaisella
- Sää `weather.*`-entiteetistä (esim. Met.no) **tai** oman sääaseman sensoreista
- Päivittyy 15 minuutin välein ja piirtää näytön vain, kun uutta dataa on tullut

## Laitteisto

| Osa | Huomiot |
|---|---|
| Waveshare 7.5" e-Paper, 800×480 | Mustavalkoinen V2 tai musta/valkoinen/punainen (B) |
| Waveshare e-Paper ESP32 Driver Board | Testattu Rev 3:lla, tulee usein näytön mukana |
| USB-kaapeli ja 5 V USB-laturi | Kaapelin on siirrettävä myös dataa ensimmäistä asennusta varten |
| 3D-tulostettu kotelo (valinnainen) | [Waveshare 7.5" E-Ink -kotelo MakerWorldissa](https://makerworld.com/en/models/3856271-waveshare-7-5-e-ink-case-esp32-e-paper-frame) |

**Tarkista paneelin malli** sen takana olevasta tarrasta. Esimerkiksi
**075RW-Z08** on kolmivärinen musta/valkoinen/punainen paneeli. Myyntipakkaus ei
aina vastaa sisällä olevaa paneelia.

Kytke paneelin litteä kaapeli (FPC) suoraan ohjainkorttiin: kontaktit korttia
kohti, työnnettynä pohjaan asti, ja lukitusläppä kiinni. Jos kuva jää haaleaksi
tai ei näy ollenkaan, kokeile kortin A/B-kytkimen toista asentoa.

## Kotelo

Näytölle sopiva 3D-tulostettava kotelo löytyy MakerWorldista:
**[Waveshare 7.5" E-Ink Display Case – ESP32 E-Paper Frame](https://makerworld.com/en/models/3856271-waveshare-7-5-e-ink-case-esp32-e-paper-frame)**

- Koko 187 × 128 × 25,9 mm. Seinälle (avaimenreiät 100 mm välein) tai pöydälle (jalat, 12° kallistus)
- Ei liimaa: kehys pitää paneelin paikallaan ja kortti napsahtaa kiinni
- USB-C sivulta, neulanreiät EN- ja BOOT-painikkeille
- Tulostuu ilman tukia. Vaatii yli 187 mm leveän tulostusalustan
- Tarvikkeet: 4 × M3×12 uppokantaruuvia

## Asennus

Asennus tehdään samoin kuin [englanninkielisessä ohjeessa](README.md#installation):

1. **Home Assistant:** Valitse **yksi** näistä tiedostoista:
   - [`homeassistant/eink_calendar.yaml`](homeassistant/eink_calendar.yaml), jos sää tulee `weather.*`-entiteetistä
   - [`homeassistant/eink_calendar_station.yaml`](homeassistant/eink_calendar_station.yaml), jos käytät omaa sääasemaa, esimerkiksi Ecowittia

   Vaihda tiedostoon omat kalenteri- ja sääentiteettisi ja lisää se Home Assistantiin pakettina tai `template:`-osioon.
2. **ESPHome:** Kopioi [`esphome/eink-calendar.yaml`](esphome/eink-calendar.yaml) ESPHome Builderiin. Säilytä oma API-avaimesi ja valitse oikea `display_model`:
   - `7.50in-bv3-bwr`, jos paneeli on musta/valkoinen/punainen
   - `7.50inV2`, jos paneeli on mustavalkoinen
3. **Asenna:** Ensimmäinen asennus tehdään USB:llä, myöhemmät päivitykset WiFin yli.

## Kieli

Käännä ESPHome-tiedoston `substitutions`-osiossa olevat tekstit näin:

```yaml
  day_1: Sunnuntai
  day_2: Maanantai
  day_3: Tiistai
  day_4: Keskiviikko
  day_5: Torstai
  day_6: Perjantai
  day_7: Lauantai
  month_1: tammikuuta
  month_2: helmikuuta
  month_3: maaliskuuta
  month_4: huhtikuuta
  month_5: toukokuuta
  month_6: kesäkuuta
  month_7: heinäkuuta
  month_8: elokuuta
  month_9: syyskuuta
  month_10: lokakuuta
  month_11: marraskuuta
  month_12: joulukuuta
  txt_updated: päivitetty
  txt_no_events: Ei tulevia tapahtumia
```

Muuta Home Assistant -tiedostosta `{# text #}`-merkityt rivit näin:

```jinja
{%- set days = ['Maanantai','Tiistai','Keskiviikko','Torstai','Perjantai','Lauantai','Sunnuntai'] -%}
{%- set txt_today = 'Tänään' -%}
{%- set txt_tomorrow = 'Huomenna' -%}
{%- set txt_all_day = 'koko pv' -%}
```

Muut tekstit, kuten `'Feels like '` → `'Tuntuu kuin '`, `Wind` → `Tuuli`,
`'Rain today '` → `'Sade tänään '`, ilmansuunnat `['P','KO','I','KA','E','LO','L','LU']`
ja sääolosuhteiden nimet, löytyvät samoista tiedostoista `{# text #}`-merkinnän
kohdalta.

## Vianetsintä

| Oire | Korjaus |
|---|---|
| Lokissa `Timeout while displaying image!` | Käännä `busy_inverted` (`"true"` ↔ `"false"`) |
| Rakeinen, sotkuinen kuva | Väärä `display_model`. Tarkista paneelin tarra |
| Punainen näkyy mustana | Käytä mallia `7.50in-bv3-bwr`. Punainen vaatii kolmivärisen paneelin |
| Lokissa `CRASH DETECTED … Task wdt` | Pidä `CONFIG_ESP_TASK_WDT_TIMEOUT_S`-asetus. ESP palaa itse edelliseen versioon |
| Säätiedot puuttuvat, tilalla `-` | Tarkista sääentiteettien nimet. HA:n käynnistyksen jälkeen tiedot tulevat, kun säälähde on lähettänyt ensimmäiset arvot |
| Näytöllä ei mitään | Tarkista FPC-kaapeli ja kokeile A/B-kytkintä |
| Lokissa `… took a long time` | Harmiton. E-paper-päivitys on hidas |

## Lisenssi

© 2026 olavii2. Lisenssinä on [CC BY-NC 4.0](LICENSE): projektia saa jakaa ja
muokata ei-kaupalliseen käyttöön, kun alkuperäinen tekijä mainitaan.
**Projektin tai sen pohjalta tehtyjen tuotteiden myynti on kielletty.**
