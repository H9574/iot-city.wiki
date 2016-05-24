# Receive work assignments from office installer

As an office installer I want to be able to receive work assignments in order to pass tasks to the field installer.

## Diagram
![](https://www.lucidchart.com/publicSegments/view/b2914dcf-b475-4f8e-b2e1-765fc25837ff/image.png)

Actor: office installer

## Author Ruben Laube-Pohto

* 24.5.2016 / V 0.1
* Process: Meter installation

## Preinformation

* There are open work assignments.
* Office installer is at his desk.

## Use case description

* Office installer receives a request for installation or repair of a device.
* Office installer reviews the requirements and decides on action:
  * Office installer passes the assignment to field installer
  * Office installer rejects the request

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Can't connect to field installer | Try again later or contact support |
| Ex2 | Unable to decide on action | Gather more information |

## End result

Office installer has successfully processed the request.
