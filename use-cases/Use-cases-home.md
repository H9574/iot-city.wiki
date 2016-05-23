![](http://student.labranet.jamk.fi/~H9142/cf2016/IoTinity_logos/IoTitude_logo_subtitle.png "Logo of the IoTitude")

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

# Resident Use Case(s)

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
