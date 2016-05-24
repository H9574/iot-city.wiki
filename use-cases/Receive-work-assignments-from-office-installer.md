# Receive work assignments from office installer

As a field installer I need to be able to receive work assignments from the office installer.

## Diagram

![](https://www.lucidchart.com/publicSegments/view/dd378ebd-7792-4921-a40d-9197adb4f823/image.png)

Actor: field installer

## Author Ruben Laube-Pohto

* 23.5.2016 / V 0.1  
* Process: Meter installation		

## Preinformation

* There are open work assignments.
* Field installer has the mobile application installed, and is logged in.      

## Use case description

* Field installer logs in to Instapp.
* Field installer opens a list of tasks.

## Exceptions

| Code | Name | What to do |
| :---: | :---: | :---: |
| Ex1 | Service is down | Call the office installer |

## End result

Field installer has succesfully received the open work assignments.

## Use frequency

Whenever new meters need to be added.
