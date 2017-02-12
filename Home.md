The project is built with node.js in the backend and react in the frontend.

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

#### More details (also possible to analyze from server.js):

The server goes through the data/-folder and finds files matching the groups; `history`, `members` and `sponsors`. Each of the groups has a year starting from 2016. It is possible to change the years to check in server.js. The server will now find `history.2016.yml` and parse it to `/api/v1/history/2016` in JSON-format.

#### Sections given by the API

More sections may be provided for further development, but currently, these exists:
 - history
 - members
 - sponsors

To add section you will need to add .yml-files with a section name. It does not need each year specified. The format is:
`/data/{section}.{year}.yml`

Finishing up you will need to add a section to `server.js` where the others are specified (currently close to bottom).

#### Queries to the API

Finding data from each section for every year:
```
GET /api/v1/{section}
```

Finding spesific data from spesific year:
```
GET /api/v1/{section}/{year}
```


## App

This is the application. All the files from this folder are bundled into `dist/bundle.js` with webpack with entry point in `app/index.tsx`. The entry point is the start of the app where all the routing is happening.

#### Routes:

The website uses `app/components/App.tsx` as root component. It contains the template with the Header, Footer and a place to inject the children specified in the `app/index.tsx` routes:

<pre>
/* => App childrens => {
  / => <b>FrontPage</b>
  /blog => <b>BlogPage</b>
  /blog/tags(/:tags) => <b>BlogPage</b>
  /blog/:post => <b>BlogPage</b>
  /drones => <b>DronePage</b>
  /team => <b>TeamPage</b>
  /team/:year => <b>TeamPage</b>
  /join => <b>JoinPage</b>
  /sponsors => <b>SponsorPage</b>
  /sponsors/:year => <b>SponsorPage</b>
  /about => <b>AboutPage</b>
}
</pre>

 - `FrontPage` is the default route when no path is specified.
 - `BlogPage` will handle the URL from `/blog/...` and show all posts or a single post based on the URL.
 - `DronePage` is the show page for the drones created in Ascend NTNU.
 - `TeamPage` displays the teams and each role in the group.
 - `JoinPage` has info on how to apply to the team.
 - `SponsorPage` is a hidden page just showing the sponsor component.
 - `AboutPage` shows a timeline and more info about the group.

## Data

## Images

## Posts

## Styles

## Typings