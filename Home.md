## Pet Capsulen vaatimusmäärittely

Versio 0.2.0.0

### Materiaalin luokittelu

Tämä dokumentti on julkinen.

### Oikeudet

Tämän dokumentin omistaa Oyj Pet Capsule AB.

## Sisältö

1. [Johdatus](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki#johdatus)  
2. [Asiakaspolut](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki#t%C3%A4rkeimm%C3%A4t-asiakaspolut)  
3. [Ominaisuudet](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki#t%C3%A4rkeimm%C3%A4t-piirteetominaisuudet-features)  
4. [Käyttötapaukset](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki#k%C3%A4ytt%C3%B6tapaukset)

## Johdatus

Tämä dokumentti on Pet Capsulen vaatimusmäärittely. Sen tarkoituksena on esittää suunnitelma Pet Capsulen ominaisuuksista, kehitysprosessista, ja kohderyhmistä. Pet Capsule on lemmikinomistajille tarkoitettu laite joka mahdollistaa vuorovaikutuksen lemmikkien kanssa ja lemmikkien valvomisen kaukaa, internetin välityksellä. Pet Capsule on tarkoitettu sekä kotikäyttöön että käyttöön palvelun kanssa sertifioitujen lemmikkihotellien kanssa.

## Sidosryhmät ja asiakkaat

### Sidosryhmäkartta
![](https://camo.githubusercontent.com/f3005420d9aaded834e99eb6286583943854e53c/68747470733a2f2f7777772e6c7563696463686172742e636f6d2f7075626c69635365676d656e74732f766965772f63313137623033362d663936372d343162332d396135352d3138616636383164396532352f696d6167652e706e67)

### Sidosryhmät

* Terrabox Oy, kilpailija
* Kalervi Pokka, osakas
* Pet Hotel Jkl, yritysasiakas
* Turboplastic Oyj, valmistaja

### Asiakasprofiilit
<!-- linkit -->
* Jarno Purnu [(linkki)](Profiili1)  
* Sad Frog [(linkki)](Profiili2)  
* Simo Selin [(linkki)](Profiili3)
* Eliisa Avanto [(linkki)](Profiili4)
* Jamppa K. Ukka [(linkki)](Profiili5)
* Maija Laatikka [(linkki)](Profiili6)

## Palvelun osa-aluejako (Service Domain areas)

Palvelu voidaan jakaa laitteeseen, lemmikkihotellipalveluun, ja verkko/pilvipalveluihin. Itse laite on Pet Capsule, joka on pääasiallinen tuote. Lemmikkihotellipalvelu on pääosin kolmannen osapuolen tarjoama palvelu jonka kanssa tehdään yhteistyötä. Lisäksi palveluun kuuluu verkkosovellukset, sivustot, ja pilvipalvelut joita käytetään Pet Capsulen kanssa.

Onko olemassa erilaisia tuoteversioita eri ympäristöihin, mitä?

Pet Capsulea käytetään internetin välityksellä käyttäen verkkosivuja ja applikaatiota jonka saa älypuhelimelle, tabletille, ja PC:lle. Verkkosivut tukevat IE:tä, Firefoxia, Chromea, Safaria ja Operaa.

ohjelmiston osa-alueita/lohkoja?

  * Verkkosivut
  * Pet Capsulen oma näyttöpääte ja hallintalaite
  * Kirjautuminen
  * Autentikointi
  * Verkkopuheluapplikaatio
  * Laskutus


## Tärkeimmät asiakaspolut 

###Käyttöönotto
![](https://www.lucidchart.com/publicSegments/view/b5abf845-97b7-44ff-86eb-ec0014f20590/image.png)

###Videopuheluyhteyden otto
![](http://i.imgur.com/BKbIlbc.png)

###Pet Capsulen kontrollointi
![](https://www.lucidchart.com/publicSegments/view/b537ef2a-6c28-44dd-9c74-73a0c6b6ee6a/image.png)

## Tärkeimmät piirteet/ominaisuudet (Features)

### FT 01: Verkkosivut

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-01)
  * Palvelulla on oltava verkkosivut avoimessa verkossa.
  * Verkkosivujen pitää olla luettavia, markkinoida tuotetta tehokkaasti, ja ohjata käyttäjä jonnekin mistä sen voi ostaa.
  * Verkkosivuilla pitää pystyä myös rekisteröidä tuote.

### FT 02: Näyttöpääte

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-02)
  * Pet Capsulella on näyttöpääte ja näppäimistö jolla sen voi yhdistää verkkoon
  * Näyttö voi olla täysin tekstipohjainen

### FT 03: Verkkoyhteys

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-03)
  * Kuvaus
  * Ominaisuuteen liittyvät vaatimukset ?
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### FT 04: Videopuheluyhteys

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-04)
  * Pet Capsuleen on saatava videopuheluyhteys
  * Puhelu on voitava katkaista milloin tahansa 
  * Sovelluksen käyttämä mikrofoni on oltava valittavissa; 
  * UI:n elementtien koko on muokattavissa
  * Testattaessa käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
  * Testattaessa puheluun liittyvät mahdollistet rajoitteet ja riskit on pyrittävä huomaamaan mahdollisimman aikaisin

### FT 05: Pet Capsulen asukin etäkutsuminen

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-05)
  * Pet Capsulen asukkia voidaan kutsua Capsuleen
  * Käyttäjä näkee ruudulla jatkuvasti "Kutsu asukkia"-painikkeen
  * Kutsumiseen myös käytettävissä oleva näppäinyhdistelmä ei saa olla ristiriidassa käyttöjärjestelmän näppäinyhdistelmien kanssa
  * Testattaessa käyttäjäpalaute on huomioitava mahdollisimman aikaisessa vaiheessa, varsinkin käyttöliittymän suhteen

### FT 06: Etäruokinta

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-06)
  * Pet Capsulen asukkia voidaan etäruokkia
  * Ruokintalaitetta on voitava käyttää Pet Capsule-sovelluksesta
  * Annetun ruoan määrä on oltava säädeltävissä
  * Annetun ruoan määrä on voitava tallentaa
  * Etäruokinta-ominaisuuden on oltava helposti loydettävissä
  * Etäruokinta-ominaisuuden on oltava helppokäyttöinen
  * Testattaessa käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa, varsinkin käyttöliittymän osalta  

### FT 07: Capsule Monitoring
  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-07)
  * The user must be able to choose or define a period of monitoring report for example: the last hour, January 2016, from 5.1.2016 to 10.1.2016
  * It should be possible to print out the graphs and analysis in PDF format  
  * It should be possible to make a back up from the stored data on the local storage  

### FT 08: Capsule Controlling
  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-08)
  * The Admin user must be able to control the current condition of the capsule
  * The Admin user must be able to set up rules due to watering and feeding the pet
  * The Admin user must be able to set up different aspect of feeding for example: Feeding interval and amount of each time feeding
  * The application must be able to show the temperature in Celsius and Fahrenheit 
  * The application must be able to calculate the level of water in Liter
  * The application must be able to calculate the level of food in Kilogram  
  * It must be possible to do the aspect controlling process with voice command by device microphone
  * The condition controlling process completed only after change confirmation
  * The changing should start in the capsule under 10 seconds  

