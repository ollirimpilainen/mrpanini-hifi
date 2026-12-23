# Mr. Panini, Jälleenmyyjäksi: handoff Oskarille

Päivitetty 17.12.2026 (Olli ja Claude). Tämä on toteutusohje jälleenmyyjäsivujen viemiseen nykyiseen mrpanini.fi-teemaan. Lue ensin luvut 1 ja 2, sitten sivukohtaiset luvut. Päätökset ovat Ollin, ellei toisin mainita. Uusi päätös lisätään tähän päivämäärän ja päättäjän kanssa.

## 1. Mitä tehdään

- Kaksi sivupohjaa nykyiseen WordPress-teemaan `mrpanini-fi` (GDS-pohjainen multisite):
  1. **Jälleenmyyjäksi-etusivu (hub)**, korvaa nykyisen https://mrpanini.fi/jalleenmyyjaksi/.
  2. **Segmenttisivu**, mallina Baarit, pubit ja viihdepaikat. Sama pohja monistetaan viidelle muulle segmentille (Kahvilat, Kioskit, Liikunta, Tapahtumat, Matkailu). Segmentti vaihtaa vain tekstit ja kuvat, ei komponentteja, värejä eikä sommittelua.
- Sivun ainoa tavoite: myyntipaikan omistaja pyytää myyntipaketin lomakkeella. Kaikki muu tukee tätä.
- Hi-fi on tehty vain desktopille (1440). Mobiilin rakenne on hyväksytyissä wireframeissa (luku 2), ja responsiivisuus tehdään niiden mukaan teeman tokeneilla.

## 2. Lähteet

| Mitä | Missä |
|---|---|
| Hi-fi, klikattava (totuus ulkoasusta) | https://ollirimpilainen.github.io/mrpanini-hifi/ (etusivu) ja https://ollirimpilainen.github.io/mrpanini-hifi/baarit.html |
| Hi-fi canvaksella | https://claude.ai/artifact/VtiRZ4exnogkxd8wUE6ZH9, sivu Hi-fi, boardit `Hifi-Hero-A` (etusivu) ja `Hifi-Baarit` |
| Tokenit ja tyyliroolit | canvaksen sivu Hi-fi, boardit `Hifi-Typografia` ja `Hifi-Elementit` |
| Hyväksytyt wireframet, myös mobiili ja muut segmentit | canvaksen sivu Lopulliset: `Etusivu-WF`, `Etusivu-WF-M1` ja `M2`, `Seg-Baarit-WF-D1` ja `D2`, `Seg-Baarit-WF-M1`, `M2` ja `M3`, muiden segmenttien `Seg-<segmentti>-WF-D1` ja `D2` |
| Design-periaatteet ja koko päätösloki | `hifi/DESIGN.md` |
| Avoimet sisältökysymykset asiakkaalle | `canvas/kysymykset-mr-panini.md` |
| Asiakkaan kommentit | Miro https://miro.com/app/board/uXjVEG4yFHE=/ |

Pages-sivujen HTML on itsenäinen: kaikki CSS ja JS ovat sivun lähdekoodissa, ja kuvat kansiossa `kuvat/`. Tarkat arvot (paddingit, liukuvärit, käyrät) saat sieltä selaimen devtooleilla. Pages-sivu skaalaa 1440 px:n sommitelman ikkunan levyiseksi CSS zoomilla. Se on vain esikatselua varten, **älä toteuta skaalausta**, vaan tee oikea responsiivinen taitto.

## 3. Periaatteet toteutukselle

