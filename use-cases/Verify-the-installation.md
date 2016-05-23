# Verify the installation

As a field installer I want to verify that I'm installing the correct meter in the right place.

## Diagram

![](https://www.lucidchart.com/publicSegments/view/074e88aa-e3cb-43c4-b733-3b0f5fb19878/image.png)

Alkuperäinen lähde: wikipedia.org

## Author Jaakko Pöyhönen

  * 23.5.2016 / V 0.1  
  * Process: Meter installation		

## Preinformation

* Field installer has the mobile application installed, and is logged in.      
* Field installer has received a work assignment from office installer.

## Use case description

* Field installer travels to the installation location.
* Field installer navigates to the Work assignments view on the mobile application.
* Field installer clicks on the work assignment currently in progress.
* Field installer sees his current coordinates and the installation coordinates in the work assignment, and verifies that the coordinates match.
* Field installer sees the meter serial number in the work assignment, and verifies that it matches with the meter he is about to install.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |
	
## End result

Field installer has succesfully verified that he is installing the correct meter in the right place.

## Use frequency

Whenever a new meter is installed.
