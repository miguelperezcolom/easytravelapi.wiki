# About

The former proposal for authentication put a token or api key inside the url and stated the mechanisms to get and refresh that token/api key. Something like `/{authtoken|apikey}/commons/newtoken`. 

The motivation for that was about being able to just copy-paste the url for testing a request and also for easily identifying the caller in the server logs. However this does not make sense as per today. You can easily test any api using many different ways (e.g. postman, curl or, as I use to do lately, just create a `.http` file in your IntelliJ).

The authentication mechanism should not be part of the specification, hence I remove this chapter. Just use the authentication mechanism you prefer ;)





