# Mr. Panini, Jälleenmyyjäksi: handoff Oskarille

Päivitetty 23.12.2026 (Olli ja Claude). Tämä on toteutusohje jälleenmyyjäsivujen viemiseen nykyiseen mrpanini.fi-teemaan. Lue ensin luvut 1 ja 2, sitten sivukohtaiset luvut. Päätökset ovat Ollin, ellei toisin mainita. Uusi päätös lisätään tähän päivämäärän ja päättäjän kanssa.

## 1. Mitä tehdään

- Kaksi sivupohjaa nykyiseen WordPress-teemaan `mrpanini-fi` (GDS-pohjainen multisite):
  1. **Jälleenmyyjäksi-etusivu (hub)**, korvaa nykyisen https://mrpanini.fi/jalleenmyyjaksi/.
  2. **Segmenttisivu**, mallina Baarit, pubit ja viihdepaikat. Sama pohja toistuu viidellä muulla segmentillä (Kahvilat, Kioskit, Liikunta, Tapahtumat, Matkailu), ja kaikista kuudesta on valmis hi-fi. Segmentti vaihtaa vain sisällön (luku 7, Mikä vaihtuu segmentin mukaan), ei komponentteja, värejä eikä sommittelua.
- Sivun ainoa tavoite: myyntipaikan omistaja pyytää myyntipaketin lomakkeella. Kaikki muu tukee tätä.
- Hi-fi on tehty vain desktopille (1440). Mobiilin rakenne on hyväksytyissä wireframeissa (luku 2), ja responsiivisuus tehdään niiden mukaan teeman tokeneilla.

## 2. Lähteet

| Mitä | Missä |
|---|---|
| Hi-fi, klikattava (totuus ulkoasusta ja teksteistä) | https://ollirimpilainen.github.io/mrpanini-hifi/ (etusivu), segmenttisivut samassa osoitteessa: `baarit.html`, `kahvilat.html`, `kioskit.html`, `liikunta.html`, `tapahtumat.html`, `matkailu.html` |
| Hi-fi canvaksella | https://claude.ai/artifact/VtiRZ4exnogkxd8wUE6ZH9, sivu Hi-fi, boardit `Hifi-Hero-A` (etusivu), `Hifi-Baarit`, `Hifi-Kahvilat`, `Hifi-Kioskit`, `Hifi-Liikunta`, `Hifi-Tapahtumat` ja `Hifi-Matkailu` |
| Tokenit ja tyyliroolit | canvaksen sivu Hi-fi, boardit `Hifi-Typografia` ja `Hifi-Elementit` |
| Hyväksytyt wireframet, mobiilin rakenne | canvaksen sivu Lopulliset: `Etusivu-WF`, `Etusivu-WF-M1` ja `M2`, `Seg-Baarit-WF-D1` ja `D2`, `Seg-Baarit-WF-M1`, `M2` ja `M3`, muiden segmenttien `Seg-<segmentti>-WF-D1` ja `D2` |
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
6. **Liike hillitty:** tilamuutokset (haitari, valitsin, hover), etusivun tuotekarusellin automaattinen vaihto ja ingressin taustan hidas liike. `prefers-reduced-motion` poistaa siirtymät ja automaattisen liikkeen.

## 4. Tokenit

### Värit (teeman muuttujat)

| Hi-fin nimi | Teeman muuttuja | Arvo | Käyttö jälleenmyyjäsivuilla |
|---|---|---|---|
| cream | `--Mr-Panini-Light-Yellow` | #fff4d5 | pohja, teksti tummalla |
| yellow | `--Mr-Panini-Yellow` | #ffc72c | pääpainike, keltaiset osiot, otsikot maroonilla |
| yellow-h | | #f8b600 | painikkeen hover (teeman nykyinen) |
| maroon | `--Maroon` | #3d0014 | otsikot, tummat osiot, heron liukuväri |
| espresso | `--Espresso` | #1c1111 | leipäteksti, painikkeen teksti, myyntipaikkakorttien liukuväri |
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
- Osion padding 1440:llä on ylhäällä 64:stä 120 px:iin ja alhaalla 112:sta 168 px:iin. Osiokohtaiset arvot ovat lukujen 5 ja 7 taulukoissa. Aaltoreunallisissa osioissa alapadding on suurempi (144 tai 168 px).
- Aaltoreuna on teeman nykyinen footerin aalto. Sitä käytetään osiorajana vain luvuissa 5 ja 7 mainituissa kohdissa.
- Sisältöleveys 1152 px (sivun reunus 144 px 1440:llä), sarakejako 12.

