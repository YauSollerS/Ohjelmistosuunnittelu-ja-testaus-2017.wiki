## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)


### Suorituskyky? (Performance)


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ009 | Ei lagaa (vasteaika 1 ms) | Suorituskyky | Host | 
| REQ0010 | Tulosta arviointi 5 sekunissa | Suorituskyky | Host | 
| REQ0011 | Ei crashaa | Suorituskyky | Host | 

### Luotettavuus?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ0012 | Lasekee keskiarvo 2desimaalin tarkkuudella | Luotettavuus | Palvelutarjoaja | 
| REQ0013 | Antaa todenmukaisen palauteen | Luotettavuus | Palvelutarjoaja | 
| REQ0014 | Jos palvelu kaatuu, tiedot ei katoa | Luotettavuus | Palvelutarjoaja | 


### Tietoturva?



| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ015 | Ulkpuoliset ei saa toisten arvionteja käsiin | Tietoturva | Host | 
| REQ016 | Ulkopuoliset ei saa toisten henk.koht. tietoja käsiin | Tietoturva | Host | 
| REQ017 | Tietoja ei tallenneta julkisesti | Tietoturva | Host | 
| REQ018 | Palvelulle jokin "virustorjunta" ettei vakoiluohjelmilla tms. saada toisten tietoja käsiin | Tietoturva | Host | 
| REQ019 | Palvelun tulee saada joltain palvelulta "tietoturvallisesti luotettavan" -palvelun titteli | Tietoturva | Host | 
| REQ020 | Palvelusta ei tule viruksia | Tietoturva | Host | 
| REQ021 | Väärin salasana saa vain 3 kertaa 5 min sisään | Tietoturva | Host | 
 

### Käytettävyys


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ021 | Visuaalisesti luotettavan sivun näköinen | Käytettävyys | Palvelutarjoaja | 
| REQ022 | Mahdollisiman yksin kertainen | Käytettävyys | Palvelutarjoaja | 
| REQ023 | Palvelulle käyttöohjeet, joista mummokin osaisi käyttää palvelua | Käytettävyys | Palvelutarjoaja | 
| REQ024 | Ei palvelua peittäviä mainoksia sivulle/palvelulle | Käytettävyys | Palvelutarjoaja | 
| REQ025 | Ilmainen? | Käytettävyys | Palvelutarjoaja | 