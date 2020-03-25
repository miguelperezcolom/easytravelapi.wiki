# Overview

The hotel booking process is a 4 steps task.

This is the use case diagram for the hotel booking process:

![sequence diagram for the hotel booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/hotel-usecase-2.png)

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
   "statusCode":200,
   "msg":"215 hotels returned. It took 34 ms in the server.",
   "systemTime":"2020-03-25T11:44:04.56358",
   "hotels":[
      {
         "hotelId":"hot_0",
         "hotelName":"Hotel Java 0",
         "hotelCategoryId":"4s",
         "hotelCategoryName":"****",
         "stars":0,
         "keys":0,
         "longitude":"2.60556",
         "latitude":"39.6059261",
         "bestDeal":{
            "retail":{
               "currencyIsoCode":"EUR",
               "value":1.0
            },
            "net":null,
            "offer":true,
            "offerText":"30% Descuento al contratar mas de 3 días en temporada baja, habitación doble",
            "beforeOffer":{
               "currencyIsoCode":"EUR",
               "value":102.0
            }
         },
         "address":"Avda. principal nª 5, Palma, España",
         "mainImage":"https://hi-cdn.t-rp.co.uk/images/hotels/225146/0?width=870&height=480&crop=false"
      },
   ...
      {
         "hotelId":"hot_214",
         "hotelName":"Hotel Go 214",
         "hotelCategoryId":"4s",
         "hotelCategoryName":"****",
         "stars":0,
         "keys":0,
         "longitude":"2.64556",
         "latitude":"39.6459261",
         "bestDeal":{
            "retail":{
               "currencyIsoCode":"EUR",
               "value":5.0
            },
            "net":null,
            "offer":false,
            "offerText":null,
            "beforeOffer":null
         },
         "address":"Avda. principal nª 5, Palma, España",
         "mainImage":"https://hi-cdn.t-rp.co.uk/images/hotels/225146/7?width=870&height=480&crop=false"
      }
   ],
   "labels":[
      {
         "id":"1",
         "name":"Playa"
      },
      {
         "id":"2",
         "name":"Montaña"
      },
      {
         "id":"3",
         "name":"Gran Lujo"
      }
   ],
   "minPrice":1.0,
   "maxPrice":1000.0
}


```

# Step 2

In step 2 you get the available rates (rooms ad boards) available for the selected hotel.

The user can now choose among the available rates and go on to step 3.

Sample request:

POST


curl 'https://test.easytravelapi.com/rest/yourauthtoken/hotel/rates' -H 'Content-Type: application/json' --data-binary '{"hotelId":"hot-2","checkin":"20190813","checkout":"20190820","occupancies":"1x2","language":"es"}' --compressed


Sample response:


```json

{
  "statusCode": 200,
  "msg": "1 rates returned. It consumed 3 ms in the server. Stats took 0 ms.",
  "systemTime": "2019-06-21T11:27:51.617",
  "newHotelkey": null,
  "rates": [
    {
      "numberOfRooms": 1,
      "paxPerRoom": 2,
      "ages": [],
      "options": [
        {
          "roomId": "DBL",
          "roomName": "Habitación doble",
          "roomDescription": "Amber Farrell",
          "image": "https://x.cdrst.com/foto/hotel-sf/fd1/medianaresp/hotel-los-delfines-servicios-5502a1d.jpg",
          "prices": [
            {
              "key": "My0yLTIwMTkwODEzLTIwMTkwODIwLTItMi0yODgtNTItMS0yLTAt",
              "boardBasisId": "BB",
              "boardBasisName": "Alojamiento y desayuno",
              "rateClass": "",
              "retailPrice": {
                "currencyIsoCode": "EUR",
                "value": 1254.96
              },
              "netPrice": null,
              "commission": null,
              "paymentLines": [],
              "offer": false,
              "offerText": "",
              "onRequest": false,
              "onRequestText": "",
              "nonRefundable": false
            }
          ],
          "allotment": 3
        }
      ]
    }
  ]
}

```


# Step 3

In step 3 you will get extra info for that price.

By calling the ``/hotel/pricedetails`` method and passing the selected rates keys as parameter you will get the cancellations costs and some remarks.

Now that you know the cancellation costs you can go to step 4 and confirm the booking.

Sample request:

POST:  

curl --location --request POST 'https://test.easytravelapi.com/rest/hereyourauthtoken/hotel/pricedetails' --header 'Content-Type: application/json' --data '{
    "language": "es",
    "hotelId": "hot-23",
    "checkin": "20200103",
    "checkout": "20200108",
    "stays": [
        {
            "occupancies": "1x2",
            "roomId": "DBL",
            "boardId": "HB",
            "rateId": "64646464445",
            "supplements": "323#2;1232#1>"
        }
    ],
    "promoCode": "PROMO64654"
}'

Sample response:

```json

