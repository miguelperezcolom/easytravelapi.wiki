There are some general conventions that you will find across the Easytravelapi specification.

# REST style

We decided to include the authentication info inside the messages.

This is a design decision as from our experience it leads to an easier maintenance and bug debugging.

So, all methods are called by using normal http POST requests and the urls are not strict REST style.

Anyway, we think that the resultant API is a better api in terms os development and operation.

> Añadir ejemplo sencillo

# What about SOAP?

> explicar que hay wsdls disponibles (dar urls) pero que no los incentivamos
> para que el api no sea difusa y centrarnos en el mecanismo más extendido y comprendido actualmente (REST)

> queda bajo su responsabilidad crear el cliente o servidor a partir de los wsdls. No lo enseñamos aquí

# Dates

Dates are always in the service locale, and they are of type int. 

The format is YYYYMMDD, so 20180131 means 2018, January 1st.

When we need to include timezone info (e.g. to inform cancellation costs) we use strings in ISO 8601 standard.

The format is YYYYMMDDTHH:mm:ss+hh:mm, so 2017-09-11T17:32:08+02:00 means 2017, September 11th, at 17:32:08 in Spanish time (UTC + 02:00).


 