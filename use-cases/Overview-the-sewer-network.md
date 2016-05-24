## Get basic data about the sewage network

As a resident I want to be able to overview the sewer network in order to satisfy my curiosity and/or basic needs.

## Diagram

![](https://upload.wikimedia.org/wikipedia/commons/thumb/9/9d/Edit_an_article.svg/261px-Edit_an_article.svg.png)

Alkuperäinen lähde: wikipedia.org

## Laatija	Kirjataan laatijan nimi.

  * Päiväys / Versio	Kirjataan laatimispäivä ja versio.
  * Prosessi	Kuvataan mihin prosessiin käyttötapaus kuuluu.
  * Esim. Asiakastietojen käsittelyprosessi.

## Preinformation

* Resident wants to get information about the sewage system.  
* System has installed meters.  
* The resident has a computer and access to the internet.  

## Use case description

* Resident navigates to the Iot-city website.
* Resident searches for the desired area by ex. postal code or address
* Resident sees :+1: :-1:

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Notify admin |
| Ex2 | Meter is broken | Notify admin |
| Ex3 | User encounters a bug | Notify admin |
	
## End result

Resident get the information he/she was looking for.

## Use frequency

Calls from an ip restricted to 10 req / 15 min.