## 5. Etusivu (hub)

Järjestys ja taustat. Samanvärisiä osioita ei ole peräkkäin.

| # | Osio | Tausta | Padding ylä / ala | Huom |
|---|---|---|---|---|
| 1 | Hero: H1 "Ryhdy Mr. Panini -jälleenmyyjäksi" ja neljä pikalinkkiä | kuva | | ks. alla |
| 2 | Ingressi ja Pyydä myyntipaketti | cream | 56 / 136 | leivän pinta taustalla hitaasti liikkuen, teksti keltaisella korostuksella (Poppins 36/700), logo kallistettuna oikeassa alakulmassa, painike maroon |
| 3 | Valmis tuote. Tunnettu brändi. (3 USP:tä) | maroon | 72 / 168 | H2 keltainen, isot keltaiset rastit, teksti kerma 26/600. Aalto ylä- ja alareunassa, alareunan aalto on kerman värinen |
| 4 | Laaja valikoima herkullisia tuotteita | cream | 120 / 128 | paninit ja pitat vierekkäin kahdessa valkoisessa kortissa, kummassakin tuotekaruselli (luku 6) |
| 5 | Millainen myyntipaikka sinulla on? (6 korttia, 3 x 2) | yellow | 96 / 128 | koko kortti on linkki segmenttisivulle, nimi ja keltainen nuoli kuvan päällä, espresso-liukuväri vain tekstin takana, hoverilla kortti nousee 14 px |
| 6 | Kaikki tuki myymiseen yhdestä paikasta | cream | 120 / 120 | neljä mediapankkilinkkiä ankkureihin (luku 8), keltainen pääpainike Avaa mediapankki, kuva oikealla |
| 7 | Kysymyksiä ja vastauksia Mr. Paninin jälleenmyynnistä (UKK) | maroon | 120 / 128 | haitari, ks. luku 6 |
| 8 | Tilaa tuotteet tukusta tai suoraan Mr. Paninilta | yellow | 120 / 128 | kaksi korttia, suositeltu (Tukusta) maroon-reunalla |
| 9 | Kolme askelta ensimmäiseen myyntiin ja lomake (Kiinnostaako lisämyynti Mr. Paninin avulla?) | maroon | 120 / 128 | numerot Monaz 64 keltaisina, lomake kermakortissa, myyntiedustajan kortti |
| 10 | Footer | red | teeman | teeman |

**Hero**
- Korkeus: näkymä miinus header, enintään 796 px ja vähintään 560 px: `height: clamp(560px, calc(100svh - <headerin korkeus>), 796px)`. Pikalinkkien pitää näkyä ilman vieritystä myös 1000 x 550 -ikkunassa (Olli 17.12.2026: "heron pikalinkit eivät vieläkään näy above the fold").
- Alareuna suora, ei aaltoa.
- Maroon-liukuväri vain tekstin takana vasemmassa alakulmassa, kuvan yläosa vapaa. Arvot Pagesin lähteestä (`.ha.kuva::after`). Otsikossa pehmeä tekstivarjo.
- Pikalinkit: Löydä ratkaisu myyntipaikallesi, Mediapankki, Tilaaminen ja toimitus, Ota yhteyttä. Poppins 600 20 px kerma, keltainen nuoli perässä, ohut kermaviiva yläpuolella.
- Kuva: flat-lay keltaisella laattapöydällä (Olli 17.12.2026). Alkuperäinen on asiakkaan Drivessa nimellä KMS_1009.jpg (8256 x 5504 px), protossa on 3200 px leveä versio.

