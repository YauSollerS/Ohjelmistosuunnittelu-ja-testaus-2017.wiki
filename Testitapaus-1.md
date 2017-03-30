# Kirjautuminen palveluun

### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Baikou Yauheni
  * Testitapauksen hyväksyjä:Baikou Yauheni
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Baikou Yauheni - testitapaus luotu

### Testitapauksen kuvaus

Varmistaa kirjautumisen toimivuus.

### Lähde testille

* [Käyttötapaus 1](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/K%C3%A4ytt%C3%B6tapaus-1)
* [Käyttötapaus 2](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/K%C3%A4ytt%C3%B6tapaus-2)
* REQ002 login mahdollisuus, vaatimus
* REQ016 Ulkopuoliset ei saa toisten henk.koht. tietoja käsiin, vatimus. (Eli toisen tunnuksilla ei voi kirjautua palveluun)


### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Syötä  LOGIN 
 2. Syötä  salasana
 3. Paina painikellä "Kirjaudu" 
 4. Tarkista, että kirjautuminen onnistui oikeasti
 
 

### Testin lopputilanne (End-State)

Kirjautuminen jälkeen käyttäjä pääsee oikean sivun

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kirjautuminen onnistui
* FAIL: Käyttäjä ei päässyt kirjautumaan
