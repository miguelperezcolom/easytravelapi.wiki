# Overview

So you want to send requests to a server which implements the easy travel api.

There are several options to do it.

We will review them in the following chapters.


# 3 options

I think the best option would be to use one of the publicly available sdks.

They are available for java, javascript and .net at their main repositories: maven, npm and nuget.
They are available at the main public repositories (maven, nuget and nodejs).

On the other hand, if you are not developing in java/.net/javascript or if you do not want to use the public artifacts you can create your own client or server by generating the code from swagger.

And finally, as the last option, you can handle the requests and responses by yourself. At the end it is just json over http.


## Option 1. Use the public sdks

At the moment there are artifacts availables in the main public repositories for java, .net and javascipt.

You will use one or another depending on which technology you are using.


### Java

Just add the maven dependency

```xml
        <dependency>
            <groupId>org.easytravelapi</groupId>
            <artifactId>easytravelapi-swagger-java-client</artifactId>
            <version>0.1.10</version>
        </dependency>
```

And use it

```java
        DefaultApi apiInstance = new DefaultApi();

        apiInstance.getApiClient()
            .setBasePath("http://test.easytravelapi.com/easytravelapi/rest");

        String authtoken = "kfivurefy89rewqpwerhw";
        String key = "wiufhewdfbwe9f7dwheuf298323923";
        try {
            GetTransferPriceDetailsRS response 
                           = api.getTransferPriceDetails(authtoken, key);
            System.out.println(response);
        } catch (ApiException e) {
            System.err.println("Exception when calling DefaultApi#bookActivity");
            e.printStackTrace();
        }
```

### Javascript

You can install the sdk with npm

```
npm install easytravelapi --save
```

And use it:

```javascript
var EasyTravelApi = require('easytravelapi');

var api = new EasyTravelApi.DefaultApi()

var authtoken = "authtoken_example"; // {String} Auth token provided by your partner, and possibly renewed by using the /commons/newtoken method

var opts = { 
  'body': new EasyTravelApi.BookActivityRQ() // {BookActivityRQ} 
};

var callback = function(error, data, response) {
  if (error) {
    console.error(error);
  } else {
    console.log('API called successfully. Returned data: ' + data);
  }
};
api.bookActivity(authtoken, opts, callback);

```

### .Net

> explicar como añadir el sdk utilizando nuget y como utilizarlo


## Option 2. Use swagger to generate the client code

You can visit https://app.swaggerhub.com/apis/miguelperezcolom/easytravelapi/0.1.9 and generate the client code.

You can choose among a lot of technologies.

You will download a zip containing you client side code and instructions about how to use it.

## Option 3. Handle json over http

At the end we are just sending and receiving json on http.

You are always able to guess the urls and json messages at the swagger page (or soap-ui or postman) of the api and ask for the urls by yourself.



# Test your client

There is a mock server which you can use to test your client code.

Here you have a sample url for this mock service:

http://test.easytravelapi.com/rest/yourauthtokenhere/channel/granted

