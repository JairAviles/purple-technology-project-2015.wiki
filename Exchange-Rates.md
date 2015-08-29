## Installation

Please, select any [available releases](https://github.com/JairAviles/purple-technology-project-2015/releases) and download source code. Feel free also to fork or clone the [latest](https://github.com/JairAviles/purple-technology-project-2015) master branch code source available.

Go to your source directory `$ cd [your source code directory]` and install dependecies using npm as followin `npm install`

## Production deployed

The latest master code version was deployed on Heroku. Please access to [purple-technology-project-2015.herokuapp.com](http://purple-technology-project-2015.herokuapp.com/)

## Running at local

You can either run in a single process or using a demon process such as [nodemon](https://www.npmjs.com/package/nodemon) or [supervisor](https://www.npmjs.com/package/supervisor) in your command bash line.

````
#Single process
node

#With nodemon takes by default entry point
nodemon

#With supervisor
supervisor index.js
````
To stop service on local just tap `CTRL + C` in your command bash line.

## Sending Requests

Consuming the current REST API will be valid for the following URL:

````
$ http://0.0.0.0:3000/  --> Response the greeting

$ http://0.0.0.0:3000/exchange-rates/USD&toCurrency=[value] -> Request the latest exchange rate from base currency (USD) to required parameter toCurrency from the white list (EUR, USD, GBP, CZK, JPY)

$ http://0.0.0.0:3000/exchange-rates/USD&toCurrency=[value]&amount=100 -> amount parameter is optional. Default value is 1.
````
## Unit Test
Could try the following test by using `curl`command and -i parameter for including the HTTP-header in the output.

#### 200 Tests
````
# Welcome response
$ curl http://0.0.0.0:3000 -i
#Default api route
$ curl http://0.0.0.0:x3000/exchange-rates/USD -i
#Use a valid currency for exchange rate, toCurrency parameter is required
$ curl http://0.0.0.0:x3000/exchange-rates/USD?toCurrency=EUR -i
#Amount parameter is optional
$ curl http://0.0.0.0:x3000/exchange-rates/USD?toCurrency=GBP&amount=100 -i
````
#### 302 Tests
````
#Requesting paths that redirect to default location
$ curl http://0.0.0.0:3000/exchange-rates -i
$ curl http://0.0.0.0:x3000/exchange-rates/ -i
````
#### 400 Tests
````
#Requesting a not defined route
$ curl http://0.0.0.0:3000/some-odd-route -i
#Requesting any other method type from GET
$ curl -X POST http://0.0.0.0:3000/exchange-rates -H "Content-type text/plain" -d "Something" -i
$ curl -X DELETE http://0.0.0.0:3000/exchange-rates/USD -i
$ curl -X PUT -d amount=value -d toCurrency=value http://0.0.0.0:300
#Requesting a not included toCurrency in the list
$ curl http://0.0.0.0:x3000/exchange-rates/USD?toCurrency=MXN -i
````

Using any other REST client such as [Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm) is welcome!