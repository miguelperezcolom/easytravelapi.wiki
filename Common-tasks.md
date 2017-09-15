# Overview

Here we find some general methods that do not fit the other services.

This is the use case diagram for the common tasks:

![sequence diagram for the common tasks](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase005.png)




## Get world map

The method `/common/getportfolio`returns our geographical structure.

It is structured as `country --> state --> city --> resources`, though it is not literal. It is just a 3 level hierarchy.

Resources can be hotels, transfer points, car rental offices, ....


## Cancel a booking

The method `/common/cancelbooking` is used to cancel a booking


## Get bookings

The method `/common/getbookings`is used to get a list of bookings.




***



> añadir ejemplos de mensajes
