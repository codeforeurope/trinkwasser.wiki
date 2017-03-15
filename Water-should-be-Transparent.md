# Transparent X, Water, Clarity, Transparency (working title wanted)

## Intro
Water, is essential to life. Water should be accessible to anyone [1](http://www.un.org/sustainabledevelopment/water-and-sanitation/) but there is a lot unclear about water. And it is getting harder for the general public to be informed about water. In some countries in Europe, tap water quality is an issue. In some countries, tap water is fine, but big companies tell you that bottled water is better [2](https://www.youtube.com/watch?v=oR_KXZZc13U).

We have decided to start working on a project that will give us; but more important, regular people, more transparency, insight and knowledge about water.

For this we are building forth on the "Trinkwasser" project that originates from Code For Germany (City of Heilbron and City of Mannheim) and has been adapted in a concept by Code For Ireland named "What's in My water"

## What we want to build
1. A generic, scalable (data)model with an API to hold all information about:
   * Water nutritiants
   * Quality
   * Vendors
   * Waterwork operators
   * Areas of Operation for tapwater
   * Pumping stations
   * And so on
2. A viewer where you can get insight on water and the ingredients and that allows you to compare tap with bottled, tap with tap (in other countries) regarding nutriatiants, quality and cost and that will answer questions like: I am on vacation/travel, can I drink from the tap?

## Our infrastructure
- We are setting up a prototype for the API in nodejs using swagger, mongoose/mongodb
- Reuse of the client that has been created for "Trinkwasser" and "What's in my water" this client is written in html/css/javascript with jquery/d3.js
- We use grunt to compile the client and have a variety of importers for different sources that needs to be enhanced

## What we need
- mongoose/mongodb skills
- translators (We are using transifex and translate static html while compiling the client)
- Ideas
- Frontend/UX savvy people
- Nodejs/API developers
- General thinkers/developers that want to help set up the general/scalable API
- General thinkers/developers that want to make sure a common user gets the right experience
- People that want to learn

[1] [http://www.un.org/sustainabledevelopment/water-and-sanitation/](http://www.un.org/sustainabledevelopment/water-and-sanitation/)

[2] [https://www.youtube.com/watch?v=oR_KXZZc13U](https://www.youtube.com/watch?v=oR_KXZZc13U)
