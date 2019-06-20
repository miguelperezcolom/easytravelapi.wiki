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

> comprobar si también debemos aceptar el hotel como parámetro.
> El nº de pax lo dejamos para más adelante?

So, for each activity you will get a list of available dates that fit your holidays interval.

> comprobar si desglosamos modalidades y orígenes

For each date you will get a ``key``.

The ``key`` identifies that price (activity + date) and you will use it in the following steps.


Once you have chosen a price and got your key you will go to step 2.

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
      {  
         "activityId":"exc-163",
         "name":"Super Saona",
         "description":"impetus aliquip ornatus suspendisse laudem est vituperata conceptam saperet qualisque fabulas massa dui quot placerat partiendo quem atomorum menandri falli necessitatibus maiorum in",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":153.99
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
      {  
         "activityId":"exc-167",
         "name":"Viva Safari",
         "description":"per repudiare blandit amet conceptam cum atomorum sea meliore constituam a maecenas erroribus definiebas mauris sanctus adversarium eruditi qui duis id rutrum salutatus",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":872.32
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
      {  
         "activityId":"exc-169",
         "name":"Blue Caribe Catamaran",
         "description":"sociis no inani adipiscing eos potenti feugiat tortor dignissim consequat taciti sit pellentesque conclusionemque autem unum qui fames ei quas constituto doming",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":267.37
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
         "activityId":"exc-170",
         "name":"Horseback Riding at “Cueva de Chico”",
         "description":"blandit facilisi fabellas rhoncus integer bibendum tamquam natum eros primis aliquet aliquip reprehendunt volutpat iisque qui evertitur neglegentur viderer dissentiunt",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":216.45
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
         "activityId":"exc-173",
         "name":"Bayahibe Snorkeling",
         "description":"nihil blandit civibus tractatos veritus tibique conubia consequat libero dis delenit quidam pretium dictas luctus mus nullam quot tacimates tacimates constituto sonet hendrerit ocurreret atomorum vim adolescens alia dapibus",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":444.96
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
      {  
         "activityId":"exc-174",
         "name":"Saona Exclusive",
         "description":"postea facilisi patrioque primis utroque electram odio suavitate ancillae urna appetere gubergren electram suscipit postulant legimus solum corrumpit quo sale",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":194.13
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"1",
               "name":"Ocio"
            }
         ]
      },
      {  
         "activityId":"exc-155",
         "name":"Horseback Riding to Padre Nuestro",
         "description":"bibendum lobortis quam iusto ultrices conceptam in alterum viderer agam sagittis numquam magnis voluptatibus quas evertitur omnesque nec massa rhoncus suscipiantur invenire fastidii egestas ante facilis vocibus",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":440.65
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
      {  
         "activityId":"exc-156",
         "name":"Ziplines Adventure",
         "description":"doctus varius cetero veniam iuvaret nec sociosqu suscipiantur potenti discere brute laoreet lacus mea decore sapientem potenti malorum at et fermentum quo",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":737.16
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"1",
               "name":"Ocio"
            }
         ]
      },
      {  
         "activityId":"exc-157",
         "name":"Crazy Wheels – Quad & Buggy",
         "description":"sociis interdum inimicus convallis torquent sadipscing fastidii dis doming hendrerit eloquentiam utroque nec singulis quisque ocurreret eum deserunt praesent veniam",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":953.51
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"5",
               "name":"Emociones fuertes"
            }
         ]
      },
      {  
         "activityId":"exc-161",
         "name":"Dominibus Chavón",
         "description":"doming sententiae dicant tempor imperdiet honestatis congue eum qui ipsum id oporteat volutpat dignissim solum instructior signiferumque dicunt egestas hinc vero omittantur in omittantur putent ornare",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":29.82
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"1",
               "name":"Ocio"
            }
         ]
      },
      {  
         "activityId":"exc-162",
         "name":"Saona Combo",
         "description":"impetus fuisset intellegat consequat vix falli per vis atomorum his graece morbi tincidunt ipsum consectetur habitasse accommodare vivendo voluptatibus detraxit luctus et aperiri veri dapibus cubilia dictas",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":802.32
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"5",
               "name":"Emociones fuertes"
            }
         ]
      },
      {  
         "activityId":"exc-164",
         "name":"Santo Domingo City Tour",
         "description":"inceptos persius porttitor ultrices dapibus tritani malorum semper est libero salutatus porro sollicitudin dicunt fringilla te luptatum tellus periculis persius appareat nisl fugit vivendo pharetra fugit",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":93.01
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
      {  
         "activityId":"exc-165",
         "name":"Deep Sea Fishing",
         "description":"nec possit viderer montes malesuada fusce eripuit ferri theophrastus potenti doctus urbanitas corrumpit moderatius ullamcorper commune veniam ad sem populo praesent suas",
         "image":"http://www.exploreviva.com/wp-content/uploads/2017/07/exc-saonasup.jpg",
         "bestDeal":{  
            "retailPrice":{  
               "currencyIsoCode":"EUR",
               "value":634.17
            },
            "netPrice":null,
            "commission":null,
            "offerText":null,
            "beforeOfferPrice":null,
            "offer":false
         },
         "labels":[  
            {  
               "id":"2",
               "name":"Caribe"
            }
         ]
      },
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

By calling the ``/activity/pricedetails`` method and passing the key as parameter you will get the cancellations costs and some remarks.


Now that you know the cancellation costs you can go to step 3 and confirm the booking.

Sample request:

GET http://test.easytravelapi.com/rest/yourauthtoken/activity/pricedetails/wedwedfwe987fe87f9we

Response:

```json

{
  "statusCode": 200,
  "msg": "Price details",
  "systemTime": "2017-09-19T14:51:42.645",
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
        "value": 400
      },
      "gmttime": "2018-07-01T12:00:00"
    }
  ],
  "remarks": [
    {
      "type": "IMPORTANT",
      "text": "This service must be paid in 24 hors. Otherwise it will be automatically cancelled."
    },
    {
      "type": "WARNING",
      "text": "You must present the voucher that you will receive by email, after payment."
    },
    {
      "type": "INFO",
      "text": "Have a nice day"
    }
  ]
}

```

# Step 3

In order to confirm the booking you will call the ``/activity/confirm`` method and you will pass the price ``key`` that we got at the availability step and that we have already used to get the extra info and some more parameters like the lead name and client comments for the provider.

The ``/activity/confirm`` method will return a booking id.

You will be able to use the booking id to later cancel the booking if needed.


Sample request:

PUT http://test.easytravelapi.com/rest/yourauthtoken/activity/booking

Request body:

```json

{
  "key": "wiudwueidyiwedw89ed23eg23e23",
  "leadName": "MR TEST",
  "commentsToProvider": "THIS IS A TEST",
  "privateComments": "VIP"
}

```

Response:

```json

{
  "statusCode": 200,
  "msg": "Booking confirmed ok",
  "systemTime": "2017-09-19T14:54:14.939",
  "bookingId": "5643135431"
}

```