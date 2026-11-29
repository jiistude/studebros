# Poikien pelit -sivu

Tämä projekti kokoaa Brunon, Wernerin ja Moritzin ottelut yhdelle sivulle osoitteeseen
**basket.stude.fi** ja tuottaa niistä yhden kalenterin, jonka kuka tahansa voi tilata
puhelimeensa. Tiedot haetaan Koripalloliiton tulospalvelun julkisista kalenterisyötteistä.
API-avainta ei tarvita.

Kaikki ylläpito tehdään selaimessa GitHubissa. Koodia ei tarvitse kirjoittaa.

## Sisällys

- [Seuratut joukkueet](#seuratut-joukkueet)
- [Arjen ylläpito](#arjen-ylläpito) — tulokset, poissaolot, käsin lisätyt pelit, striimit
- [Kalenterin tilaaminen](#kalenterin-tilaaminen)
- [Jakaminen](#jakaminen)
- [Asetukset](#asetukset)
- [Päivitysrytmi](#päivitysrytmi)
- [Jos jokin menee rikki](#jos-jokin-menee-rikki)
- [Tekninen tausta](#tekninen-tausta)
- [Asennus alusta](#asennus-alusta) — vain jos projekti pitää joskus pystyttää uudelleen

---

## Seuratut joukkueet

| Lapsi | Joukkue | Kalenterisyöte |
|---|---|---|
| Bruno | ToPo M1A | `koripallo-api.torneopal.fi/calendar/team/969` |
| Bruno | ToPo U19 | `…/calendar/team/5754904` |
| Werner | HBA M1A | `…/calendar/team/4634877` |
| Moritz | RPC | `…/calendar/team/5756063` |
| Moritz | U15 1D | `…/calendar/team/5000040` |

**Uusi joukkue mukaan:** avaa `joukkueet.json`, klikkaa kynäkuvaketta ja lisää rivi:

```json
{ "lapsi": "Bruno", "nimi": "ToPo U19", "kalenteri": "https://koripallo-api.torneopal.fi/calendar/team/1234567" },
```

Numero on sama kuin joukkueen tulospalvelu-osoitteessa
`tulospalvelu.basket.fi/team/`**`1234567`**`/fixture`. Muista pilkku edellisen rivin perään.

---

## Arjen ylläpito

Kolme tekstitiedostoa, joita muokataan GitHubissa. Ne ovat tarkoituksella tavallista tekstiä
eivätkä yhtä herkkiä kuin `joukkueet.json`: pilkuilla ja sisennyksillä ei ole väliä,
virheellinen rivi ohitetaan eikä ajo kaadu, ja ajon loki kertoo jos jokin rivi jäi
ymmärtämättä. Kaikkia voi muokata myös puhelimella.

### Tulokset ja muistiinpanot — `tulokset.txt`

Tulospalvelun kalenterisyötteissä **ei ole lopputuloksia**. Siksi tulokset kirjataan käsin:

```
2026-10-09 78-71
2026-10-16 54-66 | Tiukka peli. Werner 12 pistettä.
```

Pisteet aina muodossa koti-vieras, samassa järjestyksessä kuin joukkueet näkyvät sivulla.
Sivu päättelee siitä, voittiko vai hävisikö oma joukkue, ja laskee kauden
voitto–tappio-saldon otsikon alle. Muistiinpano pystyviivan jälkeen on vapaaehtoinen.

Jos samana päivänä on useampi peli, tarkenna kellonajalla (`2026-10-09 19:00 78-71`) tai
nimellä (`2026-10-09 78-71 Bruno`).

**Linkki ottelusivulle:** jos rivillä on verkko-osoite, siitä tulee ottelun *Tulos ja
tilastot* -painikkeen kohde. Osoitteen saa kirjoittaa mihin kohtaan riviä tahansa:

```
2026-10-09 78-71 https://tulospalvelu.basket.fi/match/1234567/statistics | Tiukka avaus.
```

Tulospalvelusta haetuilla otteluilla linkki on jo valmiina, joten tätä tarvitaan lähinnä
käsin lisättyihin peleihin. Vaihtoehtoisesti linkin voi antaa `lisapelit.txt`-tiedoston
`linkki:`-rivillä — kumpi tahansa käy, ja `tulokset.txt` voittaa jos molemmat on annettu.

Pelkkä tulos riittää hyvin, ja sen voi lisätä vaikka viikkojen päästä — peli ei katoa
mihinkään, koska se on arkistossa.

### Poissaolot — `poissa.txt`

Peli, jossa poika ei ole kokoonpanossa:

```
2026-10-09 Bruno
2026-11-21 14:00 Moritz
```

Kellonaika tarvitaan vain jos samalla pojalla on sinä päivänä useampi peli. Ilman sitä
merkitään kaikki kyseisen pojan sen päivän pelit.

Merkitty peli näkyy sivulla himmennettynä ja yliviivattuna huomautuksen kanssa, mutta
**kalenteriin sitä ei viedä**. Merkinnän poistaa poistamalla rivin.

### Käsin lisätyt pelit — `lisapelit.txt`

EYBL, maajoukkue, harjoitusottelut ja muut, joita ei ole tulospalvelussa. Tyhjä rivi erottaa
pelit, rivien järjestyksellä ei ole väliä:

```
lapsi: Moritz
joukkue: RPC EYBL
alkaa: 2026-10-24 14:30
koti: Zalgiris Kaunas
vieras: RPC
oma: RPC
sarja: EYBL U15, alkulohko
paikka: Zalgirio arena, Kaunas, Liettua
linkki: https://eybl.eu/
striimi: https://koristv.fi/…
```

Pakollisia ovat vain `lapsi` ja `alkaa`. `striimi` lisää peliin *Katso striimi* -painikkeen. Kenttä `oma` kertoo kumpi joukkue on pojan oma,
jotta se lihavoidaan. `kesto: 100` säätää yksittäisen pelin keston minuutteina.

### Striimit — `striimit.txt`

Suurin osa liiton sarjojen peleistä lähetetään maksullisena KorisTV:ssä. Tulospalvelun
kalenterisyötteessä striimilinkkiä ei ole, eikä sitä voi päätellä ottelunumerosta, joten
linkit kirjataan tähän tiedostoon. Peliin tulee silloin toinen painike: tulevissa
*Katso striimi* ja pelatuissa *Katso tallenne*. KorisTV:n lähetykset ovat maksullisia, mutta
painikkeessa sitä ei mainita, koska käsin lisättyjen pelien striimit (esim. YouTubessa) ovat
usein ilmaisia. Linkki menee
myös kalenterimerkintään.

```
2026-10-18 17:00 Bruno https://koristv.fi/hnmky-m1/games/g/ecfglmo1
2026-10-09 18:30 https://koristv.fi/topo-m1/games/g/t7f4fqcu  # ToPo–HBA, molemmat pojat
```

- Kelloksi käy ottelun alkamisaika tai lähetyksen alkamisaika (KorisTV:ssä yleensä
  5 minuuttia aiemmin). Rivi osuu peliin, joka alkaa enintään 15 minuutin päässä.
- Nimi on vapaaehtoinen. Ilman sitä linkki tulee kaikille samaan aikaan alkaville peleille.
- Tiedosto koskee tulospalvelusta haettuja pelejä. Käsin lisätyn pelin striimi kirjoitetaan
  `lisapelit.txt`-tiedostoon `striimi:`-riville.
- `#`-merkin jälkeen voi kirjoittaa kommentin, esimerkiksi joukkueet.
- Jos rivi ei osu mihinkään peliin, ajon loki kertoo siitä.

**Kuka tiedoston täyttää:** Claude kokoaa rivit KorisTV:n kanavilta pyydettäessä, ja muutokset
tulevat pull requestina. Yksittäisen rivin voi lisätä tai korjata myös itse. Miesten
1-divisioonan ja U19 SM-sarjan lähetykset ovat KorisTV:ssä koko kaudelta, mutta nuorten
pelien lähetykset ilmestyvät yleensä vasta muutamaa viikkoa ennen peliä. Siksi päivitystä
kannattaa pyytää noin kerran kuussa tai kun ottelu siirtyy.

Striimilinkkejä ei haeta automaattisesti. Liitolle on luvattu, että sivu käyttää vain julkisia
kalenterisyötteitä, ja tulospalvelun tai KorisTV:n ajastettu lukeminen rikkoisi lupauksen.

### Tilastolinkin poistaminen

Tulospalvelusta haetulle ottelulle sivu tekee tilastolinkin itse. Jos ottelun sivu on poistettu
(esim. valmistavat ottelut), kirjoita linkin paikalle sana `eilinkkiä`, niin painike jää pois:

```
2026-10-02 18:00 71-83 Werner eilinkkiä | valmistava ottelu
```

### Tilastorivi tuloksen yhteydessä

Pelaajan tilastot kirjoitetaan `tulokset.txt`-riville pystyviivan `|` jälkeen. Kohdat erotetaan
keskipisteellä ` · ` (Macilla **⌥ + Shift + 9**), ja jokainen kohta pysyy kortilla yhdellä rivillä.
Lyhenteet ovat englanninkielisiä, kuten basket.fi:n box scoressa:

```
2026-11-20 18:30 78-54 Werner https://basket.fi/live/?… | Werner 7 PTS · 5 REB · 7 AST · EFF 17 · 28:30 MIN · FG 3/5 · 3P 1/3 · FT 0/0
```

| Lyhenne | Merkitys |
|---|---|
| PTS | pisteet |
| REB | levypallot |
| AST | syötöt |
| STL / BLK / TO | riistot / blokit / menetykset |
| EFF | tehokkuus |
| MIN | peliaika |
| FG | kenttäheitot onnistuneet/yritetyt (2p + 3p yhteensä) |
| 3P | kolmoset |
| FT | vapaaheitot |

### Arkisto — `docs/historia.json`

Tulospalvelun syötteessä on **vain tulevia otteluita**: pelattu peli katoaa syötteestä
kokonaan. Arkisto tallentaa jokaisen kerran nähdyn ottelun pysyvästi, ja ilman sitä pelatut
pelit katoaisivat sivulta jälkiä jättämättä.

Arkistoa ei tarvitse ylläpitää. Se täydentyy itsestään jokaisessa ajossa, ja tuoreempi tieto
korvaa vanhan, joten siirretty ottelu päivittyy oikein. Jos ottelu peruuntuu kokonaan, se jää
arkistoon — merkitse se silloin tiedostoon `poissa.txt` tai poista sitä vastaava kohta
arkistosta käsin.

### Muutokset tulevat voimaan itsestään

Kun painat **Commit changes**, haku käynnistyy automaattisesti ja sivu on ajan tasalla
1–2 minuutissa. *Run workflow* -painiketta tarvitaan vain jos haluat hakea tiedot heti
muuttamatta mitään.

---

## Kalenterin tilaaminen

Sivun ylälaidassa on kolme painiketta. **Tilaaminen ja lataaminen ovat eri asioita**, ja tämä
on ainoa kohta, joka kannattaa selittää isovanhemmille:

| | Mitä tapahtuu |
|---|---|
| **Tilaus** | Kalenteri pysyy yhteydessä sivuun. Siirretyt ottelut ja uudet pelit päivittyvät itsestään. |
| **Lataus** (.ics-tiedosto) | Pelit kopioidaan kalenteriin kertaalleen. Myöhemmät muutokset eivät näy. |

- **Google-kalenteri** avaa Googlen "lisää kalenteri" -näkymän valmiiksi täytettynä. Linkki on
  muotoa `calendar.google.com/calendar/render?cid=webcal://…` — huomaa **webcal**: jos osoite
  annetaan `https`-muodossa, Google avaa vain tavallisen kalenterinäkymän tekemättä tilausta.
- **iPhone tai Mac** avaa Kalenteri-sovelluksen tilausikkunan.
- **Kopioi osoite** on varakeino esimerkiksi Outlookiin. Osoite on
  `https://basket.stude.fi/pelit.ics`.
- **Lapsikohtaiset kalenterit** löytyvät saman laatikon alalaidasta, jos joku haluaa seurata
  vain yhden pojan pelejä.

### Kuinka nopeasti muutokset näkyvät

- **Google-kalenteri** hakee tilatut kalenterit omaan tahtiinsa, tyypillisesti muutaman kerran
  vuorokaudessa. Päivitystiheyttä ei voi säätää.
- **iPhone ja Mac** kysyvät tilauksen yhteydessä päivitysväliä, ja oletus voi olla kerran
  viikossa. Kannattaa valita **kerran tunnissa** tai **kerran päivässä**. Asetuksen voi vaihtaa
  jälkeenpäin: Kalenteri → napsauta kalenterin nimeä hiiren oikealla → *Asetukset* → *Päivitä*.

Ottelusiirto voi siis näkyä kalenterissa vasta seuraavana päivänä. Sivu on aina ajan tasalla
nopeammin, joten epäselvässä tilanteessa se ratkaisee.

Jokaisesta pelistä tulee muistutus kaksi tuntia ennen alkua, ja kalenterimerkinnän sisällä on
suora linkki ottelun sivulle tulospalvelussa.

---

## Jakaminen

Kun osoite liitetään WhatsAppiin tai muuhun palveluun, siitä syntyy esikatselukortti, jossa
näkyy otsikko ja seuraava peli. Jos haluat korttiin myös kuvan, lataa kuva kansioon `docs` ja
lisää `joukkueet.json`-tiedostoon rivi `"jakokuva": "kuva.jpg"`.

Sivun **alalaidassa** on huomaamaton painike **Kopioi viikon pelit viestiksi**, joka kokoaa
seuraavan seitsemän päivän pelit valmiiksi tekstiksi leikepöydälle. Painike näkyy vain jos
pelejä on tulossa, ja se on tarkoitettu sinun omaan käyttöösi.

### Linkki yhden pojan peleihin

Osoitteen loppuun voi lisätä pojan nimen ja näkymän. Sivu avautuu silloin suoraan valmiiksi
suodatettuna:

| Osoite | Avautuu |
|---|---|
| <https://basket.stude.fi/#bruno> | Brunon tulevat pelit |
| <https://basket.stude.fi/#bruno-pelatut> | Brunon pelatut pelit |
| <https://basket.stude.fi/#pelatut> | kaikkien pelatut pelit |

Sama toimii nimillä `werner` ja `moritz`. Isoilla ja pienillä kirjaimilla ei ole väliä, eikä
osien järjestyksellä (`#pelatut-bruno` käy yhtä hyvin).

Helpoin tapa saada linkki on valita sivulla poika ja näkymä painikkeista: osoiterivi päivittyy
itsestään, ja sen voi kopioida sellaisenaan. Kun poika on valittuna, sivu näyttää kaikki hänen
pelinsä kerralla, ei vain etusivun viittä ensimmäistä.

Linkki vain avaa sivun valmiiksi suodatettuna. Vastaanottaja näkee yhä painikkeet ja voi
valita muutkin pojat. WhatsAppin esikatselukortti on sama kaikille linkeille.

### Kävijätilasto

Sivun käyttöä seurataan GoatCounterilla: <https://studebros.goatcounter.com>. Se ei käytä
evästeitä eikä tunnista yksittäisiä kävijöitä, joten evästebanneria ei tarvita.

Raportissa näkyvät sivulataukset ja sen alla tapahtumat eli klikkaukset:

| Tapahtuma | Mitä laskee |
|---|---|
| `tulospalvelu-live`, `tulospalvelu-tilastot` | ottelun painike tulospalveluun (otsikkona pojan nimi) |
| `striimi`, `tallenne` | *Katso striimi* / *Katso tallenne* |
| `kartta` | hallin karttalinkki |
| `tilaa-google`, `tilaa-iphone`, `tilaa-kopioi` | kalenterin tilauspainikkeet |
| `tilaa-bruno`, `tilaa-werner`, `tilaa-moritz` | yhden pojan kalenterin tilaus |
| `kopioi-viikko` | *Kopioi viikon pelit viestiksi* |
| `suodatin-…`, `nakyma-…` | pojan valinta ja Tulevat/Pelatut-painikkeet |

Jakolinkillä avatut sivut näkyvät omina riveinään, esimerkiksi `/#bruno`.

**Rajoite:** kalenterin tilanneiden sovellukset hakevat `pelit.ics`-tiedostoa suoraan, eikä
tilasto näe sitä. Tilastosta näkee, montako kertaa tilauspainiketta on painettu, mutta ei,
montako tilausta on yhä käytössä.

## Ottelun seuraaminen livenä

Jokaisen ottelun kohdalla on painike, joka vie ottelun omalle sivulle tulospalvelussa.
Tulevissa peleissä siinä lukee *Seuraa peliä livenä* ja pelatuissa *Ottelutilastot*.

Linkin muoto tulee asetuksista `ottelun_osoite_tuleva` ja `ottelun_osoite_pelattu`. Jos
tulospalvelu joskus muuttaa osoitteitaan, ks. *Jos jokin menee rikki*.

Jos pelille on kirjattu striimi (ks. *Striimit*), sen vieressä on toinen painike, joka avaa
lähetyksen. KorisTV:n lähetykset ovat maksullisia: yksittäinen ottelu tai kausipassi ostetaan
KorisTV:stä. Käsin lisättyjen pelien striimit voivat olla muualla, esimerkiksi YouTubessa.

---

## Logo

Studenpentujen epävirallinen merkki on koripallo, jonka kolme kenttää ovat poikien seurojen
värit, sekä sanamerkki BWM ikäjärjestyksessä.

Tiedostot ovat kansiossa `docs`, eli ne löytyvät myös osoitteesta `basket.stude.fi/logo.svg`
ja niin edelleen:

| Tiedosto | Mihin |
|---|---|
| `logo.svg` | Pallo ja BWM vaalealle pohjalle |
| `logo-tumma.svg` | Sama tummalle pohjalle |
| `merkki.svg` | Pelkkä pallo, pieniin kokoihin |
| `merkki-tumma.svg` | Sama tummalle pohjalle |
| `favicon.svg` | Selaimen välilehden kuvake |
| `kuvake-180.png` | Kuvake puhelimen kotinäytölle |
| `jakokuva.png` | Esikatselukuva WhatsAppiin, 1200 × 630 |

Sivun otsikossa merkki on upotettuna suoraan sivulle, jolloin se ottaa musteen väriksi
teeman mukaisen sävyn. Tummissa teemoissa myös Wernerin W vaalenee, koska laivastonsininen
häviäisi mustaan.

Jakokuva ei päivity itsestään. Jos otsikko tai osoite muuttuu, pyydä Claudelta uusi.

## Asetukset

Tiedostossa `joukkueet.json`:

| Asetus | Merkitys |
|---|---|
| `otsikko` | Sivun otsikko |
| `kuvaus` | Otsikon alla näkyvä esittelyteksti. Tyhjä merkkijono `""` poistaa sen kokonaan |

Kuvaustekstiin voi lisätä linkkejä ja lihavointia kahdella merkintätavalla:

| Merkintä | Lopputulos |
|---|---|
| `[näkyvä teksti](https://osoite.fi)` | linkki, joka avautuu uuteen välilehteen |
| `[kirjoita meille](mailto:janne@stude.fi)` | sähköpostilinkki |
| `**lihavoitu**` | **lihavoitu** |

Muuta merkintää ei ole, eikä HTML-koodi toimi — se näkyisi sivulla sellaisenaan. Tämä on
tarkoituksellista: yksikään kirjoitusvirhe kuvaustekstissä ei voi rikkoa sivun rakennetta.
Jos linkin osoite ei ala `https://`, `mailto:`, `/` tai `#`, linkki jätetään tekemättä ja
ajon loki huomauttaa siitä. WhatsApp-esikatseluun teksti menee ilman merkintöjä.
| `teema` | Ulkoasu: `lehti-vaalea`, `lehti`, `tulostaulu`, `parketti`, `raikas`, `selkea` tai `iso` |
| `sivun_osoite` | Sivun julkinen osoite. Tästä rakennetaan tilauslinkit ja jakokortti |
| `menneet_paivat` | Kuinka monen päivän vanhat ottelut näytetään (oletus 400) |
| `tulevat_paivat` | Kuinka pitkälle tulevaisuuteen katsotaan (oletus 240) |
| `etusivun_tulevat` | Montako tulevaa ottelua näytetään heti, loput painikkeen takana. `0` = kaikki |
| `etusivun_pelatut` | Montako pelattua näytetään heti, loput painikkeen takana. `0` = kaikki |
| `ottelun_kesto_min` | Kuinka pitkän ajan ottelu varaa kalenterista, minuutteina (oletus 120) |
| `poissa_toiminta` | `himmenna` (oletus) tai `piilota` |
| `lyhenteet` | Joukkueen lyhenne ottelukortin pyöreään merkkiin, esim. `"Torpan Pojat": "TOPO"`. Muille joukkueille lyhenne muodostetaan nimestä automaattisesti |
| `goatcounter` | Kävijätilaston laskentaosoite. Poista rivi, jos tilastointi halutaan lopettaa |
| `ottelun_osoite_tuleva` | Tulevan ottelun linkki tulospalveluun. `{id}` korvautuu ottelunumerolla |
| `ottelun_osoite_pelattu` | Pelatun ottelun linkki tulospalveluun, samalla tavalla |
| `jakokuva` | Kuvatiedoston nimi kansiossa `docs`, joka näkyy jakokortissa (nyt `jakokuva.png`) |
| `lapset` | Nimet ja värit, joilla ottelut merkitään |

Värit on poimittu seurojen logoista: Bruno ToPon keltainen, Werner HBA:n laivastonsininen,
Moritz PuHun punainen. Jokaisella lapsella on neljä väriarvoa:

| Kenttä | Mihin |
|---|---|
| `vari` | Tekstiväri vaaleilla teemoilla — tummennettu versio logon sävystä, jotta kontrasti riittää |
| `vari_tumma` | Tekstiväri tummilla teemoilla — vaalennettu versio |
| `pohja` | Nimitarran pohjaväri, logon oma sävy sellaisenaan |
| `pohja_teksti` | Tekstiväri nimitarran päällä |

Kaksi ensimmäistä ovat tekstivärejä, joten niiden on erotuttava taustasta. Siksi ToPon
keltainen ei kelpaa sellaisenaan vaaleaan teemaan: se saa valkoista vasten kontrastisuhteen
1,4:1, kun luettavuuden raja on 4,5:1. Nimitarrassa sama keltainen toimii, koska siellä se
on pohjavärinä ja teksti sen päällä on tummaa.

Nimitarrat ovat käytössä teemassa `lehti-vaalea`. Jos joku vaihtaa seuraa, muuta kaikki
neljä arvoa.

Teemojen oma värimaailma on tarkoituksella neutraali (valkoinen tai harmaa), jotta väri
merkitsee sivulla vain yhtä asiaa: kenen peli on kyseessä. Ainoa poikkeus on otsikon
koripallo, joka on oranssi.

Ulkoasun vaihtoehdot ovat tiedostossa `teemat.js` omina lohkoinaan kommentoituna. Värit ja
koot voi säätää sieltä ilman että sivun rakenteeseen tarvitsee koskea.

Teemat `lehti-vaalea`, `tulostaulu`, `parketti` ja `lehti` ovat tarkoituksella aina joko
vaaleita tai tummia riippumatta puhelimen tai koneen valoisa/tumma-asetuksesta. Teemat
`raikas`, `selkea` ja `iso` mukautuvat laitteen asetukseen.

`lehti-vaalea` ja `lehti` ovat sama ulkoasu eri pohjavärillä, joten niiden välillä voi
vaihtaa milloin tahansa ilman muita muutoksia.

---

## Päivitysrytmi

| Milloin | Miksi |
|---|---|
| Joka aamu noin klo 6 | Yön aikana tehdyt ottelusiirrot ja tuore päivänäkymä. |
| Joka ilta noin klo 21 | Päivän pelit siirtyvät pelattuihin ja kalenteri pysyy ajan tasalla. |

Rytmiä säädetään tiedostossa `.github/workflows/paivita.yml` kohdassa `schedule`. Ajat ovat
UTC-aikaa eli Suomen aika miinus kolme tuntia kesällä ja miinus kaksi talvella.

> **Sivu ei odota seuraavaa ajoa.** Sivu on staattinen tiedosto, joka on voitu rakentaa
> tunteja sitten, joten selain siivoaa jo pelatut ottelut pois "Tulevat ottelut" -listasta
> heti sivun avautuessa ja päivittää "Seuraava peli" -noston. Ottelu katoaa listalta, kun sen
> alkamisajasta on kulunut `ottelun_kesto_min` verran aikaa.

> **Muista tämä kesällä:** GitHub sammuttaa ajastetut työnkulut, jos projektiin ei tule
> lainkaan muutoksia 60 päivään. GitHub lähettää asiasta sähköpostin etukäteen, ja työnkulun
> saa takaisin päälle yhdellä klikkauksella **Actions**-välilehdeltä.

---

## Jos jokin menee rikki

Sivu kestää häiriöitä: jos yhden joukkueen syöte ei vastaa, muut ottelut näkyvät normaalisti
ja sivulle tulee huomautus. Jos mikään syöte ei vastaa, sivua ei kirjoiteta uudelleen, vaan
edellinen versio jää voimaan. Arkiston ansiosta pelatut ottelut eivät katoa missään
tilanteessa.

| Oire | Syy | Korjaus |
|---|---|---|
| Ajo punaisena, lokissa `HTTP 403` | Tulospalvelu ei päästä GitHubin palvelimia | Kerro Claudelle, siirrytään varasuunnitelmaan |
| Ajo punaisena, lokissa `HTTP 404` | Joukkueen syöteosoite on väärä | Tarkista numero `joukkueet.json`-tiedostosta |
| *tarkista*-vaihe punaisena | Jokin rivi `tulokset.txt`-, `poissa.txt`-, `lisapelit.txt`- tai `striimit.txt`-tiedostossa on väärin tai ei osu peliin (esim. ottelu siirretty) | Avaa ajo: virheelliset rivit näkyvät yhteenvedon *Annotations*-kohdassa. Sivu on silti julkaistu, vain kyseinen rivi jäi huomiotta |
| *julkaise*-vaihe punaisena, lokissa `in progress deployment` | GitHubin edellinen julkaisu on jumissa | Odota hetki ja paina **Re-run failed jobs**; tiedot eivät katoa |
| Ajo punaisena, lokissa `[rejected]` ja `fetch first` | Ajo käynnistettiin *Re-run jobs* -painikkeella | Käynnistä **Run workflow** -painikkeella |
| Ajo punaisena, lokissa `SyntaxError` | Pilkkuvirhe `joukkueet.json`-tiedostossa | Viimeisen rivin perään ei tule pilkkua |
| Tulos ei näy sivulla | Rivi `tulokset.txt`-tiedostossa ei osunut peliin | Katso ajon loki, tarkista päivämäärä |
| Oma joukkue ei lihavoitu | Syötteessä on vasta yksi ottelu | Korjaantuu itsestään |
| Sivu näyttää vanhalta | Selaimen välimuisti | Kova päivitys **⌘ + ⇧ + R** |
| Ottelulinkki avaa tulospalvelun, mutta ottelua ei näy | Tulospalvelu on muuttanut osoitteitaan | Ks. alla |

Ajon loki: **Actions** → ylin ajo → **paivita** → *Hae ottelut ja rakenna sivu*.

### Ottelulinkit eivät toimi

Tulospalvelu ei anna virheilmoitusta rikkinäisestä linkistä: sivu latautuu, mutta ottelu
jää näkymättä. Näin tapahtui lokakuussa 2026, kun liitto uudisti palvelunsa.

1. Avaa jokin ottelu tulospalvelussa itse (joukkueen sivulta otteluohjelmasta).
2. Kopioi selaimen osoiteriviltä toimiva osoite, esimerkiksi
   `https://tulospalvelu.basket.fi/match/1006764/preview`.
3. Korvaa ottelunumero merkinnällä `{id}` ja liitä tulos `joukkueet.json`-tiedostoon:
   tuleva ottelu kohtaan `ottelun_osoite_tuleva`, pelattu kohtaan `ottelun_osoite_pelattu`.

Kaikki sivun ja kalenterien linkit korjautuvat seuraavassa ajossa, myös vanhoissa
otteluissa. `tulokset.txt`-tiedostoon käsin kirjoitettuihin linkkeihin muutos ei koske.

---

## Tekninen tausta

- `hae.js` lukee kunkin joukkueen julkisen kalenterisyötteen, yhdistää ne arkistoon ja käsin
  ylläpidettyihin tiedostoihin, ja kirjoittaa kansioon `docs` valmiin `index.html`-sivun,
  kalenterit `pelit.ics` ja `pelit-<nimi>.ics`, arkiston `historia.json` sekä koneluettavan
  `ottelut.json`.
- Kellonajat luetaan UTC-aikana ja muunnetaan Suomen aikaan, joten kesä- ja talviaika menevät
  oikein automaattisesti.
- Kumpi joukkue on "meidän", päätellään siitä mikä nimi toistuu syötteen jokaisessa ottelussa.
- Jos kaksi pojista pelaa toisiaan vastaan, kalenteriin tulee yksi tapahtuma, jonka otsikossa
  ovat molemmat nimet. Sivulla ottelu näkyy kahtena korttina, jotta se löytyy kummankin
  suodattimella.
- Skriptillä ei ole ulkoisia riippuvuuksia.
- Syötteitä haetaan vain GitHubin palvelimelta, ei kävijöiden selaimista, joten sivun
  kävijämäärä ei kuormita tulospalvelua lainkaan.
- `node hae.js --probe` tulostaa yhden tapahtuman raakana, jos jokin kenttä näyttää väärältä.

---

## Asennus alusta

Tarvitaan vain jos projekti pitää joskus pystyttää uudelleen.

1. **Projekti:** github.com → **+** → *New repository* → nimi `studebros`, **Public**.
2. **Tiedostot:** *Add file* → *Upload files* → raahaa `hae.js`, `teemat.js`,
   `joukkueet.json`, `lisapelit.txt`, `poissa.txt`, `tulokset.txt`, `OHJEET.md` ja kansio
   `docs`. Ajastustiedosto on tehtävä käsin, koska pisteellä alkavat kansiot ovat piilossa:
   *Add file* → *Create new file* → nimeksi `.github/workflows/paivita.yml` → liitä sisältö.
3. **Ensimmäinen ajo:** **Actions** → *Päivitä ottelut* → **Run workflow**. Tarkista lokista,
   että jokaiselta joukkueelta löytyi otteluita.
4. **Julkaisu:** **Settings** → **Pages** → *Source* → **GitHub Actions**. Robotin työnkulku
   rakentaa sivun ja julkaisee kansion `docs` itse.
5. **Oma osoite:** DNS-asetukset ovat Domainhotellissa, eivät Squarespacessa. Lisää
   **vain uusi rivi** — älä koske nimipalvelimiin, ne ohjaavat stude.fi:n Squarespaceen:
   tyyppi `CNAME`, nimi `basket`, arvo `jiistude.github.io`. Sen jälkeen GitHubissa
   **Settings** → **Pages** → *Custom domain* → `basket.stude.fi` → **Save**, ja kun varmenne
   on valmis, rastita **Enforce HTTPS**.
