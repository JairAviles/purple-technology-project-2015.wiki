# Log History

Here you can find the log history for each issue I have raised during the timeline for the development of this project and significant comments related to take into account as well. 

### Issue No. 2
[API first structure](https://github.com/JairAviles/purple-technology-project-2015/issues/2) Type: enhancement.
* Created RC1 version using plain JS. this is the latest version at master branch and currently deployed on production
  * Rename routes.js to api.js
    * Implement logic of open-exchange-rates api call
    * Implement validation for method types 
    * Moved to route/ 
  * Create config.js which config object that contains
    * Enviroment variables definition
    * Black list for valid currencies
    * Moved to config/ 
  * [BUG] Making unit test, when (re)starting up a server and retriving reply by handling getExchangeRate function, usually got a null response from oxr.latest at first call due to the fact callback executed within function still not finished. The previous behaviour is handled with a try-catch block on getExhcangeRate, is not a matter to consider a lot because api response well after first call, but have not figure out yet how to avoid it after trying with promises. Thinking to test another API third party just for prove the above statement.
   ![API call Bug](https://github.com/JairAviles/purple-technology-project-2015/blob/add/exchange-rates/images/issue_2_image_2.png)
* Changes merged and commited in 'master' branch

### Issue No. 1
[Hapijs framework sample](https://github.com/JairAviles/purple-technology-project-2015/issues/1). Type: enhancement.
  * Created a basic structure as following:
    * index.js - main file
    * server.js - Server definition and methods
    * routes.js - Routing and validation definition
  * All replies are in json format
  * Not sure if bad request from wrong parameters values should shown as follow (UPDATE. This concern was solved by commiting and closing issue 2)
    ![Bad Request](https://github.com/JairAviles/purple-technology-project-2015/blob/add/exchange-rates/exchange-rates/images/issue_1_image_1.png)
* Changes commited in 'add/exchange-rates' branch