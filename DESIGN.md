# DESIGN: Mr. Panini, Jälleenmyyjäksi (hi-fi, desktop 1440)

Luonnos 16.12.2026, päivitetty samana päivänä nykyisen sivuston mittauksella. Vaihe 1/7 (brief ja periaatteet), odottaa Ollin nyökkäystä ennen kuin mitään piirretään.

**Ollin linjaus 16.12.:** "mitä enemmän sivusto käyttää nykyisiä design tokeneita, sen parempi." Tämä on päätös: hi-fi rakennetaan nykyisen mrpanini.fi-teeman tokeneista, ja uusi arvo lisätään vain, kun nykyinen ei riitä (ja se kirjataan tähän perusteluineen).

**Lähtöaineisto**
- Hyväksytyt wireframet: canvaksen sivu Lopulliset, desktop-artboardit `Etusivu-WF` ja `Seg-Baarit-WF-D1` + `D2` (render: `hifi/lahto/etusivu-1440.png`, `hifi/lahto/baarit-1440.png`).
- Nykyinen sivusto: mrpanini.fi (WordPress-multisite, teema `mrpanini-fi`, GDS-pohjainen) mitattu lasketuista tyyleistä 16.12. (luku 3). Etusivu, Jälleenmyyjäksi ja Tuotteet katsottu.
- mrpanini.se on samassa multisitessa, mutta sen ilme on eri ja vanhempi (valkoinen puupohja, käsialaotsikot, keltaiset ääriviivapainikkeet). Se ei ole tämän työn pohja. Kieliversiot ovat avoin kysymys 17.
- Sisältö: asiakkaan briefit ja HoReCa 2027.pdf; hinnat ja yhteiset faktat Generon esityksestä. Avoimet sisältökysymykset: `canvas/kysymykset-mr-panini.md`.
- Mobiili 390 tehdään hi-fissä myöhemmin jokaiselle sivulle (profiilin oletus), nyt vain desktop.

## 1. Brief lyhyesti

**Liiketoimintatavoite:** yrittäjä pyytää myyntipaketin (lomake). Kaikki muu sivulla tukee tätä yhtä pyyntöä.

**Pääpersoona: myyntipaikan omistaja tai vastaava** (baari, kahvila, kioski, tapahtumapaikka).
- Tehtävä sivulla: tunnistaa oma myyntipaikkansa, nähdä mitä se vaatii ja mitä siitä saa, pyytää paketti.
- Epäilyt (wireframen UKK:sta ja heron faktoista): maksaako, tarvitaanko keittiö, kuinka nopeasti tuotteet tulevat, säilyvätkö ne.
- Luottamuksen lähde: tunnettu suomalainen brändi, oikea tuote, luvut (0 €, 7 vrk, 4 min, hinnat), muut samanlaiset paikat (referenssit puuttuvat vielä, ⚠ kysymys 14).
- Laite ja konteksti: ⚠ ei tiedossa aineistosta. Oletus: desktop ja mobiili molemmat, päätös tehdään työpäivän keskellä.

**Sävy**
- On: suora, laskelmoiva, lämmin.
- Ei ole: kuluttajamainos, kilpailu- ja kampanjasivu, hypettävä.

Huomio: nykyinen sivusto puhuu kuluttajalle (aaltoreunat, logon hahmo heron kulmassa, "Uusi maku!" -tarrat, kilpailut). Jälleenmyyjäsivu käyttää samoja tokeneita, mutta sävy on myyjälle: sama brändi, asiallisempi ääni.

## 2. Periaatteet

Viisi valintaa. Jokainen kertoo, kumpi voittaa, kun kaksi hyvää asiaa törmää. Näillä hylätään hi-fi-ratkaisuja tarkistuspisteissä.

### P0. Nykyinen token ennen uutta arvoa (Ollin linjaus 16.12.)
Jokainen väri, fontti, koko, väli, säde ja painike otetaan ensin nykyisestä teemasta (luku 3). Uudet lohkot ja tyylit ovat sallittuja, kunhan ne eivät poikkea liikaa brändistä (Olli 16.12.): ne rakennetaan teeman väreistä, fonteista ja muotokielestä, ja ne kirjataan päätöslokiin.
- Hylkää ratkaisu, joka tuo brändiin vieraan värin, fontin tai muotokielen. Uusi lohko tai uusi koko on sallittu, kun se näyttää kuuluvan mrpanini.fi:hin.
- Seuraus: sivu on helppo toteuttaa nykyiseen WordPress-teemaan, ja se näyttää heti osalta mrpanini.fi:tä.

### P1. Luku voittaa adjektiivin
Kun luku ja brändin tunnelma kilpailevat samasta paikasta, luku saa suurimman typografisen painon ja tunnelma väistyy. Lukija on yrittäjä, joka päättää rahalla ja ajalla: 0 € konseptimaksu, 7 vrk säilyvyys, 4 min parilassa, kombo 10,90 ja 12,50 euron välillä.
- Käytännössä: luvut käyttävät otsikkokokoja ja tasalevyisiä numeroita; hintahaarukka ei koskaan katkea riville.
- Hylkää ratkaisu, jossa koriste tai kuva vie silmän ennen heron faktoja tai kombojen hintoja.
- Lähde: wireframen hero-faktakortti ja kombot, UKK:n kysymykset.