### FT 09: Capsule Status Alarm
  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-09)
  * The user must be able to set up desired rules
  * The user must be able to add maximum 3 different phone number for phone call and text message alert
  * The application must be able to make temperature rules in Celsius and Fahrenheit
  * IT Service Continuity: The system must be able to reconnect and retrieve data for example in case of disruption and incidents  

## Käyttötapaukset

### Pet Capsulen käyttöönotto

![](https://www.lucidchart.com/publicSegments/view/929c1165-70a4-4768-8d2a-617253b31df4/image.png)

[Pet Capsulen Käyttöönotto](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-01)

[Pet Capsule palveluun rekisteröityminen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-02)

[Käyttöönottovirheen korjaaminen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-03)

###Puhelu
![](https://www.lucidchart.com/publicSegments/view/35f461c3-9971-4224-b682-5e4ae6c05914/image.png)  
[1. tapaus: Puhelu onnistuu](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-05)   
[2. tapaus: Puhelu katkeaa](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-06)    
[3. tapaus: Puheluyhteyttä ei saada](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-04)  

###Pet Capsule Controlling
![Probable Use Cases](https://www.lucidchart.com/publicSegments/view/6d2ec11b-7028-4542-b00c-e663f5fb2ccc/image.png)  
[1. Case: Status Changing](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-07)  
[2. Case: Status Displaying](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-08)