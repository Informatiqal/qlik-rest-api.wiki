The package itself can be used from both environments (NodeJS and Browser).

The only difference is that from within the browser we cant use `https.Agent` and because of this certificates authentication is not possible (in general probably its not a good idea to use certificates in web app)
