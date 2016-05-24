# Get general overview

As an official I want to be able to send assignment for install and repair in order to update and maintain the system.

## Diagram

![](https://www.lucidchart.com/publicSegments/view/e5d84921-14fd-4136-b3bc-ba6af0b96ded/image.png)

Actor: official

## Author Ruben Laube-Pohto

* 24.5.2016 / V 0.1
* Process: -

## Preinformation

* Official has the means of contacting service administrator with email or phone.

## Use case description

* Official asks the service administrator to issue a new assignments for installers.
* Service administrator gives the assignment to office installer.
* Office installer makes the required setup and assigns field installer on the task.
* Field installer executes the assignment and informs office installer.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Contact Service administrator |
| Ex2 | New device can't be installed | Inform everyone of the situation |

## End result

Official has made a successful task assignment and is able to receive new information.
