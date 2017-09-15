# Overview

The transfer booking process is a 3 steps task.

This is the use case diagram for the hotel booking process:

![sequence diagram for the transfer booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase002.png)

And this is the sequence diagram for the transfer booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001.png)



# Step 1

First you ask for available hotels by calling the ``/transfer/getavailable`` method. This method will return a list of available transfers according to your request (origin and destination, dates and occupation).

For each price you will get a ``key``.

The ``key`` identifies that price (transfer type and vehicle) and you will use it in the following steps.


Once you have chosen a price and got your key you will go to step 2.

# Step 2

In step 2 you will get extra info for that price.

Bu calling the ``/hotel/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.

# Step 3

In order to confirm the booking you will call the ``/transfer/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the hotel.

The ``/transfer/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.

***

> añadir ejemplos de mensajes