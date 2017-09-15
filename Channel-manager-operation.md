# Overview

Here we define some methods for channel manager related tasks.
They are intended to allow channel managers to upload prices, allotment and stop sales.

They also allow channel managers to download their bookings and to confirm services when required.


This is the use case diagram for the channel manager operation:

![sequence diagram for the channel manager operation](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase004.png)

And this is the sequence diagram for the channel manager operation:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence002.png)


# Get granted hotels

Use this method to know which hotels and rooms you are allowed to update and to know its ids.

You will later use this ids to update the inventory.

# Update

Use this method to update prices, allotment and stop sales.

> subir precios, cupos y cierres de ventas
> poner ejemplos

# Download bookings

Use this method to download the bookings.

Please refer to your partner to guess if bookings automatically become confirmed or if you need to use the `confirm` method to accept / reject them.


# Confirm bookings

Use it to confirm or reject the bookings, if your partner asks to.

***

> añadir ejemplos de mensajes