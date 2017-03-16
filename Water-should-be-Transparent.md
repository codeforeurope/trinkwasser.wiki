![What's in my Water?](http://codeforireland.com/wordpress/wp-content/uploads/2014/04/water-v2-wide.jpg)
# Transparent Water #

## Intro #

Water is essential to life. It should be accessible to anyone [[1](http://www.un.org/sustainabledevelopment/water-and-sanitation/)] but there is a this is lot unclear about water. And it is getting harder for the general public to be informed about water. In some countries in Europe, tap water quality is an issue. In some countries, tap water is fine, but big companies tell you that bottled water is better.[[2](https://www.youtube.com/watch?v=oR_KXZZc13U)]

The project _What's in my Water_ has been in progress at Code for Ireland for a while now, but we are now moving it to a European level. It will provide more transparency, insight and knowledge about water. We are building on the [_Was steckt in meinem Leitungswasser?_](http://codefor.de/projekte/2014-03-22-hn-trinkwasser) project that originates from Code for Germany (City of Heilbronn and City of Mannheim).

## What we want to build #

* A generic, scalable (data)model with an API to hold all information about:
* Water nutritiants
* Quality
* Vendors
* Waterwork operators
* Areas of Operation for tapwater
* Pumping stations
* And so on
* A viewer where you can get insight into water and its 'ingredients', one which allows you to compare tap with bottled, tap with tap (in other countries) regarding nutrients, quality and cost and that will answer questions like: I am on vacation / travel, can I drink from the tap?

## Our infrastructure #

* We are setting up a prototype for the API in nodejs using swagger, mongoose / mongodb.
* Reuse of the client that has been created for _Trinkwasser_ and _What's in my Water_; this client is written in HTML / CSS / Javascript with jquery / d3.js.
* We use grunt to compile the client and have a variety of importers for different sources that needs to be enhanced.

## What we need #

* Mongoose / mongodb skills
* Translators (we are using transifex and translate static html while compiling the client)
* Ideas
* Frontend- / UX-savvy people
* Nodejs / API developers
* General thinkers / developers that want to help set up the general / scalable API
* General thinkers / developers that want to make sure common users get the right experience
* People that want to learn