1. **Nykyinen teema ensin.** Jokainen väri, fontti, painike, header ja footer tulee teemasta. Uutta SCSS:ää vain uusille komponenteille (luku 6). Sivu on osa mrpanini.fi:tä, ei kampanjasivu.
2. **Header ja footer** ovat teeman nykyiset sellaisinaan. Navigaatiossa aktiivinen linkki (Jälleenmyyjäksi) on alleviivattu.
3. **Yksi keltainen pääpainike** (Pyydä myyntipaketti, Avaa mediapankki). Muut toiminnot ovat teeman tekstilinkkejä tai nuolilinkkejä.
4. **Ei pillereitä eikä eyebroweja.** Merkinnät kuten Gluteeniton ja Vege ovat punaista tekstiä.
5. **Kuvat värillisinä, ei harsokerroksia.** Tekstin alla oleva liukuväri on vain tekstin takana, ei koko kuvan päällä.
6. **Liike hillitty:** vain tilamuutokset (haitari, valitsin, karuselli, hover). `prefers-reduced-motion` poistaa siirtymät.

## 4. Tokenit

### Värit (teeman muuttujat)

| Hi-fin nimi | Teeman muuttuja | Arvo | Käyttö jälleenmyyjäsivuilla |
|---|---|---|---|
| cream | `--Mr-Panini-Light-Yellow` | #fff4d5 | pohja, teksti tummalla |
| yellow | `--Mr-Panini-Yellow` | #ffc72c | pääpainike, keltaiset osiot, otsikot maroonilla |
| yellow-h | | #f8b600 | painikkeen hover (teeman nykyinen) |
| maroon | `--Maroon` | #3d0014 | otsikot, tummat osiot |
| espresso | `--Espresso` | #1c1111 | leipäteksti, painikkeen teksti, kuvien liukuväri |
| red | `--Red` | #cc1717 | tekstilinkit, merkinnät, footer |
| white | `--White` | #fff | lomakkeen kentät |

Keltainen tekstinä vaalealla pohjalla ei käy (kontrasti 1,4:1). Muut parit läpäisevät AA:n, laskelma `hifi/DESIGN.md` luku 3.

### Typografia

Fontit ovat teeman: Monaz (otsikot ja luvut), Poppins (teksti), Gelica (painike, navigaatio, tekstilinkki). **Lataa Poppins 700**, sillä teema lataa nyt vain 500 ja 600, ja Baarit-heron luvut käyttävät oikeaa 700:aa (Olli 16.12.2026).

| Rooli | Luokka hi-fissä | Fontti | Koko / riviväli | Paino | Muuta |
|---|---|---|---|---|---|
| H1 etusivu | `.t-h1` | Monaz | 64 / 1.15 | 400 | versaali |
| H1 segmenttisivu | `.t-h1` (bh) | Monaz | 48 / 1.15 | 400 | versaali, kerma |
| H2 | `.t-h2` | Monaz | 36 / 1.2 | 400 | versaali |
| Luku | `.t-num` | Monaz | 36 / 1 | 400 | tasalevyiset numerot, ei rivity |
| Luku heron kortissa | | Poppins | 22 | 700 | Baarit-hero |
| Kortin otsikko | `.t-card` | Poppins | 20 / 1.35 | 600 | |
| Iso listateksti | | Poppins | 26 / 1.3 | 600 | USP:t, mediapankkilinkit, kohtien otsikot |
| Ingressi | `.t-lead` | Poppins | 20 / 1.6 | 500 | |
| Leipä | `.t-body` | Poppins | 18 / 1.65 | 500 | |
| Pieni | `.t-small` | Poppins | 15 / 1.55 | 500 | |
| Painike ja tekstilinkki | `.t-link` | Gelica | 16 | 400 | versaali, kirjainväli .04em, linkki punainen ja alleviivattu |

Footer pitää teeman omat arvot.

### Muodot ja välit

