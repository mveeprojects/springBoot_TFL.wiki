**To do:**
* Retrieve latest results on startup instead of post-constructor api call
* Replace bar chart on line history searches to historical average of each type of line status per day
* Manual searches should not be persisted
* Move common navbar code to separate html file and reference where required
* Bug - connecting to local mongo instance from docker container 
    * see branch feature/docker-compose-app-and-mongo-containers
    * issue ongoing, notes added in docker-compose.yml file on branch
* Wiremock (mock API response from TFL)
* Statistics on times most prone to line issues for each line according to mongo results
* Overground
* National Rail
* Boris bikes
* Refresh tables asynchronously (do not refresh entire page!)

**Done:**
* Mongo
* Gatling
* Graphs

