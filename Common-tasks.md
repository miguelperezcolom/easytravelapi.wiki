# Overview

Here we find some general methods that do not fit the other services.

This is the use case diagram for the common tasks:

![sequence diagram for the common tasks](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase005.png)




## Get portfolio

The method `/common/getportfolio`returns our geographical structure.

It is structured as `country --> state --> city --> resources`, though it is not literal. It is just a 3 level hierarchy.

Resources can be hotels, transfer points, car rental offices, ....

Sample rq:

GET  http://test.easytravelapi.com/rest/yourauthtoken/commons/portfolio

Response:

```json

{
  "statusCode": 200,
  "msg": "5654 resouces found",
  "systemTime": "2017-09-19T13:42:32.101",
  "countries": [
    {
      "resourceId": "cou_es",
      "name":{"en":"Spain","it":"Spain","es":"Spain"},
      "urlFriendlyName": "spain",
      "states": [
        {
          "resourceId": "sta_6363",
          name":{"en":"Majorca","it":"Majorca","es":"Majorca"},
          "urlFriendlyName": "majorca",
          "cities": [
            {
              "resourceId": "cty_2843",
              "name": {"es":"Palma"},
              "urlFriendlyName": "palma",
              "resources": [
                {
                  "resourceId": "hot_3764720",
                  "name": {"es":"Hotel Quonext 0"},
                  "type": "hotel",
                  "longitude": "2.629556",
                  "latitude": "39.6359261",
                  "description": {"en":"City hotel. 4 stars","es":"City hotel. 4 stars"
                },

              ]
            }
          ]
        }
      ]
    }
  ]
}

```
## Search Resources

The method `/common/search` is used to search among portfolio resources dynamically

Example rq:

GET
http://test.easytravelapi.com/rest/yourauthtoken/commons/search?language=es&query=hotel

Response:

```json
{  
   "statusCode":200,
   "msg":"",
   "systemTime":"2019-04-11T09:48:50.588",
   "matches":[  
      {  
         "resourceId":"hot-26",
         "name":"Hotel 1",
         "description":"Hotel in Palma de Mallorca (Majorca)",
         "metadata":{  

         }
      }
   ]
}

## Search transfer Points

The method `/common/searchtransferpoints` is used to search among destinations pointslike hotels or airports.

Example rq:

GET
http://test.easytravelapi.com/rest/yourauthtoken/commons/searchtransferpoints?language=es&query=airport

Response:

```json

{  
   "statusCode":200,
   "msg":"",
   "systemTime":"2019-04-11T09:51:52.824",
   "matches":[  
      {  
         "resourceId":"tp-55",
         "name":"Ibiza Airport",
         "description":"Ibiza Airport (Ibiza Airport - Ibiza)",
         "metadata":{  

         }
      }
   ]
}

## Cancel a booking

The method `/common/cancelbooking` is used to cancel a booking.

Example rq:

DELETE http://test.easytravelapi.com/rest/yourauthtoken/commons/booking/654541234

Response:

```json

{
  "statusCode": 200,
  "msg": "Booking has been cancelled",
  "systemTime": "2017-09-19T13:47:23.16"
}

```


## Get bookings

The method `/common/getbookings`is used to get a list of bookings.


Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/commons/bookings?confirmedfrom=20170919

Response:

```json

{
  "statusCode": 200,
  "msg": "120 bookings found.",
  "systemTime": "2017-09-19T13:50:08.03",
  "bookings": [
    {
      "bookingId": "9866230462GGWED76",
      "created": "2017-03-14T23:34:15",
      "createdBy": "MATEU",
      "modified": "2017-03-14T23:34:15",
      "serviceType": "HOTEL",
      "serviceDescription": "Hotel Java",
      "start": "20180106",
      "end": "20180112",
      "status": "CANCELLED",
      "leadName": "Sr Java",
      "retailValue": null,
      "netValue": {
        "currencyIsoCode": "EUR",
        "value": 750.42
      },
      "commissionValue": null,
      "commentsToProvider": null,
      "privateComments": null
    }
  ]
}

```

## Get datasheet

Use this method to get a resource data sheet.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/commons/datasheet/hot-2?language=es

Response:

```json

{
  "statusCode": 200,
  "msg": "Resouce id 171273127 found",
  "systemTime": "2017-09-19T13:53:33.958",
  "values": [
    {
      "key": "name",
      "value": "Hotel Quonext"
    },
    {
      "key": "address",
      "value": "Blaise Pascal s/n, Ed W, 07121"
    },
    {
      "key": "city",
      "value": "Palma de Mallorca"
    },
    {
      "key": "country",
      "value": "Spain"
    },
    {
      "key": "category",
      "value": "4 stars"
    },
    {
      "key": "description",
      "value": "Quonext Turismo es la empresa del grupo Quonext especializada en soluciones..."
    },
    {
      "key": "features/aircondition",
      "value": ""
    },
    {
      "key": "features/elevator",
      "value": ""
    },
    {
      "key": "features/bar",
      "value": ""
    },
    {
      "key": "features/supermarket",
      "value": ""
    },
    {
      "key": "features/telephone",
      "value": ""
    },
    {
      "key": "features/childrenspool",
      "value": ""
    },
    {
      "key": "features/pool",
      "value": ""
    },
    {
      "key": "features/safe",
      "value": ""
    },
    {
      "key": "features/balcony",
      "value": ""
    },
    {
      "key": "features/tv",
      "value": ""
    },
    {
      "key": "features/wifi",
      "value": "Free"
    },
    {
      "key": "features/hairdryer",
      "value": ""
    },
    {
      "key": "distance/center",
      "value": "300 m"
    },
    {
      "key": "distance/airport",
      "value": "25 km"
    },
    {
      "key": "distance/beach",
      "value": "200 m"
    },
    {
      "key": "images/main",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/0?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/1?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/2?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/3?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/4?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/5?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/6?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/7?width=870&height=480&crop=false"
    },
    {
      "key": "images/image",
      "value": "https://hi-cdn.t-rp.co.uk/images/hotels/225146/8?width=870&height=480&crop=false"
    },
    {
      "key": "",
      "value": ""
    },
    {
      "key": "",
      "value": ""
    },
    {
      "key": "",
      "value": ""
    },
    {
      "key": "",
      "value": ""
    }
  ]
}

```


## Get new auth token

Use this method to get a new auth token.

Sample request:

GET http://test.easytravelapi.com/rest/youauthtoken/commons/newtoken

Response:

```
oefvoeoveo3r4ri34br34ir3b4br
```
