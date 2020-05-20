# Overview

The flight booking process is a 3 steps task.

This is the use case diagram for the flight booking process:

![sequence diagram for the flight booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase002.png)

And this is the sequence diagram for the flight booking process:

![sequence diagram for the transfer booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001.png)



# Step 1

First you ask for available transfers by calling the ``/transfer/getavailable`` method. This method will return a list of available transfers according to your request (origin and destination, dates and occupation).

For each price you will get a ``key``.

The ``key`` identifies that price (transfer type and vehicle) and you will use it in the following steps.


Once you have chosen a price and got your key you will go to step 2.


Sample request:

GET https://test.easytravelapi.com/rest/yourauthtoken/flight/available?from=PMI&to=MAD&adults=1&children=0&infants=0&departuredate=20180601&returndate=20180615

Response:

```json

{
   "statusCode":200,
   "msg":"3 flights found. It consumed 24 ms in the server.",
   "systemTime":"2020-05-20T19:45:03.908439",
   "departureBestPrices":[
      {
         "date":"Sat 20",
         "price":30.89,
         "current":false
      },
      {
         "date":"Sun 21",
         "price":40.89,
         "current":false
      },
      {
         "date":"Mon 22",
         "price":50.01,
         "current":false
      },
      {
         "date":"Tue 23",
         "price":20.66,
         "current":false
      },
      {
         "date":"Wed 24",
         "price":30.89,
         "current":true
      },
      {
         "date":"Thu 25",
         "price":60.98,
         "current":false
      },
      {
         "date":"Fri 26",
         "price":70.1,
         "current":false
      },
      {
         "date":"Sat 27",
         "price":60.14,
         "current":false
      },
      {
         "date":"Sun 28",
         "price":30.89,
         "current":false
      }
   ],
   "departureFlights":[
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"07:15",
         "arrivalDate":"",
         "arrivalTime":"08:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4567",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"07:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"08:30",
               "duration":"01:15"
            }
         ]
      },
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"09:15",
         "arrivalDate":"",
         "arrivalTime":"10:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4568",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"09:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"10:30",
               "duration":"01:15"
            }
         ]
      },
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"17:15",
         "arrivalDate":"",
         "arrivalTime":"18:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4567",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"17:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"18:30",
               "duration":"01:15"
            }
         ]
      }
   ],
   "returnBestPrices":[
      {
         "date":"Sat 20",
         "price":30.89,
         "current":false
      },
      {
         "date":"Sun 21",
         "price":40.89,
         "current":false
      },
      {
         "date":"Mon 22",
         "price":50.01,
         "current":false
      },
      {
         "date":"Tue 23",
         "price":20.66,
         "current":false
      },
      {
         "date":"Wed 24",
         "price":30.89,
         "current":true
      },
      {
         "date":"Thu 25",
         "price":60.98,
         "current":false
      },
      {
         "date":"Fri 26",
         "price":70.1,
         "current":false
      },
      {
         "date":"Sat 27",
         "price":60.14,
         "current":false
      },
      {
         "date":"Sun 28",
         "price":30.89,
         "current":false
      }
   ],
   "returnFlights":[
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"07:15",
         "arrivalDate":"",
         "arrivalTime":"08:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4567",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"07:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"08:30",
               "duration":"01:15"
            }
         ]
      },
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"09:15",
         "arrivalDate":"",
         "arrivalTime":"10:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4568",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"09:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"10:30",
               "duration":"01:15"
            }
         ]
      },
      {
         "company":"IB",
         "departureDate":"",
         "departureTime":"17:15",
         "arrivalDate":"",
         "arrivalTime":"18:30",
         "duration":"01:15",
         "operatedBy":"Iberia",
         "economyPrice":31.48,
         "businessPrice":60.15,
         "segments":[
            {
               "originId":"PMI",
               "originDescription":"Palma de Mallorca (PMI) - Spain",
               "destinationId":"MAD",
               "destinationDescription":"Madrid (MAD) - Spain",
               "company":"IB",
               "flightNumber":"IB4567",
               "airplane":"Airbus-A320",
               "departureDate":"Dom. 23 Diciembre",
               "departureTime":"17:15",
               "arrivalDate":"Dom. 23 Diciembre",
               "arrivalTime":"18:30",
               "duration":"01:15"
            }
         ]
      }
   ]
}


```


# Step 2

In step 2 you will get extra info for that price.

Bu calling the ``/transfer/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.


Sample request:

GET https://test.easytravelapi.com/rest/yourauthtoken/flight/pricedetails/wfwe98fwe8f7h2332eriobigdsdfc/wfwe98fwe8f7h2332eriobigdsdfc?language=es&promoCode=PROMO6262

Response:

```json
{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2020-03-27T08:44:23.976971",
  "priceBreakdown": [
    {
      "description": "detailed price",
      "total": 1500.32
    },
    {
      "description": "Coupon discount 50%",
      "total": -750.16
    }
  ],
  "total": {
    "currencyIsoCode": "EUR",
    "retail": 1500.32,
    "net": 1250.01,
    "offer": false,
    "offerText": null,
    "beforeOffer": 0
  },
  "availableSupplements": [
    {
      "id": "22",
      "name": "buffet incluido",
      "description": "buffet incluido durante toda la estancia, incluye desayuno, almuerzo y cena",
      "retailPrice": 130.99,
      "netPrice": null,
      "priceType": "PAX"
    },
    {
      "id": "33",
      "name": "Paquetes extras",
      "description": "Paquetes extras que incluyen varias ofertas de nuesstros mejores servicios",
      "retailPrice": 350,
      "netPrice": null,
      "priceType": "ROOM"
    }
  ],
  "arrivalInstructions": null,
  "departureInstructions": null,
  "paymentLines": [
    {
      "paymentMethod": "WEB",
      "date": "2018-06-01",
      "amount": {
        "currencyIsoCode": "EUR",
        "value": 30.45
      }
    }
  ],
  "cancellationCosts": [
    {
      "retail": null,
      "net": 250.32,
      "gmttime": "2018-06-05T12:00:00"
    },
    {
      "retail": null,
      "net": 400,
      "gmttime": "2018-07-01T12:00:00"
    }
  ],
  "remarks": [
    {
      "type": "IMPORTANT",
      "text": "Pick up at Hotel Cala Marsal reception next April 27th at 12:30. Please be puntual."
    },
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
  ],
  "terms": "<span>He leído y acepto los <a href=\"http://google.es\"> terminos y condiciones de uso</a></span > ",
  "mailingUnwantedText": null
}
```

# Step 3

In order to confirm the booking you will call the ``/transfer/booking`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the carrier.

The ``/transfer/booking`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.


Sample request:

```

curl --request PUT 'https://test.easytravelapi.com/rest/hereyourtoken/transfer/booking' \
--header 'Content-Type: application/json' \
--data '{
    "key": "egfoerf8etrf834b34f6",
    "bookingReference": "YOUR REFERENCE",
    "leadName": "Antonia Galmés",
    "commentsToProvider": "Please keep together",
    "privateComments": "",
    "incomingFlightNumber": "UX2415",
    "incomingFlightTime": 1030,
    "incomingFlightOrigin": "MAD",
    "outgoingFlightNumber": "IB2514",
    "outgoingFlightTime": 2030,
    "outgoingFlightDestination": "MAD",
    "contactPhone": "629602088",
    "email": "antoniagalmes@gmail.com",
    "bike": 0,
    "golf": 0,
    "ski": 0,
    "wheelchair": 0,
    "bigLuggages": 0,
    "captchaToken": "",
    "language": "es",
    "supplements": "",
    "promoCode": "PROMO23636",
    "mailingUnwanted": false
}'

```

Response:


```json

{
  "statusCode": 200,
  "msg": "Booking confirmed ok",
  "systemTime": "2020-03-27T08:17:25.904732",
  "bookingId": "5643135431",
  "fileId": "5465464",
  "availableServices": [
    "hotel",
    "circuito",
    "excursion"
  ],
  "paymentUrl": "<form name=f action='https://localhost:8080' method='post'><input type='hidden' name=amount value='100'> </form>"
}

```
