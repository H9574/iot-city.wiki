# Get detailed overview (Office Installer)

I want to be able to get the detailed overview in order to manage the system.

## Diagram
![](https://www.lucidchart.com/publicSegments/view/29bebd29-7a49-41cb-bac1-493afc4f21f2/image.png)

Actor: office installer

## Author Ruben Laube-Pohto

  * 24.5.2016 / V 0.1  
  * Process: Service administration

## Preinformation

* Office Installer has admin account for the service web page.
* Office Installer has access to the internet.

## Use case description

* Office Installer navigates to the service web page.
* Office Installer clicks the Detailed overview button.
* Login form opens.
* Office Installer fills in username and password.
* Office Installer clicks Login.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Contact support |

## End result

Office Installer sees a detailed overview of the service.
