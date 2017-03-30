# Hack palvelu

### Testitapaus ID  : TCID1235

  * Testitapauksen suunnittelija: Baikou Yauheni
  * Testitapauksen hyväksyjä:Baikou Yauheni
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Baikou Yauheni - testitapaus luotu

### Testitapauksen kuvaus

Yrittää kirjautu sisään oikean sähkopostin mukaan, mutta käytämällä väärin salasana.

### Lähde testille

* Ominaisuus: [Kirjautuminen](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/Ominaisuus-B)
* Vaatimus: REQ021 Väärin salasana saa vain 3 kertaa 5 min sisään


### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Syötä oikea LOGIN 
 2. Syötä värin salasana
 3. Paina painikellä "Kirjaudu" 
 4. Toistaa askeleet 1-3 kolme kertaa
 5. Tarkista, että kirjautuminen epäonnistui ja käyttäjällä kirjautuminen lukittu parin tunnin aikana, HOST saa spostiin ilmoitus 
 
 

### Testin lopputilanne (End-State)

Kirjautuminen epäonnistui, HOST sai spostiin ilmoitus 

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kirjautuminen epäonnistui, HOST sai spostiin ilmoitus 
* FAIL: Käyttäjä onnistui kirjautumaan
