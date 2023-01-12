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

## Limitations
There is a limitiation because of YT API daily quotas, if they are exceeded the app cannot load trailers and won't work properly.

But unless it is restarted many times it should not matter because all the trailers are stored in DB so the YT API does not have to be called every time.

### Links:
[API](https://github.com/jerabpe/via_semester_project/blob/main/server/src/main/resources/openapi.yaml)

[Docker HUB](https://hub.docker.com/r/jerabpe/via-w2w)

### Deployment:
Deployed on DigitalOcean using docker image from Docker HUB.

Unfortunatelly the communication did not work :( so it is not currently running.

[API](https://whale-app-pbk6b.ondigitalocean.app/swagger-ui/index.html?url=../openapi.json)

[APP](https://whale-app-pbk6b.ondigitalocean.app/app)

to run locally

docker run jerabpe/via-w2w