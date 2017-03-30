# Tiedoston lähettäminen

### Testitapaus ID  : TCID1236

  * Testitapauksen suunnittelija: Baikou Yauheni
  * Testitapauksen hyväksyjä:Baikou Yauheni
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Baikou Yauheni - testitapaus luotu

### Testitapauksen kuvaus

Yrittää lähettää tiedosto palveluun

### Lähde testille

* Ominaisuus: [Tiedoston lisääminen](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/Ominaisuus-A)
* Vaatimus: REQ003 tiedosto voi lisätä "drag&drop"-menetelmällä

### Alkutilanne (Pre-state):

* Käyttäjän täytyy olla kirjautuneena opiskelijaksi

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Testaaja valitse sopiva tiedosto painamalla "Lisää opinnäytetyö"
 2. Painaa painikkeen "Lähetä"
 3. Odota kun tiedosto menee palveluun (max 2 min)
 4. Palvelu ilmoittaa, että tiedosto on lähetetty
 
 

### Testin lopputilanne (End-State)

Tiedosto on lähetetty palveluun

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Tiedosto on lähetetty palveluun
* FAIL: Tiedosto  ei ole lähetetty palveluun
