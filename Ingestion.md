The ingestion service is intended for ingesting bookings. The only type of booking which is available at the moment are transfer and hotel bookings, though it will be extended to cover all of the other services (excursion, ticket, ...).

It works like if you were reading and parsing bookings from an excel or csv, and send the parsed lines to the system. It is responsability of the receiving system to map anything and validate the content, so it should eat whatever you sent and react in whatever way.

## Transfer
It's a quite straightforward method.

Just send a list of bookings and they will be ingested by your partner, exactly the same as if they were sent by email.

Possible values for service type:

- SHUTTLE
- PRIVATE
- EXECUTIVE
- SHARED

Possible values for status:

- OK
- CANCELLED
- empty

Example request:

```
curl -X POST "https://test.easytravelapi.com/rest/hereyourtoken/ingestion/transfers" -H "accept: application/json" -H "Content-Type: application/json" -d "[ { \"agencyId\": \"1\", \"agencyReference\": \"656546464\", \"currency\": \"EUR\", \"value\": 12, \"serviceType\": \"SHUTTLE\", \"vehicle\": \"\", \"passengerName\": \"MR TEST\", \"phone\": \"65465464\", \"email\": \"\", \"adults\": 3, \"children\": 0, \"babies\": 0, \"extras\": 0, \"comments\": \"TEST BOOKING\", \"arrivalStatus\": \"OK\", \"arrivalAirport\": \"PMI\", \"arrivalZone\": \"ARENAL\", \"arrivalAddress\": \"HOTEL LAS PALMAS\", \"arrivalFlightDate\": \"2020-06-23\", \"arrivalFlightTime\": \"16:30\", \"arrivalFlightNumber\": \"IB4567\", \"arrivalFlightCompany\": \"\", \"arrivalOriginAirport\": \"MAD\", \"arrivalComments\": \"\", \"arrivalPickupDate\": \"\", \"arrivalPickupTime\": \"\", \"departureStatus\": \"OK\", \"departureAirport\": \"PMI\", \"departureZone\": \"ARENAL\", \"departureAddress\": \"HOTEL LAS PALMAS\", \"departureFlightDate\": \"2020-06-30\", \"departureFlightTime\": \"09:15\", \"departureFlightNumber\": \"AE4568\", \"departureFlightCompany\": \"\", \"departureDestinationAirport\": \"MAD\", \"departureComments\": \"\", \"departurePickupDate\": \"\", \"departurePickupTime\": \"\" }]"
```


```json
[
  {
    "agencyId": "1",
    "agencyReference": "656546464",
    "currency": "EUR",
    "value": 12,
    "serviceType": "SHUTTLE",
    "vehicle": "",
    "passengerName": "MR TEST",
    "phone": "65465464",
    "email": "",
    "adults": 3,
    "children": 0,
    "babies": 0,
    "extras": 0,
    "comments": "TEST BOOKING",
    "arrivalStatus": "OK",
    "arrivalAirport": "PMI",
    "arrivalZone": "ARENAL",
    "arrivalAddress": "HOTEL LAS PALMAS",
    "arrivalFlightDate": "2020-06-23",
    "arrivalFlightTime": "16:30",
    "arrivalFlightNumber": "IB4567",
    "arrivalFlightCompany": "",
    "arrivalOriginAirport": "MAD",
    "arrivalComments": "",
    "arrivalPickupDate": "",
    "arrivalPickupTime": "",
    "departureStatus": "OK",
    "departureAirport": "PMI",
    "departureZone": "ARENAL",
    "departureAddress": "HOTEL LAS PALMAS",
    "departureFlightDate": "2020-06-30",
    "departureFlightTime": "09:15",
    "departureFlightNumber": "AE4568",
    "departureFlightCompany": "",
    "departureDestinationAirport": "MAD",
    "departureComments": "",
    "departurePickupDate": "",
    "departurePickupTime": ""
  }
]
```

Response:

```json
{
  "statusCode": 200,
  "msg": "Ok. 1 transfer requests received.",
  "systemTime": "2020-04-23T15:58:28.768608"
}
```


