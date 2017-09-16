# About



EasyTravelApi is a REST web services specification for travel agencies to interoperate.



At the moment it covers hotel, transfer and activities (e.g. excursions and tickets) booking workflow.



It also covers channel manager access.



# Motivation



There are 2 other open specifications for travel agencies: OTA (Open Travel Alliance) and Caval (formerly owned by Fundación Bit, now by Viajes Urbis).



While OTA only provides the messages Caval is SOAP based.



OTA only provides the schemas for the messages while no wsdl is provided. Also, OTA is too open so it is not actually an standard. Every one that claims to implement OTA is in fact implementing his own version of OTA. 



Caval ownership has been lately transferred to Viajes Urbis, so for me it is not a reliable specification any more.



So, in this situation it seemed it worthed to create a new open specification with the following features:



- open

- REST



# Current status



Currently I am working on the 0.1.5 version.

I think it is functionally correct and complete, though I think some slight changes will happen during the next months.



# Available resources


The specification (the REST version of it) is available at [https://swaggerhub.com/apis/miguelperezcolom/easytravelapi/0.1.5](https://swaggerhub.com/apis/miguelperezcolom/easytravelapi/0.1.5).


You can get the yaml file at [http://test.easytravelapi.com/easytravelapi/rest/swagger.yaml](http://test.easytravelapi.com/easytravelapi/rest/swagger.yaml).

You can also get the wadl at [http://test.easytravelapi.com/easytravelapi/rest/application.wadl](http://test.easytravelapi.com/easytravelapi/rest/application.wadl).


There is be a working test url at [http://test.easytravelapi.com](http://test.easytravelapi.com) so you can play and test by yourself how it works.

Also some demo websites are available at http://demo.easytravelapi.com/. They will be useful if you aim to build a server implementing the easy travel api.


I will soon publish the wsdls, if you prefer to work with SOAP.


# Available services



At the moment you will find services for the following services:



- common

- hotel booking

- transfer booking

- activity booking

- channel manager



Later I will add more services.


# Test the API

There is a public mock of the specification at [http://test.easytravelapi.com](http://test.easytravelapi.com).

You can use this mock to play with the specification using Postman, Soap-ui, curl or whatever method you like more.

Remember you can also test the specification at swagger's page.


I have already given urls of the wadl and yaml files if you want to import them in tools like soap-ui or postman.


# Ownership



I am currently the only commiter for this specification, so I suppose I am the owner.



Anyway, it will be public so anyone can use it. I must study yet which license best fits this public ownership.



Please feel free to join the project.



# License



As said, I must study which license model best fits the project. The idea is to make it as open as possible.



Perhaps the Beerware model.



# Contribute



Please contact me if you want to join the project. Everyone is welcome.

