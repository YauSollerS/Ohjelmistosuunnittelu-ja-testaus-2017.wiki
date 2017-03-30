# Kielen vaihtaminen

### Testitapaus ID  : TCID1237

  * Testitapauksen suunnittelija: Baikou Yauheni
  * Testitapauksen hyväksyjä:Baikou Yauheni
  * Luontipvm : 28.03.2017

### Päivityshistoria

* versio 0.1 - 28.03.2017 - Baikou Yauheni - testitapaus luotu

### Testitapauksen kuvaus

Yrittää vaihtaa kieltä palvelussa.

### Lähde testille

* Ominaisuus: [Kielen vaihto](https://github.com/YauSollerS/Ohjelmistosuunnittelu-ja-testaus-2017/wiki/Ominaisuus-C)
* Vaatimus: REQ006 Ruotsin kielinen arviointi mahdollisuus

### Alkutilanne (Pre-state):

* Käyttäjän täytyy olla kirjautuneena palveluun
### Testiaskeleet (Test Steps)


Askel ja odotettu tulos

 1. Testaaja painaa kielen valinta
 2. Vaihtaa kieli ruotsiksi
 3. Tarkistaa kaikki muut sivut ruotsinkielisessä
 4. Vaihtaa kieli suomeksi
 5. Tarkistaa kaikki muut sivut suomenkielisessä
 
 

### Testin lopputilanne (End-State)

Valittu kieli pysyy samana kaikkilla sivulla

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Kielet vaihtuvat oikein ja pysyy samana kaikkilla sivulla
* FAIL: Kieli ei vaihdu, kieli vaihtuu itseäsi
