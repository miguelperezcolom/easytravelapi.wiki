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


curl --location --request POST 'https://test.easytravelapi.com/rest/yourauthtoken/hotel/rates' \
--header 'Content-Type: application/json' \
--data '{
    "language": "es",
    "hotelId": "hot-23",
    "checkin": 20200103,
    "checkout": 20200108,
    "occupancies": "1x2-11"
}'


Sample response:


```json

{
    "statusCode": 200,
    "msg": "4 rates returned. It took 15 ms in the server.",
    "systemTime": "2020-03-25T14:42:54.993173",
    "rates": [
        {
            "numberOfRooms": 1,
            "paxPerRoom": 2,
            "ages": null,
            "options": [
                {
                    "roomId": "DBL",
                    "roomName": "Double Room",
                    "roomDescription": "habitacion doble, cama de matrimonio vistas al mar, tv, wifi, mini-bar",
                    "image": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/1?width=870&height=480&crop=false",
                    "prices": [
                        {
                            "boardBasisId": "HB",
                            "boardBasisName": "Half board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 200.35
                            },
                            "netPrice": null,
                            "offer": false,
                            "offerText": null,
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": false,
                            "rateId": "5454646546542ECXSAEWUOIDWOEIDGWEDBWIED732732A"
                        },
                        {
                            "boardBasisId": "FB",
                            "boardBasisName": "Full board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 500.15
                            },
                            "netPrice": null,
                            "offer": true,
                            "offerText": "SPECIAL OFFER -30%",
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": true,
                            "rateId": "87893723idcyw8723879NKHDKBQEWBDEQW92394023DWFEW"
                        }
                    ],
                    "allotment": 3
                },
                {
                    "roomId": "SUI",
                    "roomName": "Suite",
                    "roomDescription": "habitacion Suite, cama king size,balcón privado vistas al mar, tv, wifi, mini-bar, jacuzzi en baño",
                    "image": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/2?width=870&height=480&crop=false",
                    "prices": [
                        {
                            "boardBasisId": "HB",
                            "boardBasisName": "Half board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 230.35
                            },
                            "netPrice": null,
                            "offer": false,
                            "offerText": null,
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": false,
                            "rateId": "5454646546542ECXSAEWUOIDWOEIDGWEDBWIED732732E"
                        },
                        {
                            "boardBasisId": "FB",
                            "boardBasisName": "Full board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 610.15
                            },
                            "netPrice": null,
                            "offer": true,
                            "offerText": "SPECIAL OFFER -30%",
                            "onRequest": true,
                            "onRequestText": "This option must be confirmed by hotel",
                            "nonRefundable": true,
                            "rateId": "87893723idcyw8723879NKHDKBQEWBDEQW92394023DWFET"
                        }
                    ],
                    "allotment": 0
                }
            ]
        },
        {
            "numberOfRooms": 1,
            "paxPerRoom": 2,
            "ages": [
                4
            ],
            "options": [
                {
                    "roomId": "DBL",
                    "roomName": "Double Room",
                    "roomDescription": "habitacion doble, cama de matrimonio vistas al mar, tv, wifi, mini-bar",
                    "image": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/1?width=870&height=480&crop=false",
                    "prices": [
                        {
                            "boardBasisId": "HB",
                            "boardBasisName": "Half board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 260.35
                            },
                            "netPrice": null,
                            "offer": false,
                            "offerText": null,
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": false,
                            "rateId": "5454646546542ECXSAEWUOIDWOEIDGWEDBWIED7327321"
                        },
                        {
                            "boardBasisId": "FB",
                            "boardBasisName": "Full board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 570.15
                            },
                            "netPrice": null,
                            "offer": true,
                            "offerText": "SPECIAL OFFER -30%",
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": true,
                            "rateId": "87893723idcyw8723879NKHDKBQEWBDEQW92394023DWFE2"
                        }
                    ],
                    "allotment": 5
                },
                {
                    "roomId": "SUI",
                    "roomName": "Suite",
                    "roomDescription": "habitacion Suite, cama king size,balcón privado vistas al mar, tv, wifi, mini-bar, jacuzzi en baño",
                    "image": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/2?width=870&height=480&crop=false",
                    "prices": [
                        {
                            "boardBasisId": "HB",
                            "boardBasisName": "Half board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 320.35
                            },
                            "netPrice": null,
                            "offer": false,
                            "offerText": null,
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": false,
                            "rateId": "5454646546542ECXSAEWUOIDWOEIDGWEDBWIED7327323"
                        },
                        {
                            "boardBasisId": "FB",
                            "boardBasisName": "Full board",
                            "retailPrice": {
                                "currencyIsoCode": "EUR",
                                "value": 1020.15
                            },
                            "netPrice": null,
                            "offer": true,
                            "offerText": "SPECIAL OFFER -30%",
                            "onRequest": false,
                            "onRequestText": null,
                            "nonRefundable": true,
                            "rateId": "87893723idcyw8723879NKHDKBQEWBDEQW92394023DWFE4"
                        }
                    ],
                    "allotment": 10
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

In order to confirm the booking you will call the ``/hotel/booking`` method and you will pass the same parameters as you did to get the price details and some more parameters like the lead name and client comments for the hotel.

The ``/hotel/booking`` method will return a booking id and a file id.

You will be able to use the booking id or the file id to later cancel the booking if needed.

Sample request:

curl --location --request PUT 'https://test.easytravelapi.com/rest/hereyourauthtoken/hotel/booking' \
--header 'Content-Type: application/json' \
--data-raw '{
    "language": "es",
    "hotelId": "hot-23",
    "checkin": 20200103,
    "checkout": 20200107,
    "stays": [
        {
            "occupancies": "1x2-11",
            "roomId": "DBL",
            "boardId": "HB",
            "rateId": "465646464",
            "supplements": "23432#2;12313#1",
            "pax": [
                {
                    "firstName": "Antonia",
                    "surname": "Galmés",
                    "age": 44,
                    "type": "AD"
                },
                {
                    "firstName": "Mateu",
                    "surname": "Pérez",
                    "age": 11,
                    "type": "CH"
                }
            ]
        }
    ],
    "promoCode": "PROMO2313",
    "bookingReference": "HERE MY REFERENCE",
    "leadName": "Antonia Galmés",
    "email": "antonia@gmail.com",
    "commentsToProvider": "Sea view room, please",
    "privateComments": "",
    "captchaToken": "",
    "mailingUnwanted": false
}'

Response:

```json

{
    "statusCode": 200,
    "msg": "Booking confirmed ok",
    "systemTime": "2020-03-25T14:31:36.627951",
    "bookingId": "5643135431",
    "fileId": "546546",
    "availableServices": [
        "traslado",
        "excursion"
    ],
    "paymentUrl": "<form name=f action='https://localhost:8080' method='post'><input type='hidden' name=amount value='100'> </form>"
}

```