{
    "statusCode": 200,
    "msg": "Price details",
    "systemTime": "2020-03-25T14:26:05.097139",
    "status": null,
    "total": {
        "retail": {
            "currencyIsoCode": "EUR",
            "value": 1500.64
        },
        "net": {
            "currencyIsoCode": "EUR",
            "value": 1250.01
        },
        "offer": false,
        "offerText": null,
        "beforeOffer": null
    },
    "priceBreakdown": [
        {
            "description": "Room double Standard",
            "total": {
                "currencyIsoCode": "EUR",
                "value": 600.0
            }
        },
        {
            "description": "Coupon discount 50%",
            "total": {
                "currencyIsoCode": "EUR",
                "value": -750.16
            }
        },
        {
            "description": "2 x suplemento 323",
            "total": {
                "currencyIsoCode": "EUR",
                "value": -750.16
            }
        },
        {
            "description": "Taxes",
            "total": {
                "currencyIsoCode": "EUR",
                "value": 300.32
            }
        },
        {
            "description": "Supplements ",
            "total": {
                "currencyIsoCode": "EUR",
                "value": 600.32
            }
        }
    ],
    "cancellationCosts": [
        {
            "retail": {
                "currencyIsoCode": "EUR",
                "value": 250.32
            },
            "commission": null,
            "net": null,
            "gmttime": "2018-06-05T12:00:00"
        },
        {
            "retail": {
                "currencyIsoCode": "EUR",
                "value": 400.0
            },
            "commission": null,
            "net": null,
            "gmttime": "2018-07-01T12:00:00"
        }
    ],
    "cancellationFreeDate": null,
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
            "requestPaymentData": true,
            "availableServices": [
                {
                    "id": "1",
                    "description": "suplemento 1",
                    "retailPrice": {
                        "currencyIsoCode": "EUR",
                        "value": 20.0
                    },
                    "netPrice": null
                }
            ]
        }
    ],
    "paymentLines": [
        {
            "paymentMethod": "WEB",
            "date": "2018-12-01",
            "amount": {
                "currencyIsoCode": "EUR",
                "value": 600.45
            }
        },
        {
            "paymentMethod": "WEB",
            "date": "2018-12-15",
            "amount": {
                "currencyIsoCode": "EUR",
                "value": 600.45
            }
        },
        {
            "paymentMethod": "WEB",
            "date": "2018-12-01",
            "amount": {
                "currencyIsoCode": "EUR",
                "value": 300.45
            }
        }
    ],
    "promoCodeMsg": null,
    "terms": "<span>He leído y acepto los <a href=\"http://google.es\"> terminos y condiciones de uso</a></span > ",
    "mailingUnwantedText": null
}


```

# Step 4

In order to confirm the booking you will call the ``/hotel/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the hotel.

The ``/hotel/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.

Sample request:

curl 'https://test.easytravelapi.com/rest/yourauthtoken/hotel/booking' -X PUT -H 'Content-Type: application/json;charset=UTF-8' --data-binary $'{"language":"es","rateKeys":[{"occupancy":[{"name":"Miguel","surname":"Perez Colom","age":null,"type":null},{"name":null,"surname":null,"age":null,"type":null}],"roomId":1,"rateKey":"My0yLTIwMTkwODEzLTIwMTkwODIwLTItMi0yODgtNTItMS0yLTAt","roomName":"Habitacion doble","requestPaymentData":false}],"bookingReference":"190621125250","captchaToken":"03AOLTBLQOEATGr9or3JO24cFCb1_p6FB31Um12U5yGiTCuMeTMs8yZmsJ0mZj0YMimstBJuaJhpkb60ihfV6No7iEwnECtLVxl6xmuEOFZljS4q3fmKDQuNsAxVCTfKjjS4ZW_mGjzLbd8zL-7Ks3OGnAWoJse9h5sIiLAYM2kYtTcr6W8sRw2pWuuoREOTn_6BDBAgr8m44CsqSyPnwsbyMwTctxiCw5JHimV_OVVwgL9ob8l2qj7azNPl0q1qLSDkLYWpPs6oo2_GFmND_ugs23bkXxgE5BZSpi3BfKdCJYCoeHEUc5v12o5pU5IesLYzRqxRQCJhWewQ8GjBGbR0EowO38tXke9Q","leadName":"Miguel Perez Colom","commentsToProvider":"wefd","privateComments":"","services":[],"email":"miguelperezcolom@gmail.com"}' --compressed

Response:

```json

{
  "statusCode": 200,
  "msg": "Booking confirmed with id 209. It consumed 954 ms in the server.",
  "systemTime": "2019-06-21T12:52:50.822",
  "bookingId": "209",
  "availableServices": null,
  "paymentUrl": "<form name=f action='https://sis-t.redsys.es:25443/sis/realizarPago' method='post'><input type='hidden' name=Ds_SignatureVersion value='HMAC_SHA256_V1' /><input type='hidden' name=Ds_MerchantParameters value='eyJEU19NRVJDSEFOVF9VUkxLTyI6Imh0dHBzOi8vc2FuYm94MS5xdW90cmF2ZWwuZXUvdHB2L2tvIiwiRFNfTUVSQ0hBTlRfVFJBTlNBQ1RJT05UWVBFIjoiMCIsIkRTX01FUkNIQU5UX0NVUlJFTkNZIjoiOTc4IiwiRFNfTUVSQ0hBTlRfTUVSQ0hBTlRDT0RFIjoiMDc5MTk0NjQzIiwiRFNfTUVSQ0hBTlRfVEVSTUlOQUwiOiIwMDMiLCJEU19NRVJDSEFOVF9VUkxPSyI6Imh0dHBzOi8vc2FuYm94MS5xdW90cmF2ZWwuZXUvdHB2L29rIiwiRFNfTUVSQ0hBTlRfTUVSQ0hBTlRVUkwiOiJodHRwczovL3NhbmJveDEucXVvdHJhdmVsLmV1L3Rwdi9ub3RpZmljYWNpb24vNzciLCJEU19NRVJDSEFOVF9BTU9VTlQiOiIxMjU0OTYiLCJEU19NRVJDSEFOVF9PUkRFUiI6IjAwNzcifQ==' /><input type='hidden' name=Ds_Signature value='w/t3JuQPBPDCLZ61E5A/2OuF0R4XN9RwevGb1SzDlBQ=' /><input type='submit' class='btn btn-primary' value='PAY NOW' /></form>"
}

```

