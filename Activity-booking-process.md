# Overview

The activity booking process is a 3 steps task.

Remember that activity includes things like excursions and tickets.

> Incluye también paquetes y/o circuitos?

This is the use case diagram for the hotel booking process:

![sequence diagram for the activity booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase003.png)

And this is the sequence diagram for the activity booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001.png)



# Step 1

First you ask for available hotels by calling the ``/activity/getavailable`` method. This method will return a list of available activities according to your request (resort and dates).

> comprobar si también debemos aceptar el hotel como parámetro.
> El nº de pax lo dejamos para más adelante?

So, for each activity you will get a list of available dates that fit your holidays interval.

> comprobar si desglosamos modalidades y orígenes

For each date you will get a ``key``.

The ``key`` identifies that price (activity + date) and you will use it in the following steps.


Once you have chosen a price and got your key you will go to step 2.

# Step 2

In step 2 you will get extra info for that price.

By calling the ``/activity/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.

# Step 3

In order to confirm the booking you will call the ``/activity/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the provider.

The ``/activity/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.

***

> añadir ejemplos de mensajes