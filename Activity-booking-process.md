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

So, for each activity you will get a list of available dates that fit your holidays interval.

Once you have chosen a price and got your excursion id you will go to step 2.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/activity/available?resorts=cou-ES&start=20190620

Response:

```json

{  
   "statusCode":200,
   "msg":"Done",
   "systemTime":"2019-06-20T09:43:11.194",
   "labels":[  
      {  
         "id":"1",
         "name":"Ocio"
      },
      {  
         "id":"2",
         "name":"Caribe"
      },
      {  
         "id":"3",
         "name":"Aventuras"
      },
      {  
         "id":"4",
         "name":"Familia"
      },
      {  
         "id":"5",
         "name":"Emociones fuertes"
      }
   ],
   "minPrice":29.82,
   "maxPrice":953.51,
   "availableActivities":[  
      {  
         "activityId":"exc-158",
         "name":"Samaná El Limón",
         "description":"latine accusata in honestatis consequat melius dicat liber curae voluptatum senserit nibh class vituperata eu erat mea sagittis ipsum oratio eripuit nostrum hendrerit maximus imperdiet postulant",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":393.74
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"3",
               "name":"Aventuras"
            }
         ]
      },
      {  
         "activityId":"exc-159",
         "name":"Los Haitises National Park",
         "description":"porta viverra te repudiare eros vituperatoribus vocent nisl malesuada postea pellentesque tibique ocurreret civibus pro decore idque libris laoreet molestiae quem adolescens no sapientem nonumes arcu liber animal",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":106.02
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"4",
               "name":"Familia"
            }
         ]
      },
...
      {  
         "activityId":"exc-172",
         "name":"Whales watching – Samaná Bay",
         "description":"tempus amet ponderum iaculis omittantur docendi legimus ac sociis posidonium eirmod fastidii nunc tota nonumy voluptatum alienum erroribus sumo leo hac adhuc ex mattis ferri ferri",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":339.82
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"3",
               "name":"Aventuras"
            }
         ]
      }
   ]
}

```

# Step 2

In step 2 you will get extra info for that price.

The extra info must be gathered by issuing 4 requests:

- calendar
- rates
- excursion datasheet
- check availability, when the user has chosen date, shift and pickup point
- price datails, when the user has chosen date, shift and pickup point


By calling the ``/cms/activityavailabilitycalendar`` method and passing the excursion id as parameter you will get the dates when this excursion is available.

By calling the ``/activity/rates`` method and passing the excursion id and date as parameter you will get available shifts and pickup points.

By calling the ``/commons/datasheet`` method and passing the excursion id you will get the excursion related info as description, features and images.

By calling the ``/activity/check`` method and passing the excursion id you will know if that excursion is available for that date, shift and pickup point and you will get the key to go on.

By calling the ``/activity/pricedetails`` method and passing key as parameter you will get the cancellations costs and some remarks.

Now that you know the cancellation costs you can go to step 3 and confirm the booking.

Sample requests:

GET http://test.easytravelapi.com/rest/yourauthtoken/cms/activityavailabilitycalendar?resorts=exc-159

Response:

```json

{
  "statusCode": 200,
  "msg": "Calendar shows 195 available days. It consumed 10 ms in the server.",
  "systemTime": "2019-06-20T10:01:24.061",
  "months": [
    {
      "title": "JUNE 2019",
      "year": 2019,
      "month": 6,
      "weeks": [
        {
          "days": [
            {
              "id": 0,
              "posInWeek": 0,
              "day": 0,
              "date": null,
              "styleName": null,
              "blank": true
            },
            {
              "id": 0,
              "posInWeek": 0,
              "day": 0,
              "date": null,
              "styleName": null,
              "blank": true
            },
            {
              "id": 0,
              "posInWeek": 0,
              "day": 0,
              "date": null,
              "styleName": null,
              "blank": true
            },
            {
              "id": 0,
              "posInWeek": 0,
              "day": 0,
              "date": null,
              "styleName": null,
              "blank": true
            },
            {
              "id": 0,
              "posInWeek": 0,
              "day": 0,
              "date": null,
              "styleName": null,
              "blank": true
            },
            {
              "id": 20190601,
              "posInWeek": 6,
              "day": 1,
              "date": "2019-06-01",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20190602,
              "posInWeek": 7,
              "day": 2,
              "date": "2019-06-02",
              "styleName": "na",
              "blank": false
            }
          ]
        },
...
        {
          "days": [
            {
              "id": 20210125,
              "posInWeek": 1,
              "day": 25,
              "date": "2021-01-25",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210126,
              "posInWeek": 2,
              "day": 26,
              "date": "2021-01-26",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210127,
              "posInWeek": 3,
              "day": 27,
              "date": "2021-01-27",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210128,
              "posInWeek": 4,
              "day": 28,
              "date": "2021-01-28",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210129,
              "posInWeek": 5,
              "day": 29,
              "date": "2021-01-29",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210130,
              "posInWeek": 6,
              "day": 30,
              "date": "2021-01-30",
              "styleName": "na",
              "blank": false
            },
            {
              "id": 20210131,
              "posInWeek": 7,
              "day": 31,
              "date": "2021-01-31",
              "styleName": "na",
              "blank": false
            }
          ]
        }
      ]
    }
  ]
}

```