## Hotel (and transfer)

It's also a quite straightforward method.

Just send a list of bookings and they will be ingested by your partner, exactly the same as if they were sent by email. please notice that you can send as many lines as you need for any booking, in order to create bookings with multiple rooms.

Possible values for service type (like at above):

- SHUTTLE
- PRIVATE
- EXECUTIVE
- SHARED

Possible values for status:

- OK
- CANCELLED
- empty

Example request:

```

curl -X POST "https://test.easytravelapi.com/rest/xxxx/ingestion/hotels" -H "accept: application/json" -H "Content-Type: application/json" -d "{}[ { \"agencyId\": \"69\", \"agencyReference\": \"4564657897\", \"additional\": false, \"currency\": \"EUR\", \"value\": 245.22, \"passengerName\": \"Antònia Galmés\", \"phone\": \"65446464644\", \"email\": \"aaa@bbb.es\", \"adults\": 2, \"children\": 1, \"babies\": 0, \"extras\": 0, \"ages\": \"12\", \"comments\": \"Test 1\", \"hotel\": \"Valparaiso\", \"hotelCountry\": \"ES\", \"hotelDestination\": \"Malllorca\", \"hotelZone\": \"Palma\", \"hotelName\": \"Valparaiso\", \"hotelAddress\": \"\", \"numberOfRooms\": 1, \"room\": \"Double room\", \"board\": \"Half board\", \"serviceType\": \"\", \"vehicle\": \"\", \"arrivalStatus\": \"\", \"arrivalAirport\": \"\", \"arrivalFlightDate\": \"\", \"arrivalFlightTime\": \"\", \"arrivalFlightNumber\": \"\", \"arrivalFlightCompany\": \"\", \"arrivalOriginAirport\": \"\", \"arrivalComments\": \"\", \"arrivalPickupDate\": \"\", \"arrivalPickupTime\": \"\", \"departureStatus\": \"\", \"departureAirport\": \"\", \"departureFlightDate\": \"\", \"departureFlightTime\": \"\", \"departureFlightNumber\": \"\", \"departureFlightCompany\": \"\", \"departureDestinationAirport\": \"\", \"departureComments\": \"\", \"departurePickupDate\": \"\", \"departurePickupTime\": \"\" }]"
```


```json
[
  {
    "agencyId": "69",
    "agencyReference": "4564657897",
    "additional": false,
    "currency": "EUR",
    "value": 245.22,
    "passengerName": "Antònia Galmés",
    "phone": "65446464644",
    "email": "aaa@bbb.es",
    "adults": 2,
    "children": 1,
    "babies": 0,
    "extras": 0,
    "ages": "12",
    "comments": "Test 1",
    "hotel": "Valparaiso",
    "hotelCountry": "ES",
    "hotelDestination": "Malllorca",
    "hotelZone": "Palma",
    "hotelName": "Valparaiso",
    "hotelAddress": "",
    "numberOfRooms": 1,
    "room": "Double room",
    "board": "Half board",
    "serviceType": "",
    "vehicle": "",
    "arrivalStatus": "",
    "arrivalAirport": "",
    "arrivalFlightDate": "",
    "arrivalFlightTime": "",
    "arrivalFlightNumber": "",
    "arrivalFlightCompany": "",
    "arrivalOriginAirport": "",
    "arrivalComments": "",
    "arrivalPickupDate": "",
    "arrivalPickupTime": "",
    "departureStatus": "",
    "departureAirport": "",
    "departureFlightDate": "",
    "departureFlightTime": "",
    "departureFlightNumber": "",
    "departureFlightCompany": "",
    "departureDestinationAirport": "",
    "departureComments": "",
    "departurePickupDate": "",
    "departurePickupTime": ""
  }
]
```

Response:

```json
{
  "statusCode": 200,
  "msg": "Ok. 1 hotel requests received.",
  "systemTime": "2020-04-23T15:58:28.768608"
}
```