**Tuotekortit**
- Uutuuksissa (Kana-ranch, Pita Kebab, Pita Pulled pork) on **teeman nykyinen leima** `build/images/badges/uutuus.png` (alt "Uusi maku!", luokka `.product-badge`), 104 px leveänä pakkauksen vasemmassa yläkulmassa kuten nykyisessä tuotelistassa. Älä tee uutta leimaa (Olli 16.12.2026).
- Tuotekuvat ovat nykyiset `mrpanini.fi/app/uploads/...-mockup-...-web.png` -pakkauskuvat. Hi-fissä kortit eivät ole linkkejä. Ehdotus: linkki nykyiselle tuotesivulle (`/tuote/<nimi>/`), vahvista Ollilta.
- "Koko valikoima" -tekstilinkki on molemmissa korteissa. Pitojen linkki vie osoitteeseen https://mrpanini.fi/tuotteet/#pitat (Olli 21.12.2026). Paninien osoite puuttuu vielä (luku 9).

## 6. Uudet komponentit

Teemasta puuttuvat, rakennetaan teeman tokeneista. Tee niistä GDS-lohkoja tai patterneja, koska samat toistuvat kaikilla seitsemällä sivulla.

| Komponentti | Missä | Toiminta |
|---|---|---|
| Haitari (UKK) | etusivu, segmenttisivut | plus kiinni, miinus auki, merkin väri taustan mukaan (keltainen maroonilla, maroon keltaisella). Hi-fi on staattinen: siinä on auki "Maksaako konsepti jotain?", koska vain sille on vastaus. Toteuta `button` + `aria-expanded` tai `details` |
| Myyntipaikkakortti | etusivu, segmenttisivun loppu | kuva, nimi ja nuoli kuvan päällä. Segmenttisivulla näytetään viisi muuta segmenttiä (3 + 2: kolme kapeaa, kaksi leveää) |
| Tuotekaruselli | etusivu | vaihtuu itsestään 4 s välein, myös pyyhkäisemällä, ks. alla |
| Aikajana | segmenttisivu, osio 2 | neljä kohtaa allekkain, pallot maroon-reunalla ja viimeinen keltainen, kuva vasemmalla. Ei nuolia eikä vaihtoa, koska alkuun on vain yksi tarina (Olli 21.12.2026) |
| Vertailutaulukko | segmenttisivu | vain vaakaviivat, suositeltu sarake punaisella reunuksella ja punaisella tekstillä, esim. "Suosittelemme baareille" (segmentin mukaan, luku 7) |
| Kombovalitsin | segmenttisivu | ks. luku 7 |
| Lomake | etusivu, segmenttisivu | valkoiset kentät kermakortissa, keltainen painike "Ottakaa minuun yhteyttä". Kentät: Yritys*, Paikkakunta*, Nimi*, Puhelin, Sähköposti* ja Viesti (vapaaehtoinen). Etusivulla lisäksi ensimmäisenä valikko "Millainen myyntipaikka?". Segmenttisivulla sitä ei ole, koska segmentti tiedetään (ehdotus: segmentti lähtee piilokenttänä, vastaanottaja on vielä auki, kysymys 12) |

**Tuotekaruselli** (Olli 21.12.2026)
- Kaksi korttia vierekkäin, paninit ja pitat. Kummassakin näkyy yksi iso pakkauskuva kerrallaan.
- Rakenne on vaakavieritettävä lista: `scroll-snap-type: x mandatory`, jokainen tuote `flex: 0 0 100%`. Kosketus ja ohjauslevy toimivat ilman JS:ää.
- Pieni JS lisää automaattisen vaihdon 4 s välein, hiiriraahauksen ja nuolinäppäimet (kun karuselli on fokuksessa). Käyttäjän pyyhkäisy aloittaa ajan ja edistymispalkin alusta.
- Vaihto on liuku, ja se kulkee aina samaan suuntaan. Ensimmäisen tuotteen kopio (`aria-hidden`) on listan lopussa: viimeisestä tuotteesta liu'utaan siihen, minkä jälkeen hypätään huomaamatta alkuun.
- Pysäytä/Jatka-painike pysäyttää vaihdon (WCAG 2.2.2).
- `prefers-reduced-motion`: ei automaattista vaihtoa, painike ja palkki piilotetaan, pyyhkäisy toimii.
- Toteutus Pagesin lähteessä (`.tkr` ja inline-skripti).

