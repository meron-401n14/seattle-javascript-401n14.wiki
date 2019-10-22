
# Express
Express is a dependency used to start up a server application
We have to use package.json file to define our dependencies.
In order to start up your server.js file express needs to be defined such as:
var express = require('express'); var app = express(); var port = process.env.PORT || 8080;
# Express Router
It is a mini express application that allows you to connect different routes on your page.