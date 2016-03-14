## Pet Capsulen vaatimusmäärittely

Versio 0.1.0.1

### Materiaalin luokittelu

Tämä dokumentti on julkinen.

### Oikeudet

Tämän dokumentin omistaa Oyj PetCapsule AB.

## Tärkeimmät asiakaspolut 

###Käyttöönotto
![](https://www.lucidchart.com/publicSegments/view/c1f5bc22-4b61-42fc-ab1a-d69da7d1d437/image.png)

###Videopuheluyhteyden otto
![](http://i.imgur.com/BKbIlbc.png)

###Pet Capsulen kontrollointi
![](https://www.lucidchart.com/publicSegments/view/21b967ba-96d4-44d0-87ee-d3a5629067e5/image.png)

## Tärkeimmät piirteet/ominaisuudet (Features)

### Verkkosivut

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-01)
  * Palvelulla on oltava verkkosivut avoimessa verkossa.
  * Verkkosivujen pitää olla luettavia, markkinoida tuotetta tehokkaasti, ja ohjata käyttäjä jonnekin mistä sen voi ostaa.
  * Verkkosivuilla pitää pystyä myös rekisteröidä tuote.

### Näyttöpääte

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-02)
  * PetCapsulella on näyttöpääte ja näppäimistö jolla sen voi yhdistää verkkoon
  * Näyttö voi olla täysin tekstipohjainen

### Verkkoyhteys

[Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-03)
  * Kuvaus
  * Ominaisuuteen liittyvät vaatimukset ?
  * UI-Näkymä ?
  * Prototyyppi näkymä?
  * Testauksessa huomioitavaa

### Videopuheluyhteys

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-04)
  * PetCapsuleen on saatava videopuheluyhteys
  * Puhelu on voitava katkaista milloin tahansa 
  * Sovelluksen käyttämä mikrofoni on oltava valittavissa; 
  * UI:n elementtien koko on muokattavissa
  * Testattaessa käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa
  * Testattaessa puheluun liittyvät mahdollistet rajoitteet ja riskit on pyrittävä huomaamaan mahdollisimman aikaisin

### PetCapsulen asukin etäkutsuminen

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-05)
  * PetCapsulen asukkia voidaan kutsua Capsuleen
  * Käyttäjä näkee ruudulla jatkuvasti "Kutsu asukkia"-painikkeen
  * Kutsumiseen myös käytettävissä oleva näppäinyhdistelmä ei saa olla ristiriidassa käyttöjärjestelmän näppäinyhdistelmien kanssa
  * Testattaessa käyttäjäpalaute on huomioitava mahdollisimman aikaisessa vaiheessa, varsinkin käyttöliittymän suhteen

### Etäruokinta

  * [Linkki ominaisuuskuvaukseen](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/FT-06)
  * PetCapsulen asukkia voidaan etäruokkia
  * Ruokintalaitetta on voitava käyttää PetCapsule-sovelluksesta
  * Annetun ruoan määrä on oltava säädeltävissä
  * Annetun ruoan määrä on voitava tallentaa
  * Etäruokinta-ominaisuuden on oltava helposti loydettävissä
  * Etäruokinta-ominaisuuden on oltava helppokäyttöinen
  * Testattaessa käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa, varsinkin käyttöliittymän osalta

## Käyttötapaukset

### Pet Capsulen käyttöönotto

![](https://www.lucidchart.com/publicSegments/view/7c0ead61-b315-4338-91ed-f8d0790b9ad4/image.png)

[Selitys.](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UseCase1)

![](https://www.lucidchart.com/publicSegments/view/341352ca-ae33-4fe4-90c4-689864808583/image.png)

[Selitys](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UseCase2)

#### Poikkeukset

![](https://www.lucidchart.com/publicSegments/view/ec888495-2aab-415e-97eb-477073d5331a/image.png)

[Selitys.](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UseCaseVirhe)

###Puhelu
![](https://www.lucidchart.com/publicSegments/view/35f461c3-9971-4224-b682-5e4ae6c05914/image.png)  
[1. tapaus: Puhelu onnistuu](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-05)   
[2. tapaus: Puhelu katkeaa](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-06)    
[3. tapaus: Puheluyhteyttä ei saada](https://github.com/Hurttaj/Ohjelmistosuunnittelu/wiki/UC-04)  