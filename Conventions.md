There are some general conventions that you will find across the Easytravelapi specification.

# What about SOAP?

We are not delivering wsdls for the easy travel api as soap has been clearly overcome by restful apis.

As we can generate client and server side code from swagger there seems not to be any reason to maintain a soap web service.

Client sdks are provided for java, javascript and .net in order to easy your development.

# Dates

Dates are always in the service locale, and they are of type int. 

The format is YYYYMMDD, so 20180131 means 2018, January 1st.

When we need to include timezone info (e.g. to inform cancellation costs) we use strings in ISO 8601 standard.

The format is YYYYMMDDTHH:mm:ss+hh:mm, so 2017-09-11T17:32:08+02:00 means 2017, September 11th, at 17:32:08 in Spanish time (UTC + 02:00).


# Prices in the responses

You will usually see 3 prices together: retail, net and commission.

Retail is the price that must be shown to the customer.

Net is your cost. The net price.

Commission is your commission well understood. I mean that there will be an invoice for the commission with its VAT.

At least one of retail and net prices will always be present.

Commission is always optional.
 

 