The project is built with node.js in backend and react in frontend.

# Structure

Let's go through the structure:

 - [api](#api)
 - [app](#app)
 - [data](#data)
 - [images](#images)
 - [posts](#posts)
 - [styles](#styles)
 - [typings](#typings)

## API

The API is static and built when the node server (server.js) starts. It will find .yml-files in the data/-folder and generate .json files for the public to read.

#### More details (Can also read server.js):

The server goes through the data/-folder and finds files matching the groups; `history`, `members` and `sponsors`. Each of the groups has a year starting from 2016. It is possible to change the years to check in server.js. The server will now find `history.2016.yml` and parse it to `/api/v1/history/2016` in JSON-format.

Finding data from each section for every year:
```
GET /api/v1/{section}
```

Finding spesific data from spesific year:
```
GET /api/v1/{section}/{year}
```


## App

## Data

## Images

## Posts

## Styles

## Typings