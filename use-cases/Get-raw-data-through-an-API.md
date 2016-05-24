# Get detailed overview (Office Installer)

As an environment official I want to be able to get raw data through an API in order to get minute details of the system.

## Diagram
![](https://www.lucidchart.com/publicSegments/view/9a1b2f0f-63bd-43d1-8d27-d58f821f9d28/image.png)

Actor: environment official

## Author Ruben Laube-Pohto

  * 24.5.2016 / V 0.1  
  * Process: -

## Preinformation

* Environment official has ability to make calls to public REST API.

## Use case description

* Environment official makes a call to the API through an external tool.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the service administrator|

## End result

Environment official has access to raw data from the system.
