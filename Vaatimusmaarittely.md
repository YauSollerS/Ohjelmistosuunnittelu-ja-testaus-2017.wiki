# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina]()
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku]()
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset]()
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus

JAMK tarvitsee sähköisen palvelu, jotta helpotta opinnäytetöiden arviointiprosessi.

### Palvelukuvaus

Palvelun tarkoitus olisi antaa mahdollisuus helposti arvioida opinnäytetöitä. Palveluun pitää voida lähettää tiedostoja, arvioida opinnäytetöitä ja ohjaajien pitää pystyä tarkastelemaan arviointeja.

### Vaatimusmäärittelytyön tilaaja

Karo Saharinen

### Vaatimusmäärittelyn toimittaja

Yauheni Baikou, Opiskelikja

## Asiakastarina

Pekka Opeskelija on opiskelija JAMKissa. Hän on neljännen vuoden opiskelija ja opinnäytetyö on valmistumassa. Pekkalla ei ole harmainta hajua miten hänen opinnäytetyö tullaan arvioimaan ja arviointoi pdf tiedostoa on vaikea hänen ymmärtää. Onneksi karon helpolla arviointi ohjelmalla hän pystyi arvioimaan oman työnsä ja huomasi puutteita omassa työssään, joita ryhtyi tämän jälkeen kunnostamaan. Nyt Pekka on tyytyväinen opinnäytetyöhönsä ja valmiina saamaan virallisen arvioinnin työstään kyseisellä arviointi ohjelmalla, johon ei kulu paljoa aikaa. 


## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

### Tilaajat
Tilaajat ovat opiskelijoita ja opettajia jotka käyttävät Karon luomaa palvelua. Opettaja arvioi ohjelmalla opinnäytetyöt ja oppilaat saavat palautetta. Oppilaat tekevät itsearviointia ohjelmalla.


### Koulutusvastaava

Koulutusvastaava hyväksyy opinnäytetyön aiheen ja on oleellinen, mutta pieni osa palvelun luomis prosessia.

### Ohjaajat

Ohjaajat valvoo opinnäytetyön tekoa, tarkastaa sen ennen arvioiden antoa, ja sitten arvioi opinnäytetyö.

### Vertainen

Vertainen arvio karon ohjelman ja antaa hänelle tästä arvosanan.

### Palvelunkehittäjä (Karo)

Hän on palvelun luoja, joka ottaa palautetta vastaan ja tekee ohjelmaa oikeaan suuntaan.

### Sidosryhmä 1 - Tilajat

* Tilaja 1 - Pekka Opeskelija - 23 vuotias, tietokonen intoilija - helppo opiskelija.
* Tilaja 2 - Jukko Puukkonen - 27 vuotias, laiska mies - vaikea opiskelija.

### Sidosryhmä 2 - Oppilaitoksen henkilökunta

* Ohjaaja 1 - Liisa Ruokanen - 45 vuotias, ylpeä opettaja JAMKissa
* Ohjaaja 2 - Mikko Sankari - 32 vuotias, nuori innokas opettaja JAMKissa


## Sidosryhmäkuva (Stakeholder map)



![](https://i.imgur.com/gyaRZTy.png)

## Asiakaspolku (Customer Journey)


![](https://i.imgur.com/LFQ8tOD.png)





## Yleiset käyttötapaukset (General Use Cases)

**Käyttötapaus 1, Opinnäytetyön version 0,99 palautus**
![](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/blob/master/Usecase2.jpg?raw=true)

[Käyttötapaus 1 kuvaus](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/K%C3%A4ytt%C3%B6tapaus-1)

**Käyttötapaus 2, Opinnäytetyön lähettäminen arvioimaan**
![](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/blob/master/Usecase3.jpg?raw=true)
[Käyttötapaus 2 kuvaus](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/K%C3%A4ytt%C3%B6tapaus-2)




## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | sign in mahdollisuus | Mikä osa-alue | Kaikki käyttäjät | 
| REQ002 | login mahdollisuus | Mikä osa-alue | Kaikki käyttäjät | 
| REQ003 | käyttö ilman login | Mikä osa-alue | Kaikki käyttäjät | 
| REQ004 | palauteen anto mahdollisuus | Mikä osa-alue | Kaikki käyttäjät | 
| REQ005 | jos palvelu crashaa, käyttäjälle aukea ilmoitus josta hän voi ilmoittaa crashista palvelutarjoajalle | Mikä osa-alue | Kaikki käyttäjät | 
| REQ006 | Ruotsin kielinen arviointi mahdollisuus | Mikä osa-alue | Ruotsinkieliset käyttäjät | 
| REQ007 | Isommat click ruudut  (vaikka saman kokoiset kuin punaiset alueet jotka tulevat kun valitaan vaihtoehto) | Mikä osa-alue | Kaikki käyttäjät | 
| REQ008 | print | Mikä osa-alue | Kaikki käyttäjät | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Ei lagaa (vasteaika 1 ms) | Suorituskyky | Host | 
| REQ00x | Tulosta arviointi 5 sekunissa | Suorituskyky | Host | 
| REQ00x | Ei crashaa | Suorituskyky | Host | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Lasekee keskiarvo 2desimaalin tarkkuudella | Luotettavuus | Palvelutarjoaja | 
| REQ00x | Antaa todenmukaisen palauteen | Luotettavuus | Palvelutarjoaja | 
| REQ00x | Jos palvelu kaatuu, tiedot ei katoa | Luotettavuus | Palvelutarjoaja | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Ulkpuoliset ei saa toisten arvionteja käsiin | Tietoturva | Host | 
| REQ00x | Ulkopuoliset ei saa toisten henk.koht. tietoja käsiin | Tietoturva | Host | 
| REQ00x | Tietoja ei tallenneta julkisesti | Tietoturva | Host | 
| REQ00x | Palvelulle jokin "virustorjunta" ettei vakoiluohjelmilla tms. saada toisten tietoja käsiin | Tietoturva | Host | 
| REQ00x | Palvelun tulee saada joltain palvelulta "tietoturvallisesti luotettavan" -palvelun titteli | Tietoturva | Host | 
| REQ00x | Palvelusta ei tule viruksia | Tietoturva | Host | 

### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Visuaalisesti luotettavan sivun näköinen | Käytettävyys | Palvelutarjoaja | 
| REQ00x | Mahdollisiman yksin kertainen | Käytettävyys | Palvelutarjoaja | 
| REQ00x | Palvelulle käyttöohjeet, joista mummokin osaisi käyttää palvelua | Käytettävyys | Palvelutarjoaja | 
| REQ00x | Ei palvelua peittäviä mainoksia sivulle/palvelulle | Käytettävyys | Palvelutarjoaja | 
| REQ00x | Ilmainen? | Käytettävyys | Palvelutarjoaja | 


## Palvelu MockUp-prototyyppi




![](http://i.imgur.com/IRAsS5n.png)
![](http://i.imgur.com/vwGjJ3W.png)
![](http://i.imgur.com/Uci0fHQ.png)
![](http://i.imgur.com/2Zj4nYV.png)


## Tärkeimmät tunnistetut ominaisuudet (Features)


| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

qui dolorem ipsum quia dolor sit amet, consectetur, adipisci velit, sed quia non numquam eius modi tempora 
incidunt ut labore et dolore magnam aliquam quaerat voluptatem. Ut enim ad minima veniam, 
quis nostrum exercitationem ullam corporis suscipit laboriosam, nisi ut aliquid ex ea commodi consequatur?


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 