- Kuvat ja kuvapaikat: säde 24 px (ei teeman 44 px, Olli 16.12.2026). Kortit 20 px, pienet kuvat 12 px.
- Painike: teeman pilleri, säde 50 px. Maroon-versio kermalla tekstillä keltaisilla taustoilla.
- Osioiden väli suoralla reunalla 112 px ylhäällä ja alhaalla. Aaltoreunallisissa osioissa alapadding on suurempi (128 ja 168 px välillä), arvot Pagesin lähteestä.
- Aaltoreuna on teeman nykyinen footerin aalto. Sitä käytetään osiorajana vain luvuissa 5 ja 7 mainituissa kohdissa.
- Sisältöleveys 1152 px (sivun reunus 144 px 1440:llä), sarakejako 12.

## 5. Etusivu (hub)

Järjestys ja taustat. Samanvärisiä osioita ei ole peräkkäin.

| # | Osio | Tausta | Huom |
|---|---|---|---|
| 1 | Hero: H1 ja neljä pikalinkkiä | kuva | ks. alla |
| 2 | Ingressi ja Pyydä myyntipaketti | cream | leivän pinta taustalla hitaasti liikkuen, teksti keltaisella korostuksella, logo kallistettuna oikeassa alakulmassa, painike maroon |
| 3 | Valmis tuote. Tunnettu brändi. (3 USP:tä) | maroon | H2 keltainen, isot keltaiset rastit, teksti kerma 26/600. Alareunassa keltainen aalto |
| 4 | Millainen myyntipaikka sinulla on? (6 korttia, 3 x 2) | yellow | koko kortti on linkki segmenttisivulle, nimi ja keltainen nuoli kuvan päällä, espresso-liukuväri vain tekstin takana, hoverilla kortti nousee 14 px |
| 5 | Kaikki myymiseen yhdestä paikasta | cream | neljä mediapankkilinkkiä ankkureihin (luku 8), keltainen pääpainike Avaa mediapankki, kuva oikealla |
| 6 | Mitä aloittaminen vaatii? (UKK) | maroon | haitari, ks. luku 6 |
| 7 | 14 paninia ja 2 pitaa | cream | paninikaruselli ja pitat omana ryhmänään, pakkauskuvat ilman pohjaa, Koko valikoima -tekstilinkki |
| 8 | Tilaa omasta tukustasi tai suoraan Mr. Paninilta | yellow | kaksi korttia, suositeltu (Tukkujen kautta) maroon-reunalla |
| 9 | Kolme askelta ja yhteydenottolomake | maroon | numerot Monaz 64 keltaisina, lomake kermakortissa, myyntiedustajan kortti |
| 10 | Footer | red | teeman |

**Hero**
- Korkeus: näkymä miinus header, enintään 796 px ja vähintään 560 px: `height: clamp(560px, calc(100svh - <headerin korkeus>), 796px)`. Pikalinkkien pitää näkyä ilman vieritystä myös 1000 x 550 -ikkunassa (Olli 17.12.2026: "heron pikalinkit eivät vieläkään näy above the fold").
- Alareuna suora, ei aaltoa.
- Liukuväri vain tekstin takana vasemmassa alakulmassa, kuvan yläosa vapaa. Arvot Pagesin lähteestä (`.ha.kuva::after`). Otsikossa pehmeä tekstivarjo.
- Pikalinkit: Poppins 600 20 px kerma, keltainen nuoli perässä, ohut kermaviiva yläpuolella.
- Kuva: flat-lay keltaisella laattapöydällä (Olli 17.12.2026). Alkuperäinen on asiakkaan Drivessa nimellä KMS_1009.jpg (8256 x 5504 px), protossa on 3200 px leveä versio.

**Tuotekortit**
- Uutuuksissa (Kana-ranch, Pita Kebab, Pita Pulled pork) on **teeman nykyinen leima** `build/images/badges/uutuus.png` (alt "Uusi maku!", luokka `.product-badge`), 80 px leveänä pakkauksen vasemmassa yläkulmassa kuten nykyisessä tuotelistassa. Älä tee uutta leimaa (Olli 16.12.2026).
- Tuotekuvat ovat nykyiset `mrpanini.fi/app/uploads/...-mockup-...-web.png` -pakkauskuvat. Hi-fissä kortit eivät ole linkkejä. Ehdotus: linkki nykyiselle tuotesivulle (`/tuote/<nimi>/`), vahvista Ollilta.