## 7. Segmenttisivu (malli: Baarit)

| # | Osio | Tausta | Padding ylä / ala | Reuna alhaalla |
|---|---|---|---|---|
| 1 | Hero: H1, ingressi, faktakortti (Panini ja Pita omilla riveillään, säilyvyys, valmistusaika, konseptimaksu 0 €), Pyydä myyntipaketti, kuva oikealla | maroon | 64 / 112 | suora |
| 2 | Tarina: kuva segmentin myyntipaikasta ja neljän kohdan aikajana (otsikko vaihtuu segmentin mukaan) | cream | 96 / 144 | aalto |
| 3 | Räätälöimme myyntipaketin tarpeidesi mukaan (kuva myyntimateriaaleista tiskillä) | maroon (etusivun USP-tyylit) | 64 / 144 | aalto |
| 4 | Valitse sopiva lämmitystapa (vertailutaulukko) | cream | 112 / 112 | suora |
| 5 | Keskiostosta kasvattavat kombot | yellow | 112 / 112 | suora |
| 6 | Markkinointimateriaalit sinne, missä ostopäätös syntyy (neljä ympäristöä, painike materiaalipankkiin) | cream | 112 / 112 | suora |
| 7 | Kysymyksiä ja vastauksia Mr. Paninin jälleenmyynnistä (UKK) | yellow | 120 / 128 | suora |
| 8 | Kolme askelta ensimmäiseen myyntiin ja lomake | maroon | 120 / 128 | suora |
| 9 | Ratkaisu myös muille myyntipaikoille | cream | 96 / 128 | footerin aalto |
| 10 | Footer | red | teeman | |

Kahden palstan aloituksissa (otsikko vasemmalla, ingressi oikealla) palstat tasataan yläreunaan (Olli 16.12.2026).

**Kombovalitsin**
- Kaksi `button`-elementtiä (`aria-pressed`): Panini ja Pita. Valittu paneeli on leveä, toinen kapea (flex-grow 4 ja 1). Kapean paneelin hover levittää sitä (flex-grow 1.35).
- Molemmissa tiloissa paneelissa näkyy kuva: Panini on valokuva koko paneelissa, ja Pita on pakkauskuva (myöhemmin pitan valokuva).
- Tuotenimi on sama elementti molemmissa tiloissa: kapeassa paneelissa se on pystyssä, ja valittaessa se kääntyy vaakaan (rotate -90deg, 0,8 s, `cubic-bezier(.32,.72,0,1)`). Paneelin leveys muuttuu samassa tahdissa. Panini-nimi on kerma liukuvärin päällä, Pita maroon.
- Valinta vaihtaa koko kombolistan (kolme korttia: nimi, kuvaus ja hinta). Pitan lista on kaikilla sivuilla sama: juoma, ranskalaiset ja tuunattu pita. Listan alla olevat kaksi lisäkorttia (Baarit-sivulla puolikas panini ja jaettava platter) pysyvät samoina.
- Toteutus Pagesin lähteessä (`.kb-v` ja inline-skripti).

**Mikä vaihtuu segmentin mukaan**

Tekstit otetaan hi-fi-sivuilta. Nämä vaihtuvat: heron otsikko, ingressi, kuva ja paninin valmistusaika, tarinaosio kuvineen, lämmitystavan ingressi ja suositus, paninin kombot ja kaksi lisäkorttia, materiaalikorttien järjestys, UKK:n ensimmäinen kysymys ja viisi muuta myyntipaikkaa lopussa. Myyntipaketin kuva on kaikilla sama.

