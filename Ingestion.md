The ingestion service is intended for ingesting bookings. The only type of booking which is available at the moment are transfer bookings, though it will be extended to cover all of the other services (hotel, excursion, ticket, ...)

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
curl -X POST "https://test.easytravelapi.com/rest/hereyourtoken/ingestion/transfers" -H "accept: application/json" -H "Content-Type: application/json" -d "{}[ { \"agencyId\": \"1\", \"agencyReference\": \"656546464\", \"currency\": \"EUR\", \"value\": 12, \"serviceType\": \"SHUTTLE\", \"vehicle\": \"\", \"passengerName\": \"MR TEST\", \"phone\": \"65465464\", \"email\": \"\", \"adults\": 3, \"children\": 0, \"babies\": 0, \"extras\": 0, \"comments\": \"TEST BOOKING\", \"arrivalStatus\": \"OK\", \"arrivalAirport\": \"PMI\", \"arrivalZone\": \"ARENAL\", \"arrivalAddress\": \"HOTEL LAS PALMAS\", \"arrivalFlightDate\": \"2020-06-23\", \"arrivalFlightTime\": \"16:30\", \"arrivalFlightNumber\": \"IB4567\", \"arrivalFlightCompany\": \"\", \"arrivalOriginAirport\": \"MAD\", \"arrivalComments\": \"\", \"arrivalPickupDate\": \"\", \"arrivalPickupTime\": \"\", \"departureStatus\": \"OK\", \"departureAirport\": \"PMI\", \"departureZone\": \"ARENAL\", \"departureAddress\": \"HOTEL LAS PALMAS\", \"departureFlightDate\": \"2020-06-30\", \"departureFlightTime\": \"09:15\", \"departureFlightNumber\": \"AE4568\", \"departureFlightCompany\": \"\", \"departureDestinationAirport\": \"MAD\", \"departureComments\": \"\", \"departurePickupDate\": \"\", \"departurePickupTime\": \"\" }]"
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
