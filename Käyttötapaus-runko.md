Installer/Office
Installer/Field

As an user I want to be able to do ___ in order to ___  
1. As an official I want to be able to get the general overview in order to make informed decisions.  
2. As an official I want to be able to get quickly information on critical failures in order to make informed  decisions.  
3. As an official I want to be able to send assignment for install and repair in order to update and maintain the system.  
4. As an installer1 (office, Jarno Purnu) I want to be able to receive work assignments in order to pass tasks to installer2.  
5. As an installer1 (office, Jarno Purnu) I want to be able to update and configure measurement meters remotely in order to maintain meters.  
6. As an installer1 (office, Jarno Purnu) I want to be able to get the detailed overview in order to manage the system.  
7. As an installer2 (field, Matias Moilanen) I want to be able to receive work assignments from installer1 in order to know what and where to install.  
8. As an installer2 (field, Matias Moilanen) I want to be able to enable the meter after installation in order to enable reading.  
9. As an installer2 (field, Matias Moilanen) I want to be able to verify that the installation is made on the right spot with the right meter/device in order to enable reading.  
10. As a service administrator I want to be able to get the detailed overview in order to manage the system.  
11. As a service administrator I want to be able to make service requests / tickets in order to pass tasks to office installer.  
12. As a service administrator I want to be able to distribute information to users in order to satisfy customers.  
13. As a resident I want to be able to overview the sewer network in order to satisfy my curiosity and/or basic needs.  
14. As an environment official I want to be able to get raw data through an API in order to get minute details of the system.  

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

  * 1	Esim. Käsittelijä syöttää ja tallentaa asiakkaan uudet osoitetiedot järjestelmään.
  * 2	Esim. Järjestelmä tarkistaa osoitetietojen oikeellisuuden (muodollinen tarkistus).
  * 3	Esim.Järjestelmä hakee yleisrekisterijärjestelmästä (esim VTJ) asiakkaan osoitetiedot. Järjestelmä vertailee osoitetietoja.
(P1)
  * 4	Esim. Järjestelmä tallentaa hyväksytyt osoitetiedot kantaan ja ilmoittaa käyttäjälle tietojen tallennuksen onnistumisesta.
  * 5	

### Poikkeukset
 
   * P1	

Esim. P1 Järjestelmä ilmoittaa käyttäjälle, että tiedoissa on eroja. Järjestelmä näyttää käyttäjän syöttämät ja yleisrekisterijärjestelmästä saadut tiedot rinnakkain käsittelijän ruudulla.
HUOM! Poikkeukset numeroidaan ja kukin sijoitetaan omaan ”lokeroon” ”, jotta niihin voidaan viitata tekstikuvauksesta.(Esim. P1) 
Poikkeukseen kirjoitetaan vain poikkeus, ei tilannetta/käsittelysääntöä, joka johtaa poikkeukseen, ne on kirjoitettu tekstikuvaukseen tai tarvittaessa käsittelysääntöön. 

Oletusarvoisesti käyttötapauksen suoritus keskeytyy poikkeukseen. Jos ei, siitä on mainittava.

  * P2	
	
### Lopputulos	

Kuvataan mikä on käyttötapauksen lopputulos. Esim. Asiakkaan tietoja on päivitetty. Tiedot on tallennettu tietokantaan. Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.
Muut vaatimukset v1	Kuvataan mitä muita vaatimuksia käyttötapaukselle asetetaan toiminnallisten vaatimusten lisäksi.
Esim. Asiakastietojen haku perustietorekisteristä ei saa kestää yli 25sek.
v2	
v3	

### Käyttötiheys	Kuvataan, kuinka usein käyttötapausta suoritetaan..

Esim. Muutoksia tehdään n.100/päivässä

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.



# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!
