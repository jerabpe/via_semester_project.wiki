# What 2 Watch application
This is a web app showing the best coming out movies and their trailers using [TheMovieDatabase API](https://developers.themoviedb.org/) and [YouTube API](https://developers.google.com/youtube/v3) and allows user to register and create watchlists of those movies.

The idea was to create very simple app that shows just small number of recent movies, so the user don't have to go through too many. And it always shows the most recent, so everytime you come, you might get some new suggestions of what to watch.

## Technologies used
* Server - Spring Boot, H2 database
* Client - HTML, JS, Bootstrap

## Develompent steps
* Find and test the public APIs and create API keys
* create and test backend
* create and test frontend
* dockerize

## Target audience
The application can interest anyone, who likes watching movies and needs new tips on what to watch.

## Competitors
This app cannot compete with big sites like IMDB, but because of its simplicity it might attract users, who do not want to be overwhelmed with all the content of big sites.

### Links:
[API](https://github.com/jerabpe/via_semester_project/blob/main/server/src/main/resources/openapi.yaml)

[Docker HUB](https://hub.docker.com/r/jerabpe/via-w2w)

### Deployment:
Deployed on DigitalOcean using docker image from Docker HUB.

Unfortunatelly the communication did not work :( so it is not currently running.

[API](https://octopus-app-4tjze.ondigitalocean.app/swagger-ui/index.html?url=../openapi.json)

[APP](https://octopus-app-4tjze.ondigitalocean.app/app)
