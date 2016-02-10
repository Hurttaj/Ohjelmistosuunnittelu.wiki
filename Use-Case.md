


Käyttötapauskuvaus-pohja

# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. 

http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173

Kiitokset alkuperäisen tekijöille!


## KÄYTTÖTAPAUKSEN NIMI esim. Asiakastietojen muutos

Yleiskuvaus	Kuvataan lyhyesti mikä on käyttötapauksen tarkoitus/ tehtävä. 
Esim. Käyttäjä lisää, muuttaa tai poistaa tietoja

## Kuva

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Edit_an_article.svg/261px-Edit_an_article.svg.png)

Alkuperäinen lähde: wikipedia.org

###Laatija	Kirjataan laatijan nimi.

  * Päiväys / Versio	Kirjataan laatimispäivä ja versio.
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.
	
### Käyttäjäroolit	Kuvataan käyttötapauksen käyttäjäroolit	Roolin oikeudet

  * rooli 1	esim. käsittelijä	Luku- ja kirjoitusoikeudet
  * rooli 2	esim. toinen järjestelmä	Luku- ja kirjoitusoikeudet
  * rooli 3	esim. pääkäyttäjä	Kaikki oikeudet

### Esitiedot/ehdot	

  * Kuvataan käyttötapauksen esiehdot, kuten esim. mitä järjestelmä tietää, mitä tietoja järjestelmä tarvitsee, mitä pitää olla tehtynä, mitä käyttötapaus olettaa, missä tilassa järjestelmä on, jotta käyttötapaus voidaan suorittaa. 	
  * Esim. Käsittelijä on kirjautunut järjestelmään omilla tunnuksillaan. Käsittelijä on syöttänyt asiakasnumeron järjestelmään. Järjestelmä on hakenut asiakkaan tiedot asiakastietokannasta ja avannut ne käsittelijälle.

### Käyttötapauksen kuvaus

![](https://www.lucidchart.com/publicSegments/view/7c0ead61-b315-4338-91ed-f8d0790b9ad4/image.png)

1. Painaa virtanappia
2. Valitsee langattoman verkon listasta.  
3. Syöttää verkon salasanan.  
4. Käynnistää tietokoneen tai älypuhelimen tai tabletin.  
5. Käyttäjä ottaa yhteyden verkossa olevaan PetCapsuleen.  
5.1a Lukee QR koodin älypuhelimella.  
5.1b Syöttää CD-avaimen koneella ja autentikoi itsensä siten.  
5.2a Avain oikein, yhteys muodostettu.   
5.2b Avain väärin. Ruudulle tulee virheilmoitus ja kenttä tyhjenee. (Poikkeus)

![](https://www.lucidchart.com/publicSegments/view/341352ca-ae33-4fe4-90c4-689864808583/image.png)
1. Kun käyttäjä on saanut yhteyden PetCapsuleen, järjestelmä uudelleenohjaa hänet kirjautumissivulle.
2. Käyttäjä täyttää lomakkeen.  
2.1. Nimet.  
2.2. Salasana PetCapsulelle.  
2.2. Lemmikin nimi ja laji.  
2.3. Osoite.  
2.4. Puhelinnumero.  
2.5. Sähköpostiosoite.  
2.6. Luottokortin numero.  
3.a. Palvelin tallentaa täytetyt tiedot.  
3.b. Pakollinen kenttä puuttuu. Sivu näyttää punaisella puuttuvat kohdat. Palaa kohtaan 2.  

### Poikkeukset

![](https://www.lucidchart.com/publicSegments/view/ec888495-2aab-415e-97eb-477073d5331a/image.png)	

1a. Katsoo laatikon kyljestä PetCapsulen tukipalvelunumeron.  
1b. Hakee PetCapsulen verkkosivulta tukipalvelunumeron.  
2. Käyttäjältä pyydetään sarjanumero ja muutamia yhteystietoja.  
3. Tukipalvelu generoi uuden avaimen ja lähettää sen käyttäjän ilmoittamaan paikkaan (tekstiviesti, sähköposti).  
4. Aktivoi laitteen uudella avaimella (UseCase2, kohta 5).  

	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.

##Puhelu

1. Miten palveluun kirjaudutaan puhelua varten
2. Miten puhelu muodostetaan
3. Mitä tehdään jos puhelussa on virhe

### 1. Miten palveluun kirjaudutaan puhelua varten
![](https://www.lucidchart.com/publicSegments/view/757b5a33-306b-4c27-adc4-143b2d1ac68a/image.png)

0.Palvelu on jo otettu käyttöön

1. Käyttäjä avaa palvelun

1a. Palvelu ei ole käytettävissä, näytetään virheilmoitus (poikkeus)

2. Käyttäjä syöttää tunnukset

2.1. Palvelu tarkistee, ovatko tunnukset oikeat

2.2a. Tunnukset ovat oikeat, ja palveluun kirjaudutaan

2.2b. Tunnukset ovat väärät, palveluun ei kirjauduta ja näytetään virheilmoitus (poikkeus)

2.2c. Kirjautuminen ei onnistu, näytetään virheilmoitus

### 2. Miten puhelu muodostetaan
![](https://www.lucidchart.com/publicSegments/view/86647c74-af5d-4422-9aa8-c4833bd662d1/image.png)
0.Palvelu on jo otettu käyttöön

1. Puhelun kohde valitaan

1.1. Tarkistetaan, onko käyttäjällä oikeus puheluun kohteen kanssa

1.2a. Käyttäjällä on oikeus puheluun

1.2b. Käyttäjällä ei ole oikeutta puheluun, yhteyttä ei muodosteta, näytetään virheilmoitus, ja istunto lopetetaan (poikkeus)

2. Puhelu aloitetaan

3. Capsulen asukin kanssa keskustellaan

4. Käyttäjä lopettaa puhelun

####Poikkeus:
1-3: Jos yhteydessä on häiriö, näytetään virheilmoitus ja lopetetaan istunto

### 3. Mitä tehdään jos puhelussa on virhe
![](https://www.lucidchart.com/publicSegments/view/e4d74bcd-743f-4f15-9b46-e13c65286c21/image.png)

0.Puhelussa on tapahtunut virhe

1. Käyttäjä ottaa yhteyttä tukeen

2. Tuki pyytää käyttäjältä tietoja viasta, kuten virhekoodin

3a. Tuki auttaa käyttäjää korjaamaan ongelman itse

3b. Tuki korjaa ongelman

3c. Tuki lähettää huoltomiehen korjaamaan ongelman