### P2. Brändi tokeneissa, ei koristeissa
Sivu tunnistetaan Mr. Paniniksi nykyisistä tokeneista: vaalea keltainen pohja, Monaz-otsikot versaalina maroonina, keltainen pilleripainike Gelicalla. Aaltoreuna on nykyisen sivuston osioraja, ja sitä saa käyttää osioiden välissä (D7). Kuluttajasivun muut koristeet (logon hahmo heron kulmassa, "Uusi maku!" -tarrat) jäävät pois, koska ne kilpailevat lukujen kanssa.
- Käytännössä: pinta-alasuhde noin 75 % pohja (vaalea keltainen #fff4d5 ja valkoiset kortit), 20 % muste (maroon #3d0014, espresso #1c1111), enintään 5 % aksentti (keltainen #ffc72c, punainen #cc1717). Punainen pinta vain footerissa, kuten nykyisellä sivustolla.
- Hylkää ratkaisu, jossa on keltainen tai punainen osiotausta sisältöalueella, koristepillereitä tai uutta brändigrafiikkaa.
- Lähde: hifi.md 1.2 ja 2.3, nykyisen sivuston mittaus.

### P3. Ruoka ja myyntipaikka kantavat, grafiikka ei
Jokaisen osion visuaalinen pääpaino on oikea tuote (panini, pita, kombo) tai oikea myyntipaikka (pöytä, tiski, vitriini, kulkureitti).
- Käytännössä: yksi päättäväinen kuva per osio, tuote terävänä ja isona; kuvat värillisinä ilman harsoa, blurria tai läpinäkyvyyttä päällä. Ikonit vain siellä, missä wireframe ne jo hyväksyi (Font Awesome Duotone).
- Nykyisellä sivustolla on hyvää omaa kuvaa: paninipino keltaisella laattapohjalla, pakkaukset keltaisella pohjalla ylhäältä, kädet ja rullat puupöydällä, kaikkien 14 paninin ja 2 pitan pakkauskuvat sekä parila. Ympäristökuvat (baari, tiski, vitriini, kulkureitti) puuttuvat ja menevät kuvauslistalle.
- Hylkää ratkaisu, joka tarvitsee kuvapankkikuvan toimiakseen.
- Lähde: hifi.md 1.2 (vain oikeat kuvat), NNg photos as content, ⚠ kysymys 18.

### P4. Kuusi segmenttiä, yksi järjestelmä
Segmenttisivuja tulee kuusi. Jokainen hi-fi-ratkaisu suunnitellaan niin, että segmentti vaihtaa vain kuvat ja tekstit, ei komponentteja, värejä eikä sommittelua. Baarit-sivu on malli, ei poikkeus.
- Käytännössä: segmenteillä ei ole omia värejä; Baarit-sivun tumma asiakaspolku-osio on maroon-kaista (sama kuin etusivun nykyinen Jälleenmyyjäksi-nosto) ja sama lohko kaikilla segmenteillä.
- Hylkää ratkaisu, joka toimii vain baarin illassa.
- Lähde: briefin kohta 9 (hub ja segmenttisivu), segmenttijako.

### P5. Yksi pyyntö, yksi ulkonäkö
"Pyydä myyntipaketti" on sivun ainoa keltainen painike, ja se näyttää samalta joka kerta (hero, myyntipaketti, lomake). Muut toiminnot käyttävät nykyisen sivuston tekstilinkkityyliä (Gelica, versaali, punainen, alleviivattu, kuten "Lue lisää tuotteistamme").
- Käytännössä: teeman punainen täytetty painike ei tule tälle sivulle; Lataa materiaalit, Avaa materiaalipankki ja Katso ratkaisu ovat tekstilinkkejä.
- Hylkää ratkaisu, jossa näkymässä on kaksi yhtä painavaa painiketta.
- Lähde: briefin "yksi selkeä konversiopolku", hyväksytty wireframe.

## 3. Nykyisen sivuston tokenit (mitattu 16.12. lasketuista tyyleistä)

### Värit (teeman CSS-muuttujat)
| Muuttuja | Arvo | Nykyinen käyttö |
|---|---|---|
| `--Mr-Panini-Light-Yellow` | #fff4d5 | sivun pohja kaikkialla |
| `--Mr-Panini-Yellow` | #ffc72c | pääpainike, heron taustakuva |
| `--Maroon` | #3d0014 | otsikot, tumma nostokaista, "Uusi maku!" -tarra |
| `--Espresso` | #1c1111 | leipäteksti, painikkeen teksti |
| `--Red` | #cc1717 | etusivun H1, tekstilinkit, toissijainen painike, footerin pohja |
| `--White` | #fff | kortit ja kuvien tausta |
| `secondary` (WP-preset) | #e0e0e0 | harvoin |

### Typografia
| Rooli | Fontti | Koko | Paino | Muuta |
|---|---|---|---|---|
| H1 etusivun hero | Monaz | 64 | 400 | versaali, riviväli 1.15, punainen |
| H1 sisältösivu | Monaz | 47,25 | 400 | versaali, maroon |
| H2 | Monaz | 36 | 400 | versaali, riviväli 1.2, maroon |
| H3 | Poppins | 31,5 | 700 | versaali, maroon (700 ei ole ladattu, selain lihavoi keinotekoisesti) |
| leipäteksti | Poppins | 18 | 500 | riviväli 1.65 |
| pieni | Poppins | 14 ja 15 | 500 | footer |
| navigaatio | Gelica | 15 | 700 | versaali |
| painike | Gelica | 16 | 700 | versaali, kirjainväli 0.64 px |
| tekstilinkki | Gelica | 16 | 600 | versaali, punainen, alleviivattu |

WP-fonttikokopresetit: 15, 16, 18, 20, 42, 64. Ladatut leikkaukset: Poppins 500 ja 600, Gelica 400, Monaz 400.

### Tila, leveydet ja muodot
- Juuren fonttikoko 18 px. Sisältöleveys 45rem (810 px), leveä 81.25rem (1462 px).
- Väliasteikko (WP-preset): 0.44, 0.67, 1, 1.5, 2.25, 3.38 ja 5.06 rem.
- Painike: pilleri (säde 50 px), korkeus 46, sisäväli 10 ja 31 px, keltainen ja espresso-teksti, hover #f8b600.
- Isot kuvat: säde 44 px (etusivun nostot, Jälleenmyyjäksi-kuva). Pienet kuvat ja kortit: noin 20 px.
- Koristeet: aaltoreuna heron alla ja footerin yllä, logon hahmo kurkistaa aallon takaa etusivun heron kulmassa, "Uusi maku!" -tarra.
- Header vaalealla keltaisella, footer punaisella aaltoreunalla. Ne ovat koko sivuston yhteisiä.

### Kontrasti (laskettu 16.12.)
| Pari | Kontrasti | Käyttö |
|---|---|---|
| espresso / vaalea keltainen | 16,8:1 | leipäteksti |
| maroon / vaalea keltainen | 15,9:1 | otsikot |
| espresso / keltainen | 11,8:1 | pääpainikkeen teksti |
| keltainen / maroon | 11,1:1 | korostus maroon-kaistalla |
| vaalea keltainen / maroon | 15,9:1 | teksti maroon-kaistalla |
| punainen / vaalea keltainen | 5,2:1 | tekstilinkki, käy AA:sta |
| keltainen / vaalea keltainen | 1,4:1 | **ei tekstinä eikä merkityksellisenä ikonina** |

## 4. Mitä tämä tarkoittaa hi-fille (lähtökohdat, ei vielä lukittu)

### Header ja footer
- Nykyiset sellaisinaan, koska ne ovat koko sivuston yhteisiä. Wireframen tumma footer ja harmaa header korvautuvat niillä.

### Typografia
- **Kolme perhettä kuten nykyisellä sivustolla:** Monaz (H1, H2), Poppins (H3, leipä, pieni), Gelica (painike, navigaatio, tekstilinkki). Tämä ylittää olli-designin kahden perheen budjetin; poikkeus kirjataan Ollin linjauksella (P0).
- **Koot teeman asteikosta:** wireframen h2 44 px muuttuu teeman 36 px:ksi, h1 teeman 47,25 tai 64 px:ksi. Hifi.md:n mukaan asiakkaan oma asteikko voittaa oletusasteikon.
- **Painot:** Poppins 500 ja 600 (ladatut). H3 käyttää 600:aa eikä keinotekoista 700:aa (D3).
- **Pitkät otsikot:** nykyinen sivu ladoo "Lämmitys parilassa ja tarjoilu myyntipisteessä" Monazilla versaalina 36 px:n koossa kahdelle riville, joten pitkä otsikko toimii H2-koossa. Baarit-heron otsikko (56 merkkiä) testataan H1-koossa, ettei se veny yli kolmen rivin.
- **Ei eyebroweja.** Gelican punainen versaalityyli on nykyisellä sivustolla tekstilinkki, ja sellaisena se käytetään.

### Väri
- Pohja vaalea keltainen kuten koko sivustolla; valkoiset kortit erottavat sisältöä (lomake, kombot, valmistustapataulukko).
- Wireframen harmaat taustakaistat muuttuvat: vaalea kaista on vaalea keltainen, tumma kaista maroon.
- Keltainen vain pääpainikkeessa ja koristeena duotone-ikonin toisena kerroksena.

### Kuvat
- Isot kuvat säteellä 44 px, kuten nykyisellä sivustolla.
- Nykyiset kuvat ensin (P3), puuttuvat kuvapaikkoina ja kuvauslistalla (D6).
- Kuvapaikka voi jäädä tyhjäksi vielä hi-fin jälkeenkin, joten tyhjä kuvapaikka suunnitellaan teeman tokeneista (esim. vaalea keltainen tai valkoinen pinta, säde 44 px) eikä harmaana wireframe-laatikkona, ja osio tarkistetaan sekä kuvalla että ilman. Ei koskaan kuvapankkia täytteeksi.
- Aaltoreuna saa erottaa osioita (D7), esimerkiksi maroon-kaistan alku ja loppu.

### Komponentit
- Pääpainike: teeman pilleripainike sellaisenaan.
- Tekstilinkki: teeman Gelica-linkki sellaisenaan.
- Kortti: valkoinen, säde noin 20 px, ei varjoa (teema on litteä).
- Lomakekentät, taulukko, haitari ja karuselli puuttuvat teemasta tai ovat vain WordPressin oletuksia, joten ne ovat ainoat uudet komponentit. Ne rakennetaan teeman tokeneista ja kirjataan päätöslokiin.
- Tilat (hover, focus, aktiivinen) vasta, kun pääsommittelu on hyväksytty.

### Liike
- Hillitty: vain palaute ja tilamuutokset (haitari, kombon Panini ja Pita -vaihto, karuselli, valintapainikkeet), 200 ja 300 ms välillä, ease-out. Reduced motion huomioidaan.

### Toteutus
- Sivusto on GDS-pohjainen WordPress, joten hyväksytyt hi-fi-lohkot viedään myöhemmin teemaan gds-canvas-to-wp-skillillä. Mitä enemmän teeman tokeneita, sitä vähemmän uutta SCSS:ää.

## 5. Hyväksytyt osiot hi-fiksi (desktop)

Rakenne ja copy pysyvät wireframen mukaisina.

| Sivu | Osio | Painopiste |
|---|---|---|
| Etusivu | Hero, otsikko, pääpainike ja neljä pikalinkkiä | P3 isolla kuvalla, P5 |
| Etusivu | Ingressi | P2: hiljainen |
| Etusivu | Valmis tuote. Tunnettu brändi. (6 USP:tä) | P1 ja P2: checkmark maroonina |
| Etusivu | Millainen myyntipaikka sinulla on? (6 korttia) | P3 ja P4: kuva kantaa, sama kortti kaikille |
| Etusivu | Kaikki myymiseen yhdestä paikasta | P5: tekstilinkki |
| Etusivu | Mitä aloittaminen vaatii? (UKK) | P1 |
| Etusivu | 14 paninia ja 2 pitaa | P3: nykyiset pakkauskuvat |
| Etusivu | Tilaa tukusta tai suoraan, Kolme askelta, lomake | P5 |
| Baarit | Hero ja faktakortti (Panini ja Pita, 0 €) | P1: luvut suurimpina |
| Baarit | Asiakaspolku (tumma osio) | P2 ja P4: maroon-kaista |
| Baarit | Myyntipaketti räätälöidään | P5 |
| Baarit | Valitse sopiva valmistustapa (taulukko) | P1: vain vaakaviivat, suositus korostettuna ilman keltaista pintaa |
| Baarit | Kombot | P1 ja P3: hinta ja tuote yhtä painavina |
| Baarit | Materiaalit sinne, missä päätös syntyy | P3: materiaali oikeassa ympäristössä |
| Baarit | Valitse, miten haluat myydä | P5 |
| Baarit | UKK, Kolme askelta, lomake, muut myyntipaikat | P4: samat lohkot kuin etusivulla |

## 6. Seuraavat vaiheet (hifi.md 1.1)

1. Ollin nyökkäys periaatteisiin (päätökset D1 ja D7 välillä tehty 16.12.).
2. Fonttitesti pisimmillä oikeilla otsikoilla teeman koissa.
3. Yksi suunta (D5): visuaalinen järjestelmä (elementtikollaasi) canvakselle teeman tokeneista.
4. Hero ensin (Etusivu ja Baarit), sitten osio kerrallaan, portit ennen jokaista näyttämistä.

## 7. Päätökset

| | Kysymys | Tila |
|---|---|---|
| D1 | Pysytäänkö nykyisen brändin sisällä? | **päätetty 16.12.:** kyllä, nykyiset tokenit mahdollisimman laajasti (Olli) |
| D2 | Gelica pois, jotta perheitä on kaksi? | **päätetty D1:n seurauksena:** Gelica pysyy nykyisissä rooleissaan (painike, navigaatio, tekstilinkki) |
| D3 | Leipätekstin ja H3:n paino | **päätetty 16.12.:** leipäteksti Poppins 500 kuten nykyisellä sivustolla; H3 Poppins 600 keinotekoisen 700:n sijaan (Olli) |
| D4 | Pohjaväri | **D1:n seurauksena:** vaalea keltainen kuten koko sivustolla, valkoiset kortit |
| D5 | Kolme tyylisuuntaa vai yksi suunta brändin sisällä ja heti hero-variantit? | **päätetty 16.12.:** yksi suunta (Olli) |
| D6 | Kuvat hi-fissä | **päätetty 16.12.:** nykyiset kuvat ja kuvapaikat; kuvapaikat voivat vielä jäädä tyhjiksi, joten jokaisen osion pitää toimia myös tyhjällä kuvapaikalla (Olli) |
| D7 | Aaltoreuna ja logon hahmo | **päätetty 16.12.:** aaltoreunaa saa käyttää muuallakin kuin footerissa (Olli). Logon hahmo (etusivun heron kulmassa aallon takaa kurkistava mies) ei ole erillinen elementti tällä sivulla, ellei Olli toisin päätä |

## Päätösloki
- 16.12.2026 Hi-fi nykyisen mrpanini.fi-teeman tokeneista · syy: Ollin linjaus ("mitä enemmän sivusto käyttää nykyisiä design tokeneita, sen parempi").
- 16.12.2026 Kolme fonttiperhettä (Monaz, Poppins, Gelica) poikkeuksena olli-designin kahden perheen budjetista · syy: P0.
- 16.12.2026 Yksi suunta, ei kolmea tyylisuuntaa (Olli, D5).
- 16.12.2026 Kuvapaikat voivat jäädä tyhjiksi; osiot toimivat ilman kuvaa (Olli, D6).
- 16.12.2026 Aaltoreuna sallittu osiorajana muuallakin kuin footerissa (Olli, D7).
- 16.12.2026 H3 Poppins 600, ei selaimen keinotekoista 700:aa (Olli, D3).
- 16.12.2026 Uudet lohkot ja tyylit sallittuja, kunhan eivät poikkea liikaa brändistä (Olli).
- 16.12.2026 Fonttitesti ja elementtikollaasi canvakselle sivulle Hi-fi (Hifi-Typografia, Hifi-Elementit). Generaattori `hifi/tyokalut/kollaasi.py`, paikalliset esikatselut `hifi/kollaasi-1.html` ja `-2.html`.

### Kollaasin ehdotukset, hyväksytty (Olli 16.12.2026: "kaikki muut ovat hyviä")
- Tyyliroolit 9 sivustolla ja 8 sivulla: H1 etusivu 64, H1 sisältösivu 47,25, H2 ja luvut Monaz 36, kortin otsikko Poppins 600 20, ingressi 500 20, leipä 500 18, pieni 500 15, selite 600 15, painike ja linkki Gelica 16. Teeman H3 (Poppins 31,5 versaali) jää pois uusilta sivuilta, koska kortin otsikko kattaa sen.
- Luvut (7 vrk, 4 min, 0 €, hinnat) H2-tyylillä Monazilla eikä omana roolina; vertailuna Poppins 600.
- Baarit-heron H1 47,25 px noin 780 px palstassa (3 riviä); 64 px:llä samassa palstassa 5 riviä.
- Gelica ladattuna 400:na eikä selaimen keinolihavointina, kuten nykyisellä sivustolla.
- Poppins 500 leipätekstissä on poikkeama skillin painoista 400, 600 ja 700, koska nykyinen teema käyttää sitä (P0).
- 16.12.2026 Myyntipaikkakortissa teksti on kuvan päällä, ja kuvan alareunassa on maroon-liukuväri luettavuutta varten (Olli). Ilman kuvaa kortti on valkoinen, ja teksti on maroonina. Linkki on kuvan päällä keltainen ja valkoisella punainen.
- 16.12.2026 Kuvien ja kuvapaikkojen pyöristys 24 px teeman 44 px:n sijaan, koska 44 px oli liian raju (Olli). Kortit 20 px, kombokortin pieni kuva 12 px.
- 16.12.2026 Etusivun hero kahtena varianttina canvaksella (Hifi-Hero-A, Hifi-Hero-B), molemmat myös ilman kuvaa. Kuva: sivuston pakkauskuvan alkuperäinen (1280 px, `hifi/kuvat/pakkaukset.jpg`, canvas-blob 5b383a0c…). H1 katkeaa ennen sanaa "-jälleenmyyjäksi". Arvioija-agentin löydöksistä korjattu A:n liukuväri otsikon taakse ja B:n kuvan korkeus (320 px), jotta painike ja pikalinkit mahtuvat ensimmäiseen näkymään. Odottaa Ollin valintaa.

- 16.12.2026: Pyydä myyntipaketti -painike siirretty herosta ingressin alle molemmissa hero-varianteissa (Olli: "entä jos siirrämme napin ingressiin?"). Herossa on nyt otsikko ja pikalinkit. Kumoaa 15.12. muutoslokin kohdan 3 (painike pois ingressistä).
- 16.12.2026: Hero A: alareuna ilman aaltoa, korkeus koko näkymä (Olli). Liukuväri kevennetty: vain tekstin taakse vasempaan alakulmaan, kuvan yläosa vapaa (Olli: "mahdollisimman maltillinen"). Otsikossa pehmeä varjo luettavuuden tueksi.
- 16.12.2026: Etusivun ingressi hi-finä Luonnokset-sivun Ingressi A1 -blokilla (Olli): leivän pinta taustalla hitaasti liikkuen, teksti keltaisella korostuksella, logo kallistettuna oikeassa alakulmassa, maroon-painike Pyydä myyntipaketti. Rivitys tasapainotettu, ettei viimeinen sana jää yksin. Gelica 400 kuten muissa painikkeissa.
- 16.12.2026: Olli valitsi hero A:n kuvalla ("tämä on se jolla mennään"). Hero B ja kuvaton versio poistettu canvakselta. Artboard nimetty: Etusivu: hero ja ingressi (Hifi-Hero-A.dc.html). hero.py tuottaa vain A:n.
- 16.12.2026: Etusivun USP:t tiivistetty kuudesta kolmeen ilman tukirivejä (Olli): Suomen suosituin panini tunnetulta suomalaiselta brändiltä / Helppo ja nopea valmistaa ilman raskasta keittiöinvestointia / Valmis markkinointituki ja POS. "Vaihtoehtoja erilaisiin valmistustapoihin" jää pois, koska seuraava osio kertoo valmistustavat. Ulkoasu: H2 ja kolme saraketta, maroon-viiva ja punainen rasti, Poppins 600 26 px (uusi rooli).
- 16.12.2026: USP-osiosta tehtiin kolme varianttia (A maroon-kaista, B keltaiset kortit kuvalla, C iso kuva ja lista), koska ensimmäinen oli Ollin mukaan tylsä eikä hairline tekstin päällä toiminut. Olli valitsi A:n ilman Monazia: maroon-kaista bread-ingressin alla aaltoreunalla, H2 keltaisena, kolme USP:tä riveinä, isot keltaiset rastit, teksti Poppins 600 26 kermanvärisenä. Variantit poistettu canvakselta.
- 16.12.2026: Etusivun Millainen myyntipaikka sinulla on? -osio hi-finä hyväksytyllä segmenttikortilla (3 x 2, teksti kuvan päällä). Kuvina tekoälyllä luodut myyntipaikkakuvat (generated_imgs/segmentit), Olli antoi luvan. Väliaikaisia, kunnes oikeat kuvat tulevat (kuvatarvelista Annelle). USP-kaistan alareunaan kermanvärinen aalto.
- 16.12.2026: Etusivun myyntipaikkakorteista poistettu Katso ratkaisu -linkki, tilalla keltainen nuoli paikan nimen perässä (koko kortti on linkki). Liukuväri pienennetty: 0,82 alareunassa, häviää 46 %:n korkeudella (Olli).
- 16.12.2026: Myyntipaikkakorttien nimet yhdelle riville (Olli): kortin sivupadding 20 px, nuoli 20 px, fonttikoko ennallaan 20 px. Liukuväri häviää nyt 38 %:n korkeudella.
- 16.12.2026: Myyntipaikkakorttien liukuväri vain tekstin taakse (Olli: tekstin yläpuolelle ei väriä, maroon teki lumesta pinkkiä). Liukuväri häviää 66 px:n korkeudella, teksti alkaa 51 px:stä.
- 16.12.2026: Etusivusta variantti Hifi-Hero-A-Varjo (canvas x 8553, Hifi-Hero-A:n oikealla puolella): myyntipaikkakorteissa ei liukuväriä, nimessä kaksikerroksinen tekstivarjo. Odottaa Ollin valintaa.
- 16.12.2026: Varjovariantti hylätty (Olli: "ei tuo toimi"), poistettu canvakselta. Myyntipaikkakorteissa pysyy liukuväri vain tekstin takana.
- 16.12.2026: Etusivun Kaikki myymiseen yhdestä paikasta hi-finä wireframen rakenteella: valkoinen osio, vasemmalla H2, neljä mediapankkilinkkiä (Poppins 600 26 px maroon, punainen nuoli, sama rooli kuin USP-teksti) ja tekstilinkki Avaa mediapankki (P5: ei painiketta). Oikealla kuva 4:3, nyt paninipino väliaikaisena, kunnes mediapankin esikatselukuva saadaan.
- 16.12.2026: Avaa mediapankki on keltainen pääpainike (Olli: "primary cta tyyli tähän"). Poikkeus P5:een: keltainen painike ei ole enää vain Pyydä myyntipaketti -toiminnolla.
- 16.12.2026: Materiaaliosion kuvapaikka tasaharmaa ikonilla (Olli: paninipino huono placeholder; projektista ei löytynyt kuvaa myyntimateriaaleista).
- 16.12.2026: Etusivun Mitä aloittaminen vaatii? hi-finä: kerma osio, otsikko vasemmalla (5/7-jako kuten materiaaliosio), kollaasin haitari plus- ja miinusmerkein punaisella. Vastaus vain ensimmäiseen kysymykseen kuten wireframessa; muut odottavat Mr. Paninia.
- 16.12.2026: Etusivun 14 paninia ja 2 pitaa hi-finä wireframen rakenteella: valkoinen osio, ryhmäotsikot Paninit ja Pitat (Poppins 600 26 px, sama rooli kuin USP), karuselli valuu oikeaan reunaan, nuolinapit maroon-reunuksella, edistymispalkki maroon, Koko valikoima tekstilinkkinä. Tuotekuvat harmaina kuvapaikkoina, paitsi Pita Pulled pork (nykyinen pakkauskuva). Merkinnät (Uutuus, Gluteeniton, Vege) punaisena tekstinä, ei pillereitä.
- 16.12.2026: Tuotekarusellissa nykyiset pakkauskuvat mrpanini.fi:n tuotesivulta (16 kpl, hifi/kuvat/tuotteet). Paninikortit 320 px leveitä, koska pakkaukset ovat vaakamallisia; pitakortit 240 px. Kuvapohja kerma, kuva contain 20 px:n reunalla, hoverilla kuva kasvaa 3 %.
- 16.12.2026: Materiaaliosion tausta tummankeltainen (--yellow-h #f8b600, Olli: valkoinen tylsä). Painike maroon ja kerma kuten ingressissä, nuolet maroon, kuvapaikka kerma.
- 16.12.2026: Tuoteblokin tausta kerma, pakkauskuvat ilman omaa pohjaa kuten nykyisellä sivustolla (Olli). Paninikuvien alue 180 px, kuvat alareunaan tasattuna. UKK vaihdettu valkoiseksi, ettei se sulaudu tuoteblokkiin.
- 16.12.2026: UKK-värivariantit canvakselle (Olli: koko valkoinen huono, ei kahta samaa väriä peräkkäin): 1 maroon, 2 punainen, 3 maroon otsikkopalsta ja valkoinen haitari. Boardit Hifi-Hero-A-UKK1, 2 ja 3 (x 8553, 10153, 11753). Odottaa valintaa.
- 16.12.2026: Olli valitsi UKK-variantin 1 (maroon): otsikko keltainen, haitarin teksti kerma, merkit keltaiset. Variantit 2 ja 3 poistettu canvakselta.
- 16.12.2026: Myyntipaikkaosio Etusivu-boardin aiemman version tyylillä (Olli): tausta keltainen #ffc72c, liukuväri espresso 0,82 alhaalla ja häviää 55 %:n korkeudella (neutraali, ei tee lumesta pinkkiä), korttiteksti kerma, korttivarjo, hoverilla nousu 14 px. USP-kaistan alareunan aalto keltainen. Huom: keltainen myyntipaikka ja tummankeltainen materiaaliosio ovat peräkkäin.
- 16.12.2026: Materiaaliosio vaalea (kerma), koska myyntipaikkaosio on nyt keltainen (Olli). Painike takaisin keltaiseksi pääpainikkeeksi, kuvapaikka tasaharmaa. Järjestys: maroon USP, keltainen myyntipaikat, kerma materiaalit, maroon UKK, kerma tuotteet.
- 16.12.2026: Myyntipaikkaosion otsikko ja ingressi kahdessa palstassa (7/5, alareunat tasattuina), Olli.
- 16.12.2026: Heron pikalinkit samalla tyylillä kuin materiaaliosion linkit (Olli): Poppins 600, nuoli perässä. Heron päällä teksti kerma ja nuoli keltainen. Koko 20 px (t-card-rooli), koska 26 px:llä neljäs linkki rivittyi.
- 16.12.2026: Myyntipaikkojen ingressi lyhennetty (Olli): "Valitse omaasi lähin paikka, niin näet sille sopivan ratkaisun valmiina."
- 16.12.2026: Tuoteosioon yksi nostotuote, Kana-ranch (Olli valitsi vaihtoehdon 1): keltainen pinta ennen paninikarusellia, Uutuus, iso pakkauskuva, kuvaus tiivistetty mrpanini.fi/tuote/kana-ranch/ -sivulta, Laktoositon ja Tuotettu Suomessa samalta sivulta. Karusellin leveä nostokortti poistettu.
- 16.12.2026: Olli: keltainen nostoblokki "ei oikein toimi". Tehty 3 varianttia (Hifi-Hero-A-Nosto1/2/3): 1 karusellin ensimmäinen kortti keltaisena, 2 nosto otsikon vieressä keltaisen ympyrän päällä, 3 täysleveä keltainen kaista, pakkaus yli reunojen. Pääboardilla vielä vanha blokki, kunnes Olli valitsee.
- 16.12.2026: Tuotenosto: Olli valitsi suunnan "tarra kortissa" (referenssi Olipop). Karuselli tasakokoinen, Kana-ranchin pakkauksen kulmassa punainen sahalaitainen Uutuus-tarra (84 px, kallistus 12 astetta, teksti kerma Poppins 600 15). Keltainen nostoblokki ja nostovariantit 1, 2 ja 3 poistettu.
- 16.12.2026: Molemmat pitat uutuuksia (Olli): Uutuus-tarra kumpaankin pitakorttiin, leveä Pita Kebab -kortti tasattu samankokoiseksi.
- 16.12.2026: Tuoteosion otsikko ja ingressi kahdessa sarakkeessa kuten myyntipaikoissa (Olli).
- 16.12.2026: Tuoteosion ingressi tiivistetty ("Tuoretta lähileipomon leipää ja 100 % kotimaista lihaa ja kanaa. Jokainen panini tarkastetaan ennen pakkaamista."), sarakkeet tasattu yläreunaan (Olli).
- 16.12.2026: Tuoteryhmien valmistustapa-ingressit poistettu Paninit- ja Pitat-otsikoiden alta (Olli). Pitojen vierusteksti säilyy.
- 16.12.2026: Tilausosio rakennettu wireframen mukaan: keltainen tausta (tuoteosio on kerma), otsikko vasemmalla 4/8-jaolla, kaksi kermakorttia. Suositeltu vaihtoehto (Tukkujen kautta) maroon-reunalla kuten wireframessa tummemmalla reunalla.
- 16.12.2026: Tilausosio hyväksytty (Olli: "hyvä"). Kolme askelta rakennettu: maroon tausta (tilaus keltainen), otsikko keltainen, kolme saraketta, numerot Monaz 64 px keltaisina ilman ympyrää, ohut kermaviiva sarakkeen yläreunassa, tekstit wireframesta sanatarkasti.
- 16.12.2026: Yhteydenottolomake rakennettu samaan maroon-osioon askelten alle kuten wireframessa (ohut viiva välissä): otsikko keltainen, ingressi kerma, myyntiedustaja kuvapaikalla (henkilökuva kun saadaan), lomake kermakortissa valkoisilla kentillä, keltainen pääpainike. Kentät ja tekstit wireframesta.
- 16.12.2026: Askelten ja lomakkeen välinen hairline poistettu (Olli), väli 144 px tyhjää.
- 16.12.2026: Footer lisätty nykyiseltä mrpanini.fi-sivustolta (Olli: "käytämme samaa mikä on nykyisellä saitilla"): punainen tausta ja aalto, logo, some-ikonit, myyntikonttori, Tuotteet-painike ja linkkilista, typografia sivuston arvoilla (Poppins 14/500, otsikot 18/700). Poikkeama tyyliasteikosta, koska footer on sama komponentti kuin nykyisellä sivustolla.
- 16.12.2026: Hi-fi-etusivu julkaistu GitHub Pagesiin omaan repoon ollirimpilainen/mrpanini-hifi (https://ollirimpilainen.github.io/mrpanini-hifi/), erillään wireframe-protosta. Generointi: python3 hifi/tyokalut/hero.py, sitten python3 hifi/tyokalut/pages_hifi.py <repokansio>.
- 16.12.2026: Baarit-hi-fi aloitettu omalle boardille (Hifi-Baarit, generaattori hifi/tyokalut/baarit.py, yhteiset osat hero.py:stä). Hero: maroon, teksti ja faktakortti vasemmalla (7/12), kuva oikealla (5/12), otsikko 48 px, jotta mahtuu neljälle riville.
- 16.12.2026: Hi-fi ilman paikkamerkkejä (Olli: "voit tehdä hifin ilma paikkamerkkejä, sillä meidän pitää arvioida miltä ne näyttävät"). Esimerkkiarvot, VAHVISTETTAVA ennen toteutusta: pitan säilyvyys 5 vrk ja 2 min mikrossa (kysymykset 1 ja 2).
- 16.12.2026: Baarit, ilta-osio: kerma, kuva vasemmalla (karusellin tarinakuva, venyy tekstipalstan korkuiseksi), oikealla otsikko, ingressi, neljän vaiheen aikajana (maroon pallot, viimeinen keltainen) ja karusellin nuolet ja edistymispalkki etusivun tuotekarusellista. Kuva on tasaharmaa kuvapaikka, koska kuvageneraattorin kiintiö oli täynnä; tilalle baarikuva tai referenssibaarin oma kuva.
- 16.12.2026: Baarit: heron alareuna suora, aalto vasta ilta-osion alareunassa (Olli: "tehdään tähän tasainen reuna, ja seuraavaan aaltoileva").
- 16.12.2026: Baarit, myyntipaketti: keltainen, aalto ilta-osion ja tämän välissä. Vasemmalla otsikko, ingressi ja kolme kohtaa checkmarkilla ja hairlineilla (kuten etusivun USP-checkmarkit), oikealla kuvapaikka (myyntipaketti baarin tiskillä). Painike maroon, koska keltainen primary ei erotu keltaiselta taustalta.
- 16.12.2026: Baarit, myyntipaketti etusivun USP-blokin tyyleillä, layout ennallaan (Olli: "tehdään samoilla tyyleillä kuin etusivun usp blokc (mutta tämä layout)"): maroon tausta, keltainen otsikko, kerma ingressi, isot keltaiset checkmarkit, kohtien otsikot kerma 26 px, ei hairlineja, painike keltainen primary. Korvaa edellisen rivin keltaisen taustan ja maroon-painikkeen.
- 16.12.2026: Baarit, vertailu: kerma, aalto myyntipaketin alareunassa. Otsikko ja ingressi kahdessa palstassa (kuten etusivun myyntipaikat). Taulukossa laitekuvat (kuvapaikat), suositeltu Airfryer valkoisena sarakkeena maroon-reunalla ja punaisella tekstirivillä "Suosittelemme baareille" (ei pilleriä). Mikron esimerkkiarvot, VAHVISTETTAVA: 1-2 pitaa kerralla, 2 min (kysymys 2).
- 16.12.2026: Baarit, vertailu: suositus kevyemmäksi (Olli: "ehkä tuo suositus on hieman liian vahva. riittäisikö vaan punainen reunus?"): valkoinen tausta pois, reunus punainen. Teksti "Suosittelemme baareille" jäi laitenimen alle.
- 16.12.2026: Baarit, kombot: maroon, aalto vertailun alareunassa. Otsikko ja ingressi kahdessa palstassa. Vasemmalla panini/pita-valitsin wireframen haitarimallina (aktiivinen Panini keltaisena Kana-ranch-pakkauskuvalla, Pita kapeana pystytekstillä), keltainen plus, oikealla kolme kombokorttia kermalla hintoineen, alla puolikas panini ja jaettava platter. Board näyttää Panini-tilan; pitan kombot ja hinnat puuttuvat yhä lähteestä, eikä niitä näy tässä tilassa.
- 16.12.2026: Baarit, vertailu ilman aaltoreunoja kummallakaan puolella (Olli: "ei kummallekkaan puolelle aaltoreunoja"); osiovälit 112 px suorilla reunoilla.
- 16.12.2026: Baarit, kombot: valitsimen Panini-kuvaksi pystyssä seisova panini (Olli: "etsi ja rajaa kuva paninista, joka on pystyssä"), mrpanini.fi:n pinokuva rajattuna pystymuotoon (hifi/kuvat/panini-pysty.jpg), täyttää paneelin.
- 16.12.2026: Baarit, materiaalit: kerma, suora reuna kombojen jälkeen. Neljä kosketuspistettä rinnakkain (kuvapaikka 3:4, otsikko, kuvaus, materiaalit punaisilla bulleteilla, listat tasattu subgridillä). Alla referenssikeissi kuva ja teksti -asettelulla ja keltainen primary-painike materiaalipankkiin. Referenssin teksti on ESIMERKKI ulkoasun arviointiin, oikea paikka ja tarina puuttuvat (vahvistettava).
- 16.12.2026: Baarit, materiaalit: referenssikeissi poistettu, lisätään myöhemmin kun tarina saadaan (Olli: "referenssitarinaa ei vielä tule. voimme lisätä sen sitten myöhemmin"). Materiaalipankin painike jäi korttien alle.
- 16.12.2026: Etusivu, USP-blokki: alareunaan lisää tilaa, padding-bottom 128 px:stä 168 px:iin (Olli: "alareunaan voisi nostaa hieman korkeutta, pohja tulee ihan hieman liian aikaisin vastaan").
- 16.12.2026: Baarit, kombot: tausta var(--yellow) #ffc72c, sama kuin etusivun tilausblokissa (Olli: "tämä voisi olla oranssilla taustalla"; yritykset #f7941d "väärä oranssi!" ja #f8b600 "ovatko nämä 2 muka sama väri?"). Otsikko, ingressi, plus ja Pita-paneelin teksti maroonilla. Kortit pysyvät kermana.
- 16.12.2026: Baarit, konfiguraattori jätetty toistaiseksi pois, tehdään myöhemmin (Olli: "voit jättää konfiguraattorin toistaiseksi pois. tehdään se myöhemmin. tee vaan sivu muuten loppuun").
- 16.12.2026: Baarit, loppuosa etusivun komponenteilla: UKK keltaisella (wireframen neljä kysymystä, vastaus vain konseptimaksuun, muut kiinni), askeleet ja lomake maroonilla (myyntipaikkavalinta pois, koska segmentti tiedetään), muut myyntipaikat kermalla (viisi korttia ilman Baareja, otsikko "Ratkaisu myös muille myyntipaikoille"), footer. Taustat vaihtelevat, jotta samanväriset osiot eivät osu peräkkäin.
- 16.12.2026: Baarit, myyntipaketin alareunaan aalto takaisin, kerma kohti vertailua (Olli: "sittenkin aaltoreuna tähän"). Vertailun alareuna pysyy suorana.
- 16.12.2026: Baarit, UI-audit (Olli: "käy ui audit läpi, ja korjaa jos on korjattavaa"). Korjattu: heron luvut 22/700 (700 ei ladattu, keinolihavointi) teeman rooliin 26/600; kombokorttien otsikko samaksi kortin otsikoksi (20/600) kuin lisäkorteissa, "Mr. Panini & juoma" selitteeksi 15/600; kombot ja materiaalit alapadding 112 kuten muut suorat reunat; muut myyntipaikat 3+2 täyttävään ruudukkoon (ei tyhjää kolkkaa) ja otsikko yhdelle riville. Ei korjattu, jo päätetty: Poppins 500 (D3), kolme perhettä (P0), 13 tyyliroolia (etusivulla 14, teeman asteikko), kuvan päällä oleva teksti (gradientti, kontrastimittari ei näe sitä), mobiili myöhemmin.
- 16.12.2026: Julkaistu Pagesiin (index.html ja baarit.html, etusivun Baarit-kortti linkittää Baarit-sivulle, Baarit-sivun logo etusivulle) ja Miroon (board uXjVEG4yFHE=, kaksi kuvaa wireframejen oikealle puolelle, x 5680 ja 7380, yläreuna -3834). Olli: "julkaise pagesiin ja miroon".
- 16.12.2026: Baarit, kombot: "Mr. Panini & juoma/olut/dippi" -rivit poistettu korteista (Olli: "nämä voi poistaa. kyllä ihmiset ymmärtävät ilmankin").
- 16.12.2026: Baarit, heron luvut takaisin 22/700 (Olli: "voimme kyllä tehdä sivustolle lihavoidun tyylin. palauta"). Poppins 700 ladataan nyt oikeana leikkauksena Baarit-sivulla, joten lihavointi ei ole keinotekoinen. Uusi tyylirooli: luku 22/700.
- 16.12.2026: Pages-julkaisu skaalautuu ikkunan levyiseksi (html 1440 px + zoom = ikkunan leveys / 1440), testattu leveyksillä 1000 ja 1920 (Olli: "protossa ... on viewport väärin"). Miron Baarit-kuva vaihdettu uuteen versioon ja vanha poistettu.
- 16.12.2026: Baarit, ilta: "Muut baarit myyvät jo Mr. Paninia" ja selaa-ohje poistettu, nuolet jäivät (Olli: "tämä on liian korkea blokki. poistetaan \"muut baarit ...\" kyllä käyttäjä osaa vaihtaa nuolista"). Aikajanan välit tiivistetty.
- 16.12.2026: Baarit, otsikko ja ingressi tasataan yläreunaan kaikissa kahden palstan aloituksissa (vertailu, kombot, materiaalit) (Olli: "Top algin").
- 16.12.2026: Baarit, kombot: Panini/Pita-valitsin toimii (Olli: "tässä ei ole toiminnallisuuta"). Pita-tilassa paneelissa Pita Kebab -pakkauskuva ja hinnat vaihtuvat. Pitan hinnat ESIMERKKEJÄ, vahvistettava: juoma 9,90-11,50 €, olut 13,90-16,90 €, dippi 8,90-10,50 €. Puolikas panini ja platter pysyvät samoina.
- 16.12.2026: Baarit, kombot: Panini-paneelin kuva vaihdettu (Olli: "valitaan tähän jokin toinen panini kuva. on nyt liian lähellä tuota oranssia taustaväriä"). Uusi kuva: panini pystyssä paperipussissa kioskin edessä, rajattu Kioskit-segmenttikuvasta (hifi/kuvat/panini-kioski.jpg). Sama kuva on myös sivun lopun Kioskit-kortissa.
- 16.12.2026: Baarit, kombot: tuotenimi ("Panini", "Pita") valitun paneelin alareunan keltaisella kaistalla kuvan alla, koska maroon teksti ei erotu valokuvan päältä (ei tekstivarjoa eikä harsokerrosta).
- 16.12.2026: Baarit, kombot: myös kapea (valitsematon) paneeli näyttää kuvan kuten referenssissä (Olli: "panini + pita bollkkiin pitäisi kuvan näkyä myös pienenä niin kuin referenssissä"). Panini: valokuva koko paneelissa, tumma liukuväri alaosassa ja kerma pystyteksti, sama kuin myyntipaikkakorteissa. Pita: pakkauskuva paneelin yläosassa, koska pitasta ei ole valokuvaa (tarvitaan kuva, kun kuvagenerointi palautuu). Valittu paneeli 2,6:1.
- 16.12.2026: Baarit, kombot: tuotenimi on sama tyyli valittuna ja pystyssä, ja se kääntyy wireframen tapaan (Olli: "tekstin pitää olla tuo sama mikä on nyt pystyssä, ja sen pitää kääntyä samalla tavalla kuin wireframessa"). Sama span pyörähtää -90 asteesta vaakaan 0,8 s:ssa, käyrä cubic-bezier(.32,.72,0,1), paneelin leveys samassa tahdissa, valittu 4:1 kuten wireframessa, hover nostaa kapeaa paneelia. Panini: valokuva koko paneelissa ja kerma nimi liukuvärin päällä molemmissa tiloissa (keltainen kaista poistettu).
- 16.12.2026: Etusivu, tuotekortit: oma punainen Uutuus-tähtitarra korvattu nykyisen sivuston leimalla "Uusi maku!" (Olli: "sivustolla on jo tämä sama leima! käytä sitä"). Kuva teeman tiedostosta build/images/badges/uutuus.png (138 x 82, hifi/kuvat/badges/), 80 px leveänä pakkauksen vasemmassa yläkulmassa kuten mrpanini.fi:n tuotelistassa. Kehittäjälle: käytä teeman .product-badge-kuvaa, älä uutta.
- 17.12.2026: Etusivu, hero: kuvaksi Ollin antama flat-lay (panineja pellillä, Mozzarella-, Americano- ja Hot chili -pakkaukset keltaisella laattapöydällä), hifi/kuvat/hero-flatlay.jpg (Olli: "laita tämä kuva heroon"). VAHVISTETTAVA: tiedosto on vain 512 x 341 px, toteutukseen tarvitaan alkuperäinen vähintään 2880 px leveänä. Pakkauksissa on vanha ilme.
- 17.12.2026: Etusivu, hero: korkeus sovitetaan näkymään, jotta pikalinkit näkyvät ilman vieritystä (Olli: "heron pikalinkit eivät vieläkään näy above the fold"). height: clamp(560px, fold miinus header 104px, 796px). Canvaksella fold 800 px (1440 x 900 -kannettava selaimen palkkien jälkeen), Pagesissa skaalausskripti laskee foldin ikkunasta. Kehittäjälle: min(796px, 100svh miinus headerin korkeus), alaraja 560px.
- 21.12.2026: Miskan palaute (sähköposti 18.12.2026) hi-fiin, Olli: "Hi-fiin seuraavaksi".
  - Etusivu, tuotteet: paninit ja pitat vierekkäin kahdessa valkoisessa kortissa. Iso pakkauskuva, yksi tuote kerrallaan, vaihtuu 4 s välein (häivytys 0,6 s), edistymispalkki ja pyöreä Pysäytä/Jatka-painike (WCAG 2.2.2). Reduced motion: ei vaihtoa, ensimmäinen tuote näkyy. Osio siirretty heti USP:iden jälkeen, USP-osion alareunan aalto kerman värinen. Järjestys: USP (maroon), tuotteet (kerma), myyntipaikat (keltainen), mediapankki (kerma), UKK (maroon), tilaus (keltainen).
  - Baarit, vertailu: pita + turbouuni sopii (Miska; varmistaa vielä sisäisesti).
  - Baarit, materiaalit: A4/A6 ja A6 vaihdettu A5:ksi; kylmävitriinin kaksi samaa riviä yhdistetty.
  - Baarit, kombot: Pita-tilassa omat kombot: Juoma, Ranskalaiset, Tuunattu pita (täytetään esim. kasviksilla, lisämyynti). VAHVISTETTAVA: pitan hinnat ja Ranskalaiset-kombon kuvaus ovat esimerkkejä.
  - Baarit, UKK: yksi segmenttikohtainen kysymys ensimmäiseksi. VAHVISTETTAVA: "Mikä laite sopii baariin parhaiten?" on esimerkki, sisältö Elinalta.
- 21.12.2026: Jarnon copy Lopulliset-sivun wireframeista hi-fiin (Olli: "Vaihda Jarnon copy"): etusivun ingressi, USP:t, tuoteosio (otsikko, teksti, valmistustavat korteissa), segmentti-ingressi, mediapankin otsikko, UKK-otsikko, tilaus, askeleet ja lomake (painike "Ottakaa minuun yhteyttä"); Baarit-sivun hero, ilta, myyntipaketti, lämmitystapa, kombot, materiaalit ja UKK-otsikko. Pikalinkki "Mediapankki". Jarnon kirjoitusvirheet korjattu (tuotteilla, ennemmin, ilman, Mikroaaltouunissa). Wireframen ⚠-kohdissa pidetty hi-fin esimerkkiarvot. Footer ja segmenttikorttien nuolilinkit pysyvät hi-fin omina.
- 21.12.2026: Baarit, ilta-osio: tarinavaihdin (nuolet ja palkki) poistettu, koska alkuun on vain yksi tarina (Olli).
- 21.12.2026: Hi-fi-sivulle muut segmenttisivut (Kahvilat, Kioskit, Liikunta, Tapahtumat, Matkailu) Baarit-hi-fin rakenteella ja Jarnon copylla (Olli: "hi-fi sivulle tarvitaan myös kaikki segmenttisivut, joissa on jarnon copy"). Generaattori hifi/tyokalut/segmentti.py lukee tekstit wireframeista canvas/live-2112/. VAHVISTETTAVA: pitan säilyvyys ja valmistusaika heron korteissa (Baarit-esimerkki 5 vrk ja 2 min), pita-kombojen hinnat (Baarit-esimerkit), UKK:n segmenttikysymys (esimerkki "Mikä laite sopii ... parhaiten?"). Wireframen ⚠-merkit poistettu: Kioskit "Mr. Panini & olut" ilman kuvausta (sopivuus kioskeihin varmistetaan), Liikunta "Suosittelemme elämyskohteille", Matkailu "Suosittelemme asemille". Kirjoitusvirheet korjattu: asiakkaiden, kulkuvälineisiin.
- 21.12.2026: Etusivun tuotekaruselli vaihtuu myös pyyhkäisemällä (Olli: "tuotekarusellissa kuva voisi vaihtua swaippaamalla"). Toteutus: vaakavieritys scroll-snapilla (kosketus ja ohjauslevy), hiirellä raahaus, nuolinäppäimet kun karuselli on fokuksessa. Automaattinen vaihto 4 s välein jatkuu, käyttäjän pyyhkäisy aloittaa ajan alusta, pysäytä-painike pysäyttää. Reduced motion: ei automaattista vaihtoa, pyyhkäisy toimii.
- 21.12.2026: Tuotekaruselli liukuu aina samaan suuntaan (Olli: "molemmat voisivat liukua aina samaan suuntaan"): ensimmäisen tuotteen kopio on listan lopussa, ja viimeisestä tuotteesta liu'utaan siihen, jonka jälkeen hypätään huomaamatta alkuun. Pitoille "Koko valikoima" -linkki osoitteeseen https://mrpanini.fi/tuotteet/#pitat (Olli). Paninien linkki odottaa osoitetta.
- 23.12.2026: Heron flat-lay vaihdettu alkuperäiseen (Olli: "githubin versiossa on todella huonolaatuinen hero kuva", "meillä on se varmaan drivessä"). Lähde: Drive, KMS_1009.jpg, 8256 x 5504 px. Protossa 3200 px leveä versio, hifi/kuvat/hero-flatlay.jpg. Korvaa 17.12.2026 merkinnän 512 px:n tiedostosta.
- 23.12.2026: Segmentti- ja materiaalikuvat Ollin antamasta Drive-kansiosta "Mr. Panini jälleenmyyntisivun kuvat" (Olli: "tässä on koko sivustolle kuvia"). Baarit: Istuskelupaikat. Kahvilat: Panini kahvilassa. Kioskit: Elämyskioski. Liikunta: Pitat keilahallissa. Matkailu: Panini huoltoasemalla kinkku. Etusivun mediapankki sekä Kahvilat- ja Matkailu-sivujen tarinakuva: Linjastoravintola-kahvila. Segmenttisivujen myyntipaketti: Tiskiravintola. Materiaalikortit (Pöydässä, Tiskillä, Kylmävitriinissä, Kulkureitin varrella): rajaukset samoista kuvista. VAHVISTETTAVA: Tapahtumat käyttää yhä väliaikaista tekoälykuvaa, koska kansiossa ei ole tapahtumakuvaa. Harmaina ovat vielä laitekuvat, kombokuvat, yhteyshenkilö ja Baarit-, Kioskit-, Liikunta- ja Tapahtumat-sivujen tarinakuva. Elämyskioskin lipussa on kirjoitusvirhe HEKUMMAN (oikein HERKUMMAN).
- 23.12.2026: Kuvalistan "Mr. Panini HoReCa-sivut kuvatarpeet" (Google Slides, 18.12.2026) kuvat hi-fiin täsmälleen listan mukaan (Olli: "tässä on myös listaus", "noudata sitä mitä on listattu - älä sovella"). E9 mediapankki: "Ympäristö: Pöydässä", 4:3 (listan kommentti 22.12.2026, Miskan toive logon tilalle). S2 tarinakuva: listan kuva (halkaistu panini, tiedosto Kana-BBQ-pekoni_stack_edited.png; yhteenvedossa nimi "nduja-stack"). S3 myyntipaketti: panini ja olut. S6 laitekuva: Metos-parila (listan tiedosto 466 x 500 px, alkuperäinen puuttuu). S8 valitsin: panini, kola ja ranskalaiset. S10, S11 ja S12 kombot: juoma, olut ja dippi, 1:1. Muut kombot ovat harmaita, koska niille ei ole kuvaa listalla: kahvi, energiajuoma, ateriat, Jr. Panini, Mr. Panini sellaisenaan ja pitan kombot. S13 puolikas panini ja S14 platter harmaina 4:3, kuvaus 14.1.; jos ei ehditä, kohtia ei julkaista. S9 pitakuva sekä S4, S5 ja S7 (mikro, airfryer, turbouuni) odottavat kuvaa.
- 23.12.2026: Myyntipaikka- ja ympäristökuvissa Drive-kansio "Mr. Panini jälleenmyyntisivun kuvat" on uusin lähde, kuvalistan dioilla on vanhat luonnokset (Olli: "drive kansiossa on viimeisimmät kuvat"). Tarkistettu: sivuilla on kansion kuvat, kansiossa ei ole uudempia versioita.
- 23.12.2026: Yhteyshenkilön kuva (E12, S19) kaikille sivuille (Olli: "etsi Elina kovasen kuva"). Lähde: https://mrpanini.fi/yhteystiedot/, kuva Elina Kovasen nimen vieressä (elinajarvinen-150x150-1.png). VAHVISTETTAVA: tiedosto on vain 150 x 150 px, tarkkaan näyttöön tarvitaan vähintään 176 x 176 px. Pyydetään Mr. Paninilta alkuperäinen.
- 23.12.2026: Segmenttisivujen tarinakuva (S2) on segmentin oma myyntipaikka ja myyntipaketti (S3) kuva myyntimateriaaleista (Miskan toive 21.12.2026, sähköpostiketju "kuvatarpeet"; Olli: "Vaihda kuvat"). Korvaa kuvalistan kuvat S2 ja S3. Tarinakuvat ovat rajauksia Drive-kansion kuvista: Baarit Istuskelupaikat, Kahvilat Linjastoravintola-kahvila (vitriini), Kioskit Elämyskioski, Liikunta Pitat keilahallissa, Matkailu Linjastoravintola-kahvila (palvelutiski). Myyntipaketti: Tiskiravintola. VAHVISTETTAVA: Tapahtumat käyttää väliaikaista tekoälykuvaa, koska kansiossa ei ole tapahtumakuvaa. Miska pyytää merkitsemään tekoälyllä tuotetun sisällön lain ja hyvän tavan mukaan.
