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

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/activity/available?start=20180601&end=20180615&resourceid=PMI&pax=3&ages=5

Response:

```json

{
  "statusCode": 200,
  "msg": "3 activities found. It consumed 24 ms in the server.",
  "systemTime": "2017-09-19T14:49:27.835",
  "availableActivities": [
    {
      "activityId": "act-798789",
      "name": "Vuelta a Mallorca",
      "description": "Excursión muy interesante para ver los principales puntos de interés de la isla. Muy recomendada!",
      "image": "http://www.click-mallorca.com/imgdb/mapa_are1945.jpg",
      "availableDates": [
        {
          "date": 20180615,
          "time": 915,
          "key": "berfgyerfer9634r34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 200.01
          },
          "netPrice": null,
          "commission": null
        },
        {
          "date": 20180615,
          "time": 1015,
          "key": "berfgyerfer9634r34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 200.01
          },
          "netPrice": null,
          "commission": null
        },
        {
          "date": 20180615,
          "time": 1115,
          "key": "berfgyerfer9634r34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 200.01
          },
          "netPrice": null,
          "commission": null
        }
      ]
    },
    {
      "activityId": "act-79878e9",
      "name": "Buceo en Cala Millor",
      "description": "Excursión muy interesante para ver los principales puntos de interés de la isla. Muy recomendada!",
      "image": "http://www.click-mallorca.com/imgdb/imagen_listado_exc10309.png",
      "availableDates": [
        {
          "date": 20180615,
          "time": 0,
          "key": "berfgyerfer9634der34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 250.4
          },
          "netPrice": null,
          "commission": null
        },
        {
          "date": 20180616,
          "time": 0,
          "key": "berfgyerfer9634der34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 250.4
          },
          "netPrice": null,
          "commission": null
        },
        {
          "date": 20180617,
          "time": 0,
          "key": "berfgyerfer9634der34rg43lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 250.4
          },
          "netPrice": null,
          "commission": null
        }
      ]
    },
    {
      "activityId": "act-7987a89",
      "name": "Aventuras en Jungle Park",
      "description": "Excursión muy interesante para ver los principales puntos de interés de la isla. Muy recomendada!",
      "image": "http://www.click-mallorca.com/imgdb/imagen_listado_exc9234.png",
      "availableDates": [
        {
          "date": 20180615,
          "time": 0,
          "key": "berfgyerfer9634r34rg433563lefr",
          "retailPrice": {
            "currencyIsoCode": "EUR",
            "value": 100
          },
          "netPrice": null,
          "commission": null
        }
      ]
    }
  ]
}

```

# Step 2

In step 2 you will get extra info for that price.

By calling the ``/activity/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/activity/pricedetails/wedwedfwe987fe87f9we

Response:

```json

{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2017-09-19T14:51:42.645",
  "cancellationCosts": [
    {
      "retail": null,
      "commission": null,
      "net": {
        "currencyIsoCode": "EUR",
        "value": 250.32
      },
      "gmttime": "2018-06-05T12:00:00"
    },
    {
      "retail": null,
      "commission": null,
      "net": {
        "currencyIsoCode": "EUR",
        "value": 400
      },
      "gmttime": "2018-07-01T12:00:00"
    }
  ],
  "remarks": [
    {
      "type": "IMPORTANT",
      "text": "This service must be paid in 24 hors. Otherwise it will be automatically cancelled."
    },
    {
      "type": "WARNING",
      "text": "You must present the voucher that you will receive by email, after payment."
    },
    {
      "type": "INFO",
      "text": "Have a nice day"
    }
  ]
}

```

# Step 3

In order to confirm the booking you will call the ``/activity/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the provider.

The ``/activity/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.


Sample request:

PUT http://test.easytravelapi.com/rest/yourauthtoken/activity/booking

Request body:

```json

{
  "key": "wiudwueidyiwedw89ed23eg23e23",
  "leadName": "MR TEST",
  "commentsToProvider": "THIS IS A TEST",
  "privateComments": "VIP"
}

```

Response:

```json

{
  "statusCode": 200,
  "msg": "Booking confirmed ok",
  "systemTime": "2017-09-19T14:54:14.939",
  "bookingId": "5643135431"
}

```