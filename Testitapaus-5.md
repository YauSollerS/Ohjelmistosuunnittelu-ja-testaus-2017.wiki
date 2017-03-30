# Opinnäytetyön lähettäminen arvioimaan

### Testitapaus ID  : TCID1237

  * Testitapauksen suunnittelija: Baikou Yauheni
  * Testitapauksen hyväksyjä:Baikou Yauheni
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Baikou Yauheni - testitapaus luotu

### Testitapauksen kuvaus

Yrittää lähettää opinnäytetyö arvioimaan.

### Lähde testille

* Vaatimus: REQ009 ilmoitus lähettäminen
* Vaatimus: REQ015 Ulkpuoliset ei saa toisten arvionteja käsiin

### Alkutilanne (Pre-state):

* Käyttäjän täytyy olla kirjautuneena palveluun koulutusvastaavaksi

### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Testaaja kirjautuu järjestelmään koulutusvastaavaksi
 2. Hyväksyy opinnäytetyö
 3. Tarkistaa että kaikille arvioitsijaosapuolille tulee ilmoitukset, että opinnäytetyö on valmis arvioitavaksi

 

### Testin lopputilanne (End-State)

Ilmoitukset tulevat kaikille arvioitsijaosapuolille.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Opinnäytetyö on hyväksytty, ilmoitukset tulevat
* FAIL: Opinnäytetyö ei ole hyväksytty, ilmoitukset eivät tule
