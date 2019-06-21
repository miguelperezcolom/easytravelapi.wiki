# Overview

The hotel booking process is a 4 steps task.

This is the use case diagram for the hotel booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase001b.png)

And this is the sequence diagram for the hotel booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001b.png)



# Step 1

First you ask for available hotels by calling the ``/hotel/available`` method. This method will return a list of available hotels according to your request (resort, dates and occupation).

So, for each hotel you will get te best available price for your request (dates and occupation).

Once you have chosen a price and got your key you will go to step 2.

Sample request:

GET https://test.easytravelapi.com/rest/yourauthtoken/hotel/available?language=es&resorts=cou-ES&checkin=20190813&checkout=20190820&occupancies=1x2

Response:

```json

{
  "statusCode": 200,
  "msg": "124 hotels returned. It consumed 150 ms in the server. Stats took 1 ms.",
  "systemTime": "2019-06-21T11:25:41.245",
  "hotels": [
    {
      "hotelId": "hot-2",
      "hotelName": "Hotel Palas Atenea",
      "hotelCategoryId": "**",
      "hotelCategoryName": "2 estrellas",
      "stars": 2,
      "keys": 0,
      "longitude": "0.212456455",
      "latitude": "15.454564654",
      "bestDeal": {
        "retailPrice": {
          "currencyIsoCode": "EUR",
          "value": 1254.96
        },
        "netPrice": null,
        "commission": null,
        "offerText": null,
        "beforeOfferPrice": null,
        "offer": false
      },
      "address": "Alyson Rich, Palma de Mallorca, Majorca - Spain",
      "mainImage": "https://x.cdrst.com/foto/hotel-sf/fd1/medianaresp/hotel-los-delfines-servicios-5502a1d.jpg",
      "hotelKey": null
    },
    ...
    {
      "hotelId": "hot-124",
      "hotelName": "Hotel Doña Blanca",
      "hotelCategoryId": "**",
      "hotelCategoryName": "2 estrellas",
      "stars": 2,
      "keys": 0,
      "longitude": "0.212456455",
      "latitude": "15.454564654",
      "bestDeal": {
        "retailPrice": {
          "currencyIsoCode": "EUR",
          "value": 8470.8
        },
        "netPrice": null,
        "commission": null,
        "offerText": null,
        "beforeOfferPrice": null,
        "offer": false
      },
      "address": "Arline Herrera, Jerez De La Frontera, Mainland - Spain",
      "mainImage": "https://x.cdrst.com/foto/hotel-sf/fd1/medianaresp/hotel-los-delfines-servicios-5502a1d.jpg",
      "hotelKey": null
    }
  ],
  "labels": [],
  "minPrice": 132,
  "maxPrice": 11997.24
}


```

# Step 2

In step 3 you get the available rates (rooms ad boards) available for the selected hotel.

The user can now choose among the available rates and go on to step 3.

Sample request:

POST

curl 'https://test.easytravelapi.com/rest/yourauthtoken/hotel/rates' -H 'Accept: application/json, text/plain, */*' -H 'Content-Type: application/json' --data-binary '{"hotelId":"hot-2","checkin":"20190813","checkout":"20190820","occupancies":"1x2","language":"es"}' --compressed

Sample response:


```json

{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2018-09-17T13:27:03.701",
  "status": null,
  "prices": [
    {
      "id": null,
      "description": null,
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 1500.32
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 250.31
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 1250.01
      },
      "type": "AT_WEB"
    }
  ],
  "availableServices": [
    {
      "id": "deiuwed8ewud890u23",
      "description": "Continental Buffet",
      "paymentLines": [
        {
          "paymentMethod": "WEB",
          "date": 20180601,
          "amount": {
            "currencyIsoCode": "EUR",
            "value": 30.45
          }
        }
      ],
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 30.45
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 5.0
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 25.45
      }
    },
    {
      "id": "deiuwed8ewud890u23",
      "description": "Spa",
      "paymentLines": [
        {
          "paymentMethod": "WEB",
          "date": 20180601,
          "amount": {
            "currencyIsoCode": "EUR",
            "value": 130.45
          }
        }
      ],
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 130.45
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 15.0
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 215.45
      }
    }
  ],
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
        "value": 400.0
      },
      "gmttime": "2018-07-01T12:00:00"
    }
  ],
  "remarks": [
    {
      "type": "IMPORTANT",
      "text": "This service must be paid in 24 hors. Otherwise it will be automatically cancelled and you may loose your rooms."
    },
    {
      "type": "WARNING",
      "text": "You will have to pay 3 euros per pax and night for the Ecotasa local tax in any hotel at Illes Balears."
    },
    {
      "type": "INFO",
      "text": "Reception closed at night hours."
    }
  ],
  "rateKeys": [
    {
      "key": "xxx",
      "paxPerRoom": 2,
      "roomName": "DBL STANDART",
      "requestPaymentData": true
    }
  ],
  "paymentLines": []
}

```


# Step 3

In step 3 you will get extra info for that price.

By calling the ``/hotel/pricedetails`` method and passing the selected rates keys as parameter you will get the cancellations costs and some remarks.

Now that you know the cancellation costs you can go to step 4 and confirm the booking.

Sample request:

POST:  

curl -X POST -H 'Content-Type': 'application/json;charset=UTF-8' -H "Accept: application/json" -d "keys=5454646546542ECXSAEWUOIDWOEIDGWEDBWIED732732E" http://test.easytravelapi.com/rest/yourauthtoken/hotel/pricedetails


Sample response:

```json

{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2018-09-17T13:27:03.701",
  "status": null,
  "prices": [
    {
      "id": null,
      "description": null,
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 1500.32
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 250.31
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 1250.01
      },
      "type": "AT_WEB"
    }
  ],
  "availableServices": [
    {
      "id": "deiuwed8ewud890u23",
      "description": "Continental Buffet",
      "paymentLines": [
        {
          "paymentMethod": "WEB",
          "date": 20180601,
          "amount": {
            "currencyIsoCode": "EUR",
            "value": 30.45
          }
        }
      ],
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 30.45
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 5.0
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 25.45
      }
    },
    {
      "id": "deiuwed8ewud890u23",
      "description": "Spa",
      "paymentLines": [
        {
          "paymentMethod": "WEB",
          "date": 20180601,
          "amount": {
            "currencyIsoCode": "EUR",
            "value": 130.45
          }
        }
      ],
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 130.45
      },
      "commission": {
        "currencyIsoCode": "EUR",
        "value": 15.0
      },
      "netPrice": {
        "currencyIsoCode": "EUR",
        "value": 215.45
      }
    }
  ],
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
        "value": 400.0
      },
      "gmttime": "2018-07-01T12:00:00"
    }
  ],
  "remarks": [
    {
      "type": "IMPORTANT",
      "text": "This service must be paid in 24 hors. Otherwise it will be automatically cancelled and you may loose your rooms."
    },
    {
      "type": "WARNING",
      "text": "You will have to pay 3 euros per pax and night for the Ecotasa local tax in any hotel at Illes Balears."
    },
    {
      "type": "INFO",
      "text": "Reception closed at night hours."
    }
  ],
  "rateKeys": [
    {
      "key": "xxx",
      "paxPerRoom": 2,
      "roomName": "DBL STANDART",
      "requestPaymentData": true
    }
  ],
  "paymentLines": []
}
```

# Step 4

In order to confirm the booking you will call the ``/hotel/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the hotel.

The ``/hotel/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.

Sample request:

PUT http://test.easytravelapi.com/rest/yourauthtoken/hotel/booking

Request body:

```json
{
  "key": "hewudhwe87we89dew8d7we8f",
  "bookingReference": "563221",
  "leadName": "MR TEST",
  "commentsToProvider": "PLEASE SEE VIEW ROOM",
  "privateComments": "--"
}
```

Response:

```json
{
  "statusCode": 200,
  "msg": "Booking confirmed ok",
  "systemTime": "2017-09-19T14:34:46.172",
  "bookingId": "5643135431"
}
```