GET http://test.easytravelapi.com/rest/yourauthtoken/activity/rates/exc-159?date=20190620&language=es

Response:

```json

{
  "statusCode": 200,
  "msg": "Done",
  "systemTime": "2019-06-20T10:25:03.057",
  "variants": [
    {
      "key": "166",
      "name": "VIP",
      "description": "Solo variante VIP disponible",
      "bestDeal": {
        "retailPrice": {
          "currencyIsoCode": "EUR",
          "value": 393.74
        },
        "netPrice": null,
        "commission": null,
        "offerText": null,
        "beforeOfferPrice": null,
        "offer": false
      },
      "pricePer": null
    }
  ],
  "shifts": [
    {
      "id": "7",
      "name": "8h30-18h30",
      "languages": [
        {
          "id": "es",
          "name": "Español"
        }
      ],
      "pickups": [
        {
          "id": "x",
          "name": "Sin recogida"
        }
      ]
    }
  ]
}

```


GET http://test.easytravelapi.com/rest/yourauthtoken/commons/datasheet/exc-159?language=es

Response:

```json

{
  "statusCode": 200,
  "msg": "Resouce id exc-159 found",
  "systemTime": "2019-06-20T10:01:24.061",
  "values": [
    {
      "key": "id",
      "value": "159"
    },
    {
      "key": "name",
      "value": "Los Haitises National Park"
    },
    {
      "key": "resort/id",
      "value": "1"
    },
    {
      "key": "resort/name",
      "value": "Palma de Mallorca"
    },
    {
      "key": "state/id",
      "value": "1"
    },
    {
      "key": "state/name",
      "value": "Majorca"
    },
    {
      "key": "country/code",
      "value": "ES"
    },
    {
      "key": "country/name",
      "value": "Spain"
    },
    {
      "key": "description",
      "value": "nisl dui consequat nibh assueverit ius fuisset ferri eos et cum amet ei expetendis dicta integer persius conceptam morbi idque sea consetetur possit petentium quaeque bibendum cras"
    },
    {
      "key": "images/main",
      "value": "http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg"
    }
  ]
}

```



GET http://test.easytravelapi.com/rest/yourauthtoken/activity/check/exc-158?language=es&adults=2&children=0&date=20190628&variant=166&shift=7&pickup=x&activityLanguage=es

Response:

```json

{
  "statusCode": 200,
  "msg": "Done",
  "systemTime": "2019-06-20T10:46:52.592",
  "available": true,
  "value": {
    "currencyIsoCode": "EUR",
    "value": 393.74
  },
  "key": "ewogICJkYXRlIiA6IDIwMTkwNzIzLAogICJhY3Rpdml0eSIgOiAiMTU4IiwKICAiY2hpbGRyZW4iIDogMCwKICAiYWR1bHRzIiA6IDEsCiAgInNoaWZ0IiA6ICI3IiwKICAidmFyaWFudCIgOiAiMTY2IiwKICAicGlja3VwIiA6ICJ4IiwKICAibGFuZ3VhZ2UiIDogImVzIiwKICAidG9rZW4iIDogImV5QWlZM0psWVhSbFpDSTZJQ0pHY21rZ1RXRnlJREl5SURFd09qSXlPakk1SUVORlZDQXlNREU1SWl3Z0luVnpaWEpKWkNJNklDSmhaRzFwYmlJc0lDSmhaMlZ1WTNsSlpDSTZJQ0l6SW4wPSIsCiAgImFjdGl2aXR5TGFuZ3VhZ2UiIDogImVzIgp9"
}

```



GET http://test.easytravelapi.com/rest/yourauthtoken/activity/pricedetails/ewogICJkYXRlIiA6IDIwMTkw

Response:

```json

{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2019-06-20T11:03:09.83",
  "key": "ewogICJkYXRlIiA6IDIwMTkwNzIzLAogICJhY3Rpdml0eSIgOiAiMTU4IiwKICAiY2hpbGRyZW4iIDogMCwKICAiYWR1bHRzIiA6IDEsCiAgInNoaWZ0IiA6ICI3IiwKICAidmFyaWFudCIgOiAiMTY2IiwKICAicGlja3VwIiA6ICJ4IiwKICAibGFuZ3VhZ2UiIDogImVzIiwKICAidG9rZW4iIDogImV5QWlZM0psWVhSbFpDSTZJQ0pHY21rZ1RXRnlJREl5SURFd09qSXlPakk1SUVORlZDQXlNREU1SWl3Z0luVnpaWEpKWkNJNklDSmhaRzFwYmlJc0lDSmhaMlZ1WTNsSlpDSTZJQ0l6SW4wPSIsCiAgImFjdGl2aXR5TGFuZ3VhZ2UiIDogImVzIgp9",
  "supplements": [],
  "priceLines": [
    {
      "id": "1",
      "description": "Samaná El Limón from 2019-07-23 to 2019-07-23 for 1 pax",
      "retailPrice": {
        "currencyIsoCode": "EUR",
        "value": 393.74
      },
      "commission": null,
      "netPrice": null,
      "type": "OTROS"
    }
  ],
  "total": {
    "retailPrice": {
      "currencyIsoCode": "EUR",
      "value": 393.74
    },
    "netPrice": null,
    "commission": null,
    "offerText": null,
    "beforeOfferPrice": null,
    "offer": false
  },
  "paymentLines": [],
  "cancellationCosts": [],
  "remarks": [
    {
      "type": "INFO",
      "text": "This is a test booking. IT IS NOT VALID."
    }
  ],
  "paymentMethods": []
}

```

