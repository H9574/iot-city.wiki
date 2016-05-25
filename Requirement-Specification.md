![IoTitude Logo](http://student.labranet.jamk.fi/~H9142/cf2016/IoTinity_logos/IoTitude_logo.png "IoTitude Logo")


# About the document
This document is a "living"-document, which is updated regularly. The structure can, and will be edited! The goal is to create a document which merges service design and software design together seamlessly.

## IOT CITY Service requirement specification
Document version number 0.2 24.5.2016

### Material classification

Public

### Permission

* Public (Idea: Marko "NarsuMan" Rintamäki 2016)

## Table of Contents

<!-- ToC is not complete -Ruben -->
[Introduction](#introduction)  
[Identified stakeholders and customers to the service/software](#identified-stakeholders-and-customers-to-the-servicesoftware)  
[Stakeholders map from the personas viewpoints](#stakeholders-map-from-the-personas-viewpoints)  
[General Customer Journey](#general-customer-journey)  
[Service Domain areas](#service-domain-areas)  
[Business Model Canvas of the service for the public service client](#business-model-canvas-of-the-service-for-the-public-service-client)  
[Risks](#risks)  
[Requirements](#requirements)  

## Introduction

This document contains all required info for the execution of the IoT Challenge.
IoT Challenge is given to the Challenge Factory 2016 team and is carried out in summer 2016.
You can read more about Challenge Factory [here](https://github.com/JAMK-IT/challenge_factory_2016/wiki).

Goal of this Challenge is to gather interested students and organizations together. By solving problems and building systems we get to know what is happening in the wolrd of IoT services.

###Short product description and customer profile

In short IOTCity service is reference implementation of the system, which is used to collect measurement data from fictional town district. Goal is to collect measurement data from sewer pipes.

Example metrizable parameters include flow rate, waterlevel and different alarm tiers. The industry of the service is chosen arbitrarily by buyer of the project but the project still answers to real world problems.
The goal of the assignment is to introduce students to the problems of the IOT in as many fields as possible.

Implementation of the service is based on compatibility of few already existing software.

Coarse goal is to create reference implementation of the IOT measurement system, which allows gathering of the measurement data from fictional town district and saving it to the database. Intend is to visualize collected data and present it to be used in a control room like enviroment.

IOTCity service is proof of concept for a system that is capable of monitoring sewer network but the goal is to make system so scalable, that it can be used to monitor sewer system of a country.



### Buyer

Buyer to this reference service is Marko "NarsuMan" Rintamäki from JAMK in partership with N4S and Cyber Trust research programs.

Contact information (or link to project plan)
Marko.Rintamaki@jamk.fi
Piippukatu 2, 40100 Jyväskylä Room D555
(ask if Narsu wants his phonenumber here)

### Vendor

JAMK Challenge Factory 2016
Piippukatu 2, 40100 Jyväskylä

  * Kuka on toimittaja, yhteistiedot ?
  * Jos tiedot on projektisuunnitelmassa, niin linkit tänne!

### Timetable

Timetable is directional and will be changed over time.


  * Initial timetable for what will be done and when




| Sprint | Start | End | | |
|:-----:|:-----:|:-----:|:-----:|:-----:|
| Challenge Factory starting point | 16.5.2016 | 17.5.2016 |  | P1 |
| Orientation to the assignment and meeting with stakeholders | 18.5.2016 | |  | P1 |
| Orientation to companies | 23.5.2016 |  |  | P1 |
| Demos  | x.6.2016 |  | P1 |
| Finish  | 29.7.2016 |  | P1 |


## Identified stakeholders and customers to the service/software



### Stakeholders

Tässä kappaleessa kuvataan kuka on kiinnostunut CityIOT-palvelusta tai haluaa olla vaikuttamassa sen kehittämiseen?



### Identified stakeholders

* JAMK software-, network-, media- ja cybertechnology sectors
* Digia
* Digile N4S research program
* Digile Cyber Trust research program
* Tekes
* Challenge Factory 2016-group
* Other companies from this field

### Personas related to service

Identified personas, which are created to help develop service

  * [Resident 1](persoonakuvaukset)
  * [Technician 1](persoonakuvaukset)
  * [Technician 2](persoonakuvaukset)
  * [Enviroment inspector](persoonakuvaukset)
  * [Official 1](persoonakuvaukset)
  * [Supervisor 1](persoonakuvaukset)
  * [Activist 1 ](persoonakuvaukset)
  * [Tester 1](persoonakuvaukset)

Muut  
  * [IOTCity service provider/developer](iot-city-palvelun-toimittaja)
  * [IOTCity service network operator](verkkopalvelujen-operaattori)
  * [IOTCity-service cloud infrastructure vendoe](pilvi-infran-toimittaja)
  * [Measuring device - HW ?](alijärjestelmä-mittalaite)

## Stakeholders map from the personas viewpoints

![](https://www.lucidchart.com/publicSegments/view/07c5df59-2837-4014-b5f4-ffa5642505fb/image.png)



## General Customer Journey

Technician 1 installs measuring device to sewer pipe. It collects following parameters:

* Flow rate liter/hour
* Waterlevel (0-100%)
* Diameter of the sewer pipe (5-150cm)
* Location

More coming!

Käydään läpi asiakaspolku, jossa käytetään nimettyjä sidosryhmien edustajia

  *  Kuva seurantapalvelun toiminnasta


## Service Domain areas

IOTCity Service is consists of service itself and its sub systems.
Subsystems (19.5.2016 ) are:

* Overflow oy (produces SDN based network solution)
* Kumos oy (produces computing and machine resources to run the service)
* IOTCity service


IOTCity-palvelu perustuu itse palveluun ja sen alijärjestelmiin (Sub System).
Alijärjestelmät ovat (19.5.2016 )seuraavat:

* verkkoratkaisut (Tuottaa SDN-pohjaisen luentaverkon ja muun projektityöskentelyn)
* pilvi-infra (Tuottaa laskenta/koneresurssit palvelun pyörittämiseen)
* IOTCity palvelu

Palvelun tuottamiseen tarvittavat "järjestelmätoimittajat" ovat sijoitettuna loogisesti seuraaviin tilohin:

![](https://www.lucidchart.com/publicSegments/view/c219ba2a-5c61-406d-881c-44ed55a01878/image.png)

## Business Model Canvas of the service for the public service client

![](http://labranet.jamk.fi/~H9142/cf2016/Business%20Model%20Canvas%20-%20Public%20service%20client%20-%20New%20Page.png)


## IOTCity-palvelun osa-alueet

| Komponentti | Mikä |
|:--:|:--:|
| BigData-tietokannat | CityIOT-palvelun tietovarasto |
| Visualisointi |  |
| Luenta | |
| SDN-luentaverkko | |
| Mittalaite | |
| Luentapalvelu | |
| Instapp | Asentajan-applikaatio |
| Instapp-database | valtuutuskanta |
| Ajoympäristö | |
| Orkestrointi | |
| IOT City-simulaattori |

![](https://www.lucidchart.com/publicSegments/view/f536f2d4-7456-4aa9-8660-6d43bee1d732/image.png)

## Tärkeimmät asiakaspolut (Customer Journey Maps) valituiden asiakasprofiilien näkökulmasta

* Tarkennetaan kuvausta tehtävän mukaisesti ?
* Mittarin asentaminen
* Mittariluennan valtuuttaminen
* Mittaustiedon kerääminen
* Mittaustiedon analysointi
* Mittaustiedon visualisointi
* Mittarin ohjelmistopäivitys
* Ison mittauksen tekeminen


### Asiakaspolku mittarin asennus [asentaja_1] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?


### Mittaustiedon kerääminen [asiakas_1] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?

### Asiakaspolku tuotten uudelleenasennus [asiakasprofiili_3] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?


## Tärkeimmät osa-järjestelmät/komponentit/ominaisuudet (SubSystems/Components/Features)

* Mittausohjelmiston jakelupalvelu
* Luentajärjestelmä
* SDN-verkko
* Mittalaitteen hyväksyntä luentaan

### Ominaisuus 1 -
### Ominaisuus 2 - mittarointi ohjelmisto (KakkeMeter)
### Ominaisuus 3
### Ominaisuus 4

## [Käyttötapaukset](https://github.com/JAMK-IT/iot-city/wiki/Use-cases-home)

### Tärkeimmät käyttötapaukset kuvana

![](https://www.lucidchart.com/publicSegments/view/36a7d32e-0bdc-4b1c-92d1-ae74466a9064/image.png)

### Käyttötapaus 1

   * [Asentaminen](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 2

   * [Ohjelmiston päivitys mittarissa](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 3

   * [Mittaustiedon luenta](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## Risks

| RISK ID |	DESCRIPTION | CONSEQUENCES | (S)EVERITY | (P)ROBABILITY | WHO'S RESPONSIBLE? | SOLUTION |
|:----|:----|:----|:----|:----|:----|:----|:----|
| RISK01 | A member can't fulfill his/her duties on time | Sprint is delayed | S2 | P2 | - | Finish the previous tasks before the next sprint |
| RISK02 | Group doesn't understand what the client wants | Finished product doesn't match the client's expectations | S2 | P2 | - | Find out what has been understood correctly and start building on that |
| RISK03 | Timeschedule plannings are insufficient | Product is not finished on given delivery date | S3 | P3 | - | Spread the work tasks evenly |
| RISK04 | A group member disappears | The project is delayed | S2 | P3 | - | Keep the rest of the group functional |
| RISK05 | A group member gets ill | The project is delayed | S3 | P2 | - | Try to patch the ill persons contribution |
| RISK06 | Project group can't share work tasks | Some member are overworked while others have nothing to do | S2 | P3 | - | 	Try to include idle members to active tasks |
| RISK07 | Customer don't have time to meet | Problems to understand client | S2 | P3 | - | Try to get a meeting soon as possible |
| RISK08 | Customer disappears | The funding ends | S1 | P3 | - | Actively try to have contact with the customer |
| RISK09 | Workstation breaks | Can't work | S3 | P3 | - | All work should be kept backed up on the cloud |
| RISK10 | Chosen technologies don't work together | System architecture compromised | S2 | P2 | - | Find alternative ways to provide functionality |
| RISK11 | Members can't access the physical workspace |  Members are unable to work | S2 | P3 | - | Members should get keys to access the workspace |
| RISK12 | Assigned members are unable to understand their task | Members don't know what to do | S3 | P2 | - | Members should seek help from others and spend time learning the subject |
| RISK13 | Team member decides to leave on a vacation | A member is not available for work | S3 | P2 | - | Members should inform others as early as possible so they can adjust |
<!-- template: | RISK00 |  |  |  |  |  |  | -->

| CODE | DESCRIPTION |
|:----:|:----:|
| S1 | Serious trouble! |
| S2 | Project getting delayed |
| S3 | Little bit effect, able to handle |
| S666 | Comparable to catastrophic implosion of the very fabric of the world that renders the work of the team irrelevant |
| P1 | Very likely to happen |
| P2 | 50 / 60 |
| P3 | Not very likely |

## Requirements


### Functional requirements

* Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Requirement ID | Description | Type | Field | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Mobile application has to work on Android 4.x and newer. | Technical | Mobile application |  | P1 |
|YVA0002| Service web page has to work on most new web browsers. | Technical | Web page |  | P1 |
|YVA0003| Service web page has to have an option to show information on critical failures. | Implementation | Web page |  | P2 |
|YVA0004| Administrator view of the service web page has to have a function to reboot a device. | Implementation | Web page |  |  |
|YVA0005| Administrator view of the service web page has to have a function to send service requests to installer. | Implementation | Web page |  |  |
|YVA0006| Installer view of the service web page has to have a function to add a new device to map. |  | Web page |  |  |
|YVA0007| Installer view of the service web page has to have a function to remotely push updates to devices. |  | Web page |  |  |
|YVA0008| Installer view of the service web page has to have a function to remotely configure devices. |  | Web page |  |  |
|YVA0009| Installer mobile application has to have a function to enable installed device for reading. |  | Mobile application |  |  |
|YVA0010| The service has to have a public API and API documentation. |  |  |  |  |
|YVA0011| Installer view of the service web page has to have a function to enable or disable the reading of a device. |  | Web page |  |  |
|YVA0012| Administrator and installer views of the service web page has to have an option to list all the devices. | Implementation | Web page |  |  |
|YVA0013| Service web page has to have a function to search nearest measurement meters by address. | Implementation | Web page |  | P3 |
|YVA0014| Installer view of the service web page has to have a function to send work assignments. |  | Web page |  |  |
|YVA0014| The mobile application has to able to receive and show work assignments. |  | Mobile application |  |  |


### Non-functional requirements

| Requirement ID | Description | Type | Field | Responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| The service has to be able to scale up to 1000 measurement menters. | Scalability |  |  | P1 |
|VAL0202| Availability of the service has to be 99.1 % | Stability |  |  | P5 |
|VAL0203| User information has to be encrypted. | Security |  |   | P3 |
|VAL0204|  |  |  |  |  |


* Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali



## IOTCity-järjestelmän karkea arkkitehtuuri:

![](https://www.lucidchart.com/publicSegments/view/5b1efd00-84c3-4f33-8136-f0fd0be19dcd/image.png)


  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua.
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia



   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Luokkaehdokkaat (Class proposal)

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Luokkamalli (Class Diagram)

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Toiminta kuvaus (Sequence Diagram)

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Sijoittelunäkymä (Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Riskiperustainen esi-testaussuunnitelma

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


##  Julkaisusuunnitelma ja priorisointi

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019
  *     


### Priorisointi


  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Standardit ja lähteet

  * ISTQB
  * IPMA
  * etc..



# Lähteet

# Lähteitä
