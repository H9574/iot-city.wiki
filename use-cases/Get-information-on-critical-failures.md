# Get information on critical failures

As an official I want to be able to get information on critical failures in order to be able to react quickly.

## Diagram

![](https://www.lucidchart.com/publicSegments/view/1708dae9-4b8c-4b04-99e9-01a97858dafb/image.png)

Actor: official

## Author Ruben Laube-Pohto

* 24.5.2016 / V 0.1
* Process: -

## Preinformation

* Official has an internet connection and a web browser.

## Use case description

* Official navigates to the service web page.
* Official clicks the General overview button.
* Login form opens?
  * Service administrator fills in username and password.
  * Service administrator clicks Login.
* Critical information is available.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Contact Service administrator |

## End result

Official sees information on critical failures.