# Step 3

In order to confirm the booking you will call the ``/activity/booking`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the provider.

The ``/activity/booking`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.


Sample request:

PUT http://test.easytravelapi.com/rest/yourauthtoken/activity/booking

Request body:

```json

{
  "language": "es",
  "key": "ewogICJkYXRlIiA6IDIwMTkwNzIzLAogICJhY3Rpdml0eSIgOiAiMTU4IiwKICAiY2hpbGRyZW4iIDogMCwKICAiYWR1bHRzIiA6IDEsCiAgInNoaWZ0IiA6ICI3IiwKICAidmFyaWFudCIgOiAiMTY2IiwKICAicGlja3VwIiA6ICJ4IiwKICAibGFuZ3VhZ2UiIDogImVzIiwKICAidG9rZW4iIDogImV5QWlZM0psWVhSbFpDSTZJQ0pHY21rZ1RXRnlJREl5SURFd09qSXlPakk1SUVORlZDQXlNREU1SWl3Z0luVnpaWEpKWkNJNklDSmhaRzFwYmlJc0lDSmhaMlZ1WTNsSlpDSTZJQ0l6SW4wPSIsCiAgImFjdGl2aXR5TGFuZ3VhZ2UiIDogImVzIgp9",
  "captchaToken": "03AOLTBLQvLAiRP4bQUEhoyLPzdtADZaiS7CLWLt_C3PjEicd0T4tRetEgUun-5KlgY8wLqnTIiCVOPOdowiuNkndnf_ssZLZIfGp5feb7yvv5l8nJSxLA3-WVkfkaFQkWAm-gabPCUTX_JrU0LKGy5ibNsVEoYEBWbZMqCRpTDs8RiSfEW3gPxYuPN8o1EYeUrbNMymOBbAZJzovMDu9XIyPVT000wWic6VrJqZZk7HdtSDUcloahcSPJtK-45P-EvuHaV2dAYu8ge2ysuoWVrl2AeKFuKtU8SuVlz4h5PNuGjaUzeIr8LuxL_XgB7xSq5rs_H-vramZlYcq9ONdktlxmlT5x0NFBvQ",
  "supplementIds": null,
  "bookingReference": "190620110437",
  "leadName": "Miguel Pérez Colom",
  "commentsToProvider": "test booking please",
  "roomNumber": null,
  "phoneNumber": "+346296020546",
  "email": "miguelperezcolom@gmail.com"
}

```

Response:

```json

{
  "statusCode": 200,
  "msg": "Booking confirmed ok",
  "systemTime": "2019-06-20T11:04:37.452",
  "bookingId": "203",
  "availableServices": null,
  "paymentUrl": "<form name=f action='https://sis-t.redsys.es:25443/sis/realizarPago' method='post'><input type='hidden' name=Ds_SignatureVersion value='HMAC_SHA256_V1' /><input type='hidden' name=Ds_MerchantParameters value='eyJEU19NRVJDSEFOVF9VUkxLTyI6Imh0dHBzOi8vc2FuYm94MS5xdW90cmF2ZWwuZXUvdHB2L2tvIiwiRFNfTUVSQ0hBTlRfVFJBTlNBQ1RJT05UWVBFIjoiMCIsIkRTX01FUkNIQU5UX0NVUlJFTkNZIjoiOTc4IiwiRFNfTUVSQ0hBTlRfTUVSQ0hBTlRDT0RFIjoiMDc5MTk0NjQzIiwiRFNfTUVSQ0hBTlRfVEVSTUlOQUwiOiIwMDMiLCJEU19NRVJDSEFOVF9VUkxPSyI6Imh0dHBzOi8vc2FuYm94MS5xdW90cmF2ZWwuZXUvdHB2L29rIiwiRFNfTUVSQ0hBTlRfTUVSQ0hBTlRVUkwiOiJodHRwczovL3NhbmJveDEucXVvdHJhdmVsLmV1L3Rwdi9ub3RpZmljYWNpb24vNzEiLCJEU19NRVJDSEFOVF9BTU9VTlQiOiIzOTM3NCIsIkRTX01FUkNIQU5UX09SREVSIjoiMDA3MSJ9' /><input type='hidden' name=Ds_Signature value='L0/yfi2eO3DU/xCASmAzw5awQJu3Q8ICYpxShwCndJs=' /><input type='submit' class='btn btn-primary' value='PAY NOW' /></form>"
}

```