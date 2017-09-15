# About

Authentication is worth a separate chapter in our manual.

It has been hard to find the best solution to leverage security and easy of use but, thanks to my friend Esteve Lladó, I think we have found a nice and convenient solution.


# The authentication token

The solution is to use an authentication token.

It travels inside the url of every request. No http basic authentication is needed.

So, the authentication token is present in every url like below

http\://test.easytravelapi.com/easytravelapi/rest/**HERE_THE_AUTHENTICATION_TOKEN**/channel/granted

The authentication token must first be provided by your patner.

Later, as often as you want, you can renew the authentication token by calling the `/{authtoken}/commons/newtoken` method.

This way you can use always the same token or you can change it as often as you need. It is up to you to decide how often you need to change the token.

When you change the token the old one will remain active for at least 1 hour so you will be able to manage both tokens (the old one and the new one) during some time. This way you have enough time to propagate the change among your servers without getting annoying unauthorized access errors.

I think this will be enough to keep your calls secure.

> Please note that the provider can validate the customer ips to protect the access to the `/{authtoken}/commons/newtoken` method.
> Or to the whole api ;)


Esteve suggested to use https://jwt.io/ to generate the tokens (if you are serving the api). I think it is a very good solution.