| Segmentti | Suositeltu laite | Merkintä | Materiaalikorttien järjestys |
|---|---|---|---|
| Baarit | Airfryer | Suosittelemme baareille | Pöydässä, Tiskillä, Kylmävitriinissä, Kulkureitin varrella |
| Kahvilat | Leipägrilli / parila | Suosittelemme kahviloille | Kylmävitriinissä, Tiskillä, Pöydässä, Kulkureitin varrella |
| Kioskit | Airfryer | Suosittelemme kioskeille | Kulkureitin varrella, Tiskillä, Kylmävitriinissä, Pöydässä |
| Liikunta | Airfryer | Suosittelemme elämyskohteille | Kulkureitin varrella, Tiskillä, Kylmävitriinissä, Pöydässä |
| Tapahtumat | Turbouuni | Suosittelemme tapahtumiin | Kylmävitriinissä, Kulkureitin varrella, Tiskillä, Pöydässä |
| Matkailu | Turbouuni | Suosittelemme asemille | Kylmävitriinissä, Tiskillä, Kulkureitin varrella, Pöydässä |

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
| Pitan kombot ja hinnat | juoma 9,90-11,50 €, ranskalaiset 10,90-12,90 €, tuunattu pita +1,00-2,00 € (esimerkki) | kysymys 5 |
| UKK:n sisältö | vain konseptimaksuun on vastaus. Segmenttisivun ensimmäinen kysymys (Mikä laite sopii ... parhaiten?) on esimerkki | kysymys 13 |
| Paninien Koko valikoima -linkki | ei osoitetta | osoite Ollilta |
| Materiaalipankin painike segmenttisivuilla | ei osoitetta | kysymys 15 |
| Olut-kombo kioskeille | sivulla ilman kuvausta | kysymys 24 |
| Myyntiedustajan kuva | mrpanini.fi:n yhteystietosivulta, 150 x 150 px | suurempi alkuperäinen Mr. Paninilta (vähintään 176 x 176 px) |
| Myyntiedustajan titteli ja puhelin | "Myyntiedustaja", ei puhelinta | kysymys 10 |
| Heron kuva | valmis, 3200 px | alkuperäinen Drivessa: KMS_1009.jpg |
| Myyntipaikkakuvat | Drive-kansiosta "Mr. Panini jälleenmyyntisivun kuvat" (Olli 23.12.2026). Tapahtumat vielä tekoälyllä luotu | oma kuva tapahtumasta |
| Tekoälyllä tehdyn sisällön merkintä | ei merkintää | Miska pyytää (21.12.2026) merkitsemään tekoälysisällön lain ja hyvän tavan mukaan. Merkintätapa on päättämättä |
| Kombokuvat | juoma, olut ja dippi kuvalistan mukaan (Olli 23.12.2026), muut harmaita | puolikas panini ja platter: kuvaus 14.1., jos ei ehditä, kohtia ei julkaista. Kahvi, energiajuoma, ateriat, Jr. Panini, Mr. Panini sellaisenaan ja pitan kombot: ei vielä listalla |
| Pitan valokuva kombovalitsimeen | pakkauskuva | kuva |
| Materiaali- ja myyntipakettikuvat | rajaukset saman Drive-kansion kuvista (Olli 23.12.2026) | valmis |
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
- 21.12.2026 Tuoteosio heti USP-osion jälkeen, paninit ja pitat kahtena karusellina, jotka vaihtuvat itsestään ja pyyhkäisemällä.
- 21.12.2026 Jarnon tekstit kaikille sivuille. Hi-fi-sivujen tekstit ovat voimassa, eivät wireframejen vanhemmat.
- 21.12.2026 Tarinavaihdin pois segmenttisivuilta, koska tarinoita on alkuun yksi.
- 21.12.2026 Pita sopii turbouuniin (vertailutaulukko), ja materiaalien A4/A6 ja A6 ovat nyt A5.
- 23.12.2026 Tarinakuva on segmentin oma myyntipaikka, ja myyntipaketin kuva on myyntimateriaaleista (Miskan toive).
