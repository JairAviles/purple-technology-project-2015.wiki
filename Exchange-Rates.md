## API

The exchange-rates api is [available](http://purple-technology-project-2015.herokuapp.com/) for consuming. According to the development design, the URL base can be called as follow:

  + ~/ - Greeting response

  + ~/USD?toCurrency=[value] - Base currency receives required Currency value (3 chars value) from the white list (USD, EUR, CZK, GBP, JPY, MXN, BRL)

  + ~/USD?toCurrency=[value]&amount=[value] - amount parameter is a optional and is defined as number type. Default value is 1

|_Resources_|_Post_|_GET_|_PUT_|_DELETE_|
|---------|---|---|---|---|
| ~/  |Error 400 |  Responses greetings object with HTTP code 200 | Error 400  |  Error 400 |
| ~/exchange-rates/  | Error 400  | Redirects to ~/exchange-rates/USD |  Error 400 |  Error 400 |
|~/exchange-rates/USD    | Error 400   |  Responses result object with HTTP code 400 |  Error 400  |  Error 400  |
|~/exchange-rates/USD?toCurrency=value{&amount=value}    | Error 400   |  Responses result object with HTTP code 200 |  Error 400  |  Error 400  |

It returns value from [openexchangerates](https://openexchangerates.org/) api. For development pursposes, this project set api id as **0bde6c73f7754a0da05461c28e769000**, thus, open exchange rates npm module is a dependency. In addition, money and q modules are also included due to the facility of coding for api calling logic.

You will recieve a JSON format object with the following structure:

````
{
 "baseCurrency":
    {"fromCurrency":"USD", //Always setted to base currency which is USD
     "amount":[value]}, // Default value is 1
 "toCurrency":
    {"toCurrency":[value], // 3 char digit code of Currency to converse
     "amountRate":[value]} // amount Rate after doing exchange rate
}
````

## Installation

Please, select any [available releases](https://github.com/JairAviles/purple-technology-project-2015/releases) and download source code. Feel free also to fork or clone the [latest](https://github.com/JairAviles/purple-technology-project-2015) master branch code source available.

Go to your source directory `$ cd [your source code directory]` and install dependencies using npm as following `npm install`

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
#Use a valid currency for exchange rate, toCurrency parameter is required
$ curl http://0.0.0.0:3000/exchange-rates/USD?toCurrency=EUR -i
#Amount parameter is optional
$ curl http://0.0.0.0:3000/exchange-rates/USD?toCurrency=GBP&amount=100 -i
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
#Requesting default route without toCurrency parameter
$ curl http://0.0.0.0:3000/exchange-rates/USD -i
#Requesting any other method type from GET
$ curl -X POST http://0.0.0.0:3000/exchange-rates -H "Content-type text/plain" -d "Something" -i
$ curl -X DELETE http://0.0.0.0:3000/exchange-rates/USD -i
$ curl -X PUT -d amount=value -d toCurrency=value http://0.0.0.0:300
#Requesting a not included toCurrency in the list
$ curl http://0.0.0.0:x3000/exchange-rates/USD?toCurrency=MXN -i
````

Using any other REST client such as [Postman](https://chrome.google.com/webstore/detail/postman-rest-client/fdmmgilgnpjigdojojpjoooidkmcomcm) is welcome!