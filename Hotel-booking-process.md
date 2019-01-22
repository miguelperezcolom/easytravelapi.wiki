# Overview

The hotel booking process is a 4 steps task.

This is the use case diagram for the hotel booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase001b.png)

And this is the sequence diagram for the hotel booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001b.png)



# Step 1

First you ask for available hotels by calling the ``/hotel/getavailable`` method. This method will return a list of available hotels according to your request (resort, dates and occupation).

So, for each hotel you will get te best available price for your request (dates and occupation).

Once you have chosen a price and got your key you will go to step 2.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/hotel/available?resorts=PMI&checkin=20180601&checkout=20180615&occupancies=1x4-4-8&occupancies=1x2

Response:

```json

{
  "statusCode": 200,
  "msg": "215 hotels returned. It consumed 34 ms in the server.",
  "systemTime": "2017-09-19T14:01:14.663",
  "hotels": [
    {
      "hotelId": "hot_0",
      "hotelName": "Hotel Java 0",
      "hotelCategoryId": "4s",
      "hotelCategoryName": "****",
      "longitude": "2.629556",
      "latitude": "39.6359261",
      "options": [
        {
          "distribution": [
            {
              "numberOfRooms": 1,
              "paxPerRoom": 2,
              "ages": null,
              "roomId": "DBL",
              "roomName": "Double Room",
              "prices": [
                {
                  "key": "5454646546542ECXSAEWUOIDWOEIDGWEDBWIED732732E",
                  "boardBasisId": "HB",
                  "boardBasisName": "Half board",
                  "retailPrice": null,
                  "netPrice": {
                    "currencyIsoCode": "EUR",
                    "value": 200.35
                  },
                  "commission": null,
                  "offer": false,
                  "offerText": null,
                  "onRequest": false,
                  "onRequestText": null,
                  "nonRefundable": false
                },
                {
                  "key": "87893723idcyw8723879NKHDKBQEWBDEQW92394023DWFEW",
                  "boardBasisId": "FB",
                  "boardBasisName": "Full board",
                  "retailPrice": null,
                  "netPrice": {
                    "currencyIsoCode": "EUR",
                    "value": 500.15
                  },
                  "commission": null,
                  "offer": true,
                  "offerText": "SPECIAL OFFER -30%",
                  "onRequest": false,
                  "onRequestText": null,
                  "nonRefundable": true
                }
              ]
            }
          ]
        },
        {
          "distribution": [
            {
              "numberOfRooms": 1,
              "paxPerRoom": 2,
              "ages": null,
              "roomId": "SUI",
              "roomName": "Suite",
              "prices": [
                {
                  "key": "IGE7FT8473RG324RGBWDEGFL3WGF817FIUERQFVLEFQLFBLFY7747",
                  "boardBasisId": "HB",
                  "boardBasisName": "Half board",
                  "retailPrice": null,
                  "netPrice": {
                    "currencyIsoCode": "EUR",
                    "value": 850
                  },
                  "commission": null,
                  "offer": false,
                  "offerText": null,
                  "onRequest": false,
                  "onRequestText": null,
                  "nonRefundable": false
                },
                {
                  "key": "WIYUFGLIWEFWIWHWWWEHQEURFPEY9Y4Q33HF9P9FH934HFH3F9ÑFRERF",
                  "boardBasisId": "FB",
                  "boardBasisName": "Full board",
                  "retailPrice": null,
                  "netPrice": {
                    "currencyIsoCode": "EUR",
                    "value": 1240.2
                  },
                  "commission": null,
                  "offer": false,
                  "offerText": null,
                  "onRequest": false,
                  "onRequestText": null,
                  "nonRefundable": false
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```

# Step 2

In step 3 you get the available rates (rooms ad boards) available for the selected hotel.

The user can now choose among the available rates and go on to step 3.

Sample request:

POST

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

