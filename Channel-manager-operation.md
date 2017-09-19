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

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/channel/granted

Response:

```json

{
  "statusCode": 200,
  "msg": "10 hotels found",
  "systemTime": "2017-09-19T14:58:05.709",
  "grantedHotels": [
    {
      "hotelId": "hot_3420",
      "hotelName": "Hotel Quonext-0",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3421",
      "hotelName": "Hotel Quonext-1",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3422",
      "hotelName": "Hotel Quonext-2",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3423",
      "hotelName": "Hotel Quonext-3",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3424",
      "hotelName": "Hotel Quonext-4",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3425",
      "hotelName": "Hotel Quonext-5",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3426",
      "hotelName": "Hotel Quonext-6",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3427",
      "hotelName": "Hotel Quonext-7",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3428",
      "hotelName": "Hotel Quonext-8",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    },
    {
      "hotelId": "hot_3429",
      "hotelName": "Hotel Quonext-9",
      "roomIds": [
        {
          "id": "SUI_2AD_FB",
          "description": "Suite room occupied by 2 adults in full board"
        }
      ]
    }
  ]
}

```


# Update

Use this method to update prices, allotment and stop sales.

Sample request:

PUT http://test.easytravelapi.com/rest/yourauthtoken/channel/hotel/inventory

Request body:

```json

{
  "operations": [
    {
      "hotelId": "ho-1245",
      "roomId": "DBL-HB",
      "action": "SETPRICE",
      "startDate": 20180510,
      "endDate": 20180515,
      "newValue": "3.15EUR"
    },
    {
      "hotelId": "ho-1245",
      "roomId": "DBL-FB",
      "action": "CLOSE",
      "startDate": 20180302,
      "endDate": 20180320,
      "newValue": ""
    }
  ]
}

```

Response:

```json

{
  "statusCode": 200,
  "msg": "Done",
  "systemTime": "2017-09-19T15:00:50.258"
}

```


# Download bookings

Use this method to download the bookings.

Please refer to your partner to guess if bookings automatically become confirmed or if you need to use the `confirm` method to accept / reject them.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/channel/roominglist?confirmedfrom=20170921

Response:

```json

{
  "statusCode": 200,
  "msg": "120 bookings found.",
  "systemTime": "2017-09-19T15:03:00.418",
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
      "privateComments": null,
      "stays": [
        {
          "start": 20180106,
          "end": 20180112,
          "roomId": "DBL",
          "roomName": "Double",
          "boardBasisId": "HB",
          "boardBasisName": "Half board",
          "numberOfRooms": 1,
          "paxPerRoom": 2,
          "ages": null
        }
      ]
    }
  ]
}

```


# Confirm bookings

Use it to confirm or reject the bookings, if your partner asks to.


Sample request:

POST http://test.easytravelapi.com/rest/yourauthtoken/channel/confirm

Request body:

```json

{
  "serviceConfirmations": [
    {
      "bookingId": "54564654654",
      "confirmed": false,
      "comments": "Hotel closed"
    },
    {
      "bookingId": "545642622",
      "confirmed": true,
      "comments": "Confirmed ok"
    }
  ]
}

```

Response:

```json

{
  "statusCode": 200,
  "msg": "Done",
  "systemTime": "2017-09-19T15:06:55.688"
}

```