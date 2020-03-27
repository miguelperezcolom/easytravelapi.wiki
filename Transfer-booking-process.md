# Overview

The transfer booking process is a 3 steps task.

This is the use case diagram for the transfer booking process:

![sequence diagram for the transfer booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/usecase002.png)

And this is the sequence diagram for the transfer booking process:

![sequence diagram for the transfer booking process](https://github.com/miguelperezcolom/easytravelapi/raw/master/doc/images/sequence001.png)



# Step 1

First you ask for available transfers by calling the ``/transfer/getavailable`` method. This method will return a list of available transfers according to your request (origin and destination, dates and occupation).

For each price you will get a ``key``.

The ``key`` identifies that price (transfer type and vehicle) and you will use it in the following steps.


Once you have chosen a price and got your key you will go to step 2.


Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/transfer/available?from=tp-1234&to=tp-1114&pax=3&ages=5&bikes=1&incomingdate=20180601&outgoingdate=20180615

Response:

```json

{
  "statusCode": 200,
  "msg": "3 transfers found. It consumed 24 ms in the server.",
  "systemTime": "2020-03-27T08:09:25.472056",
  "labels": [
    {
      "id": "1",
      "name": "costa"
    }
  ],
  "minPrice": 1,
  "maxPrice": 1000,
  "availableTransfers": [
    {
      "key": "iwgfwe7t23ygdfywenuqlwefhwe",
      "type": "SHUTTLE",
      "vehicle": "Shuttle bus",
      "description": "Shuttle transfer from PMI airport",
      "image": "https://www.oregonexpressshuttle.com/wp-content/uploads/2017/05/DSC_4191.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 8,
        "net": 6.8,
        "offer": true,
        "offerText": "Special 30% off",
        "beforeOffer": 58
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlwefhwe",
      "type": "SHUTTLE",
      "vehicle": "Shuttle bus",
      "description": "Shuttle transfer from Palma port",
      "image": "https://www.oregonexpressshuttle.com/wp-content/uploads/2017/05/DSC_4191.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 1,
        "net": 0.85,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlweedewfhwe",
      "type": "PRIVATE",
      "vehicle": "TAXI 1-4",
      "description": "Private taxi from PMI airport",
      "image": "https://www.aeropuertomadrid-barajas.com/images/madrid-taxi.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 3,
        "net": 2.55,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlweedewfhwe",
      "type": "PRIVATE",
      "vehicle": "TAXI 1-4",
      "description": "Private taxi from Palma port",
      "image": "https://www.aeropuertomadrid-barajas.com/images/madrid-taxi.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 6,
        "net": 5.1,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "egfoerf8etrf834b34f6",
      "type": "LUXURY",
      "vehicle": "MB1-4",
      "description": "Mercedes Benz limousine w/chofer from PMI airport",
      "image": "https://caranddriver.ru/wp-content/uploads/2017/03/Mercedes-Benz-V-Class-0-800x445.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 3,
        "net": 2.55,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "egfoerf8etrf834b34f6",
      "type": "LUXURY",
      "vehicle": "MB1-4",
      "description": "Mercedes Benz limousine w/chofer from Palma port",
      "image": "https://caranddriver.ru/wp-content/uploads/2017/03/Mercedes-Benz-V-Class-0-800x445.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 8,
        "net": 6.8,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    }
  ]
}


```


# Step 2

In step 2 you will get extra info for that price.

Bu calling the ``/transfer/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.


Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/transfer/pricedetails/wfwe98fwe8f7h2332eriobigdsdfc

Response:

```json
{
  "statusCode": 200,
  "msg": "3 transfers found. It consumed 24 ms in the server.",
  "systemTime": "2020-03-27T08:09:25.472056",
  "labels": [
    {
      "id": "1",
      "name": "costa"
    }
  ],
  "minPrice": 1,
  "maxPrice": 1000,
  "availableTransfers": [
    {
      "key": "iwgfwe7t23ygdfywenuqlwefhwe",
      "type": "SHUTTLE",
      "vehicle": "Shuttle bus",
      "description": "Shuttle transfer from PMI airport",
      "image": "https://www.oregonexpressshuttle.com/wp-content/uploads/2017/05/DSC_4191.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 8,
        "net": 6.8,
        "offer": true,
        "offerText": "Special 30% off",
        "beforeOffer": 58
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlwefhwe",
      "type": "SHUTTLE",
      "vehicle": "Shuttle bus",
      "description": "Shuttle transfer from Palma port",
      "image": "https://www.oregonexpressshuttle.com/wp-content/uploads/2017/05/DSC_4191.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 1,
        "net": 0.85,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlweedewfhwe",
      "type": "PRIVATE",
      "vehicle": "TAXI 1-4",
      "description": "Private taxi from PMI airport",
      "image": "https://www.aeropuertomadrid-barajas.com/images/madrid-taxi.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 3,
        "net": 2.55,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "iwgfwe7t23ygdfywenuqlweedewfhwe",
      "type": "PRIVATE",
      "vehicle": "TAXI 1-4",
      "description": "Private taxi from Palma port",
      "image": "https://www.aeropuertomadrid-barajas.com/images/madrid-taxi.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 6,
        "net": 5.1,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "egfoerf8etrf834b34f6",
      "type": "LUXURY",
      "vehicle": "MB1-4",
      "description": "Mercedes Benz limousine w/chofer from PMI airport",
      "image": "https://caranddriver.ru/wp-content/uploads/2017/03/Mercedes-Benz-V-Class-0-800x445.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 3,
        "net": 2.55,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    },
    {
      "key": "egfoerf8etrf834b34f6",
      "type": "LUXURY",
      "vehicle": "MB1-4",
      "description": "Mercedes Benz limousine w/chofer from Palma port",
      "image": "https://caranddriver.ru/wp-content/uploads/2017/03/Mercedes-Benz-V-Class-0-800x445.jpg",
      "total": {
        "currencyIsoCode": "EUR",
        "retail": 8,
        "net": 6.8,
        "offer": false,
        "offerText": null,
        "beforeOffer": 0
      },
      "offer": false,
      "offerText": null,
      "onRequest": false,
      "onRequestText": null,
      "nonRefundable": false
    }
  ]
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
    "coupon": "PROMO23636",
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
  "fileId": null,
  "availableServices": [
    "hotel",
    "circuito",
    "excursion"
  ],
  "paymentUrl": "<form name=f action='https://localhost:8080' method='post'><input type='hidden' name=amount value='100'> </form>"
}

```