## 6. Uudet komponentit

Teemasta puuttuvat, rakennetaan teeman tokeneista. Tee niistä GDS-lohkoja tai patterneja, koska samat toistuvat kaikilla seitsemällä sivulla.

| Komponentti | Missä | Toiminta |
|---|---|---|
| Haitari (UKK) | etusivu, segmenttisivut | plus kiinni, miinus auki, merkin väri taustan mukaan (keltainen maroonilla, maroon keltaisella). Ensimmäinen kysymys auki. Hi-fi on staattinen: toteuta `button` + `aria-expanded` tai `details` |
| Myyntipaikkakortti | etusivu, segmenttisivun loppu | kuva, nimi ja nuoli kuvan päällä. Segmenttisivulla näytetään viisi muuta segmenttiä (3 + 2: kolme kapeaa, kaksi leveää) |
| Tuotekaruselli | etusivu | vierittyy vaakasuunnassa, nuolinapit maroon-reunuksella, edistymispalkki maroon, ei vaihdu itsestään |
| Tarinakaruselli (aikajana) | segmenttisivu, ilta | neljä vaihetta, nuolet ja edistymispalkki kuten tuotekarusellissa, ei vaihdu itsestään |
| Vertailutaulukko | segmenttisivu | vain vaakaviivat, suositeltu sarake punaisella reunuksella ja punaisella tekstillä "Suosittelemme baareille" |
| Kombovalitsin | segmenttisivu | ks. luku 7 |
| Lomake | etusivu, segmenttisivu | valkoiset kentät kermakortissa, keltainen painike. Segmenttisivulla ei myyntipaikkakenttää, koska segmentti tiedetään (ehdotus: segmentti lähtee piilokenttänä, vastaanottaja on vielä auki, kysymys 12) |

## 7. Segmenttisivu (malli: Baarit)

| # | Osio | Tausta | Reuna alhaalla |
|---|---|---|---|
| 1 | Hero: H1, ingressi, faktakortti (Panini ja Pita omilla riveillään, säilyvyys, valmistusaika, konseptimaksu 0 €), kuva oikealla | maroon | suora |
| 2 | Asiakkaan ei tarvitse lähteä muualle syömään (kuva ja neljän vaiheen aikajana) | cream | aalto |
| 3 | Myyntipaketti räätälöidään tarpeidesi mukaan | maroon (etusivun USP-tyylit) | aalto |
| 4 | Valitse sopiva valmistustapa (vertailutaulukko) | cream | suora |
| 5 | Kombot, jotka kasvattavat keskiostosta | yellow | suora |
| 6 | Materiaalit sinne, missä päätös syntyy (neljä ympäristöä, painike materiaalipankkiin) | cream | suora |
| 7 | Mitä aloittaminen vaatii? (UKK) | yellow | suora |
| 8 | Kolme askelta ja lomake | maroon | suora |
| 9 | Ratkaisu myös muille myyntipaikoille | cream | suora |
| 10 | Footer | red | |

Kahden palstan aloituksissa (otsikko vasemmalla, ingressi oikealla) palstat tasataan yläreunaan (Olli 16.12.2026).

**Kombovalitsin**
- Kaksi `button`-elementtiä (`aria-pressed`): Panini ja Pita. Valittu paneeli on leveä, toinen kapea (flex-grow 4 ja 1). Kapean paneelin hover levittää sitä (flex-grow 1.35).
- Molemmissa tiloissa paneelissa näkyy kuva: Panini on valokuva koko paneelissa, ja Pita on pakkauskuva (myöhemmin pitan valokuva).
- Tuotenimi on sama elementti molemmissa tiloissa: kapeassa paneelissa se on pystyssä, ja valittaessa se kääntyy vaakaan (rotate -90deg, 0,8 s, `cubic-bezier(.32,.72,0,1)`). Paneelin leveys muuttuu samassa tahdissa. Panini-nimi on kerma liukuvärin päällä, Pita maroon.
- Valinta vaihtaa kombokorttien hinnat (`data-panini`, `data-pita`). Puolikas panini ja jaettava platter pysyvät samoina.
- Toteutus Pagesin lähteessä (`.kb-v` ja inline-skripti).

**Muut segmentit:** tekstit ja kuvat ovat segmenttien wireframeissa (Lopulliset, `Seg-<segmentti>-WF-D1` ja `D2`). Suositeltu laite ja kombot vaihtelevat segmentin mukaan.

## 8. Tehtävät nykyiseen sivustoon

### Mediapankin ankkurit (Olli 16.12.2026)

Nykyiseen mediapankkiin https://mrpanini.fi/mediapankki/ lisätään ankkurit, jotta jälleenmyyjäsivun linkit vievät suoraan oikeaan osioon:

| Osio | Ankkuri |
|---|---|
| Tuotteet | `#tuotteet` |
| Myyntimateriaalit | `#myyntimateriaalit` |
| Kuvituskuvat | `#kuvituskuvat` |
| Logot | `#logot` |

Proto linkittää jo näihin osoitteisiin. Mediapankin osiot näyttävät olevan saman sivun välilehtiä. Jos välilehti vaihtuu JavaScriptillä, ankkurin pitää myös avata oikea välilehti, eikä pelkkä vieritys riitä.

### Poppins 700

Lisää teeman fonttilataukseen Poppins 700 (luku 4).

## 9. Ennen julkaisua: puuttuu tai on esimerkkiä

Protossa on esimerkkiarvoja, jotta ulkoasua voitiin arvioida. **Mitään näistä ei julkaista ennen vahvistusta.** Kysymysnumerot viittaavat tiedostoon `canvas/kysymykset-mr-panini.md`.

| Mitä | Protossa nyt | Tarvitaan |
|---|---|---|
| Pitan säilyvyys ja mikroaika | 5 vrk, 2 min (esimerkki) | Mr. Panini, kysymykset 1 ja 2 |
| Pitan kombohinnat | juoma 9,90-11,50 €, olut 13,90-16,90 €, dippi 8,90-10,50 € (esimerkki) | kysymys 5 |
| UKK:n vastaukset | vain konseptimaksuun on vastaus | kysymys 13 |
| Myyntiedustajan kuva | mrpanini.fi:n yhteystietosivulta, 150 x 150 px | suurempi alkuperäinen Mr. Paninilta (vähintään 176 x 176 px) |
| Myyntiedustajan titteli ja puhelin | "Myyntiedustaja", ei puhelinta | kysymys 10 |
| Heron kuva | valmis, 3200 px | alkuperäinen Drivessa: KMS_1009.jpg |
| Myyntipaikkakuvat | Drive-kansiosta "Mr. Panini jälleenmyyntisivun kuvat" (Olli 23.12.2026). Tapahtumat vielä tekoälyllä luotu | oma kuva tapahtumasta |
| Kombokuvat | juoma, olut ja dippi kuvalistan mukaan (Olli 23.12.2026), muut harmaita | puolikas panini ja platter: kuvaus 14.1., jos ei ehditä, kohtia ei julkaista. Kahvi, energiajuoma, ateriat, Jr. Panini, Mr. Panini sellaisenaan ja pitan kombot: ei vielä listalla |
| Pitan valokuva kombovalitsimeen | pakkauskuva | kuva |
| Materiaali- ja myyntipakettikuvat | Drive-kansio ja kuvalista (Olli 23.12.2026) | valmis |
| Laitekuvat | leipägrilli / parila valmis (466 x 500 px, alkuperäinen puuttuu), muut harmaita | mikro, airfryer ja turbouuni kuvapankista |
| Tarinakuva segmenttisivuilla | segmentin oma myyntipaikka, rajaus Drive-kansion kuvasta (Miska 21.12.2026, Olli 23.12.2026) | valmis, paitsi Tapahtumat (väliaikainen tekoälykuva), referenssikuvat myöhemmin |
| Referenssitarina | ei sivulla | lisätään myöhemmin, kysymys 14 |
| Konfiguraattori (Baarit) | ei sivulla | suunnitellaan myöhemmin |
| Mobiili hi-fi | ei tehty | toteutetaan mobiiliwireframejen mukaan |
| Kieliversiot | vain suomi | kysymys 17 |

## 10. Päätöshistoria lyhyesti

Kaikki päätökset perusteluineen ovat tiedoston `hifi/DESIGN.md` päätöslokissa. Toteutukseen eniten vaikuttavat:

- 16.12.2026 Nykyiset tokenit mahdollisimman laajasti, kolme fonttiperhettä kuten nykyisellä sivustolla.
- 16.12.2026 Kuvien säde 24 px teeman 44 px:n sijaan.
- 16.12.2026 Avaa mediapankki on keltainen pääpainike (poikkeus yhden painikkeen sääntöön).
- 16.12.2026 Heron luvut Poppins 700, ladataan oikeana leikkauksena.
- 16.12.2026 Uutuusleima on teeman nykyinen `uutuus.png`.
- 17.12.2026 Hero sovitetaan näkymään, pikalinkit aina näkyvissä.

## Päivitys 21.12.2026: Miskan palaute

- **Etusivun tuoteosio** on nyt heti USP-osion jälkeen. Paninit ja pitat ovat vierekkäin kahdessa kortissa. Kummassakin näkyy yksi iso pakkauskuva kerrallaan, ja kuva vaihtuu itsestään 4 sekunnin välein (häivytys 0,6 s). Kortissa on edistymispalkki ja Pysäytä/Jatka-painike (WCAG 2.2.2). Kun käyttäjä on pyytänyt vähemmän liikettä (`prefers-reduced-motion`), kuva ei vaihdu, ja painike ja palkki piilotetaan. USP-osion alareunan aalto on kerman värinen.
- **Segmenttisivun vertailutaulukko:** pita sopii turbouuniin.
- **Materiaalit:** A4/A6 ja A6 ovat nyt A5.
- **Kombot:** Pita-valinta vaihtaa koko listan, ei vain hintoja: Juoma, Ranskalaiset, Tuunattu pita. Hinnat ovat esimerkkejä, ja Mr. Panini vahvistaa ne.
- **UKK:** jokaisella segmenttisivulla on yksi segmenttikohtainen kysymys ensimmäisenä. Sisältö tulee Mr. Paninilta (Elina).

## Päivitys 21.12.2026: tuotekaruselli ja segmenttisivut

- Tuotekaruselli: kortit ovat vaakavieritettävä lista (`scroll-snap-type: x mandatory`, jokainen tuote `flex: 0 0 100%`). Kosketus ja ohjauslevy toimivat ilman JS:ää. Pieni JS lisää automaattisen vaihdon 4 s välein, hiiriraahauksen ja nuolinäppäimet sekä nollaa edistymispalkin, kun käyttäjä pyyhkäisee. Pysäytä-painike (checkbox) pysäyttää vaihdon. `prefers-reduced-motion`: ei automaattista vaihtoa. Malli: hifi/tyokalut/hero.py, `TKR_INIT`.
- Segmenttisivut Kahvilat, Kioskit, Liikunta, Tapahtumat ja Matkailu käyttävät samaa pohjaa kuin Baarit; vain tekstit, heron kuva ja paninin valmistusaika, suositeltu laite, kombot, materiaalikorttien järjestys ja "Ratkaisu myös muille myyntipaikoille" -kortit vaihtuvat. Malli: hifi/seg-*.html.
