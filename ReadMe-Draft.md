# AllHikes

[Live Site Link](http://all-hikes.herokuapp.com/)

## About
AllHikes is an AllTrails.com clone, on which users can find detailed information about hikes they are interested in, as well as add reviews and photos of hikes they have completed. A given hike page includes information about the hike itself, including any notable features, distance, route type, and a map of the route itself. Users can read, create, edit, and remove reviews about any hike, as well as upload photos to document their experience for others. 

The AllHikes backend is built using the Ruby on Rails framework, a PostgreSQL database, and AWS S3 storage for user-submitted photos. The frontend of the site it built using React and CSS3, with Redux managing the front-end state. The site makes use of the Mapbox GL JS library and Directions API to generate and display the maps of hikes; jQuery's $.ajax() function is used for all AJAX calls on the site.

## Features

### Reviews
These needed to be displayed both on individual hike pages, but also in a user's profile page. In order to minimize repeated code, I create one component for each of these two "feeds", and made them flexible enough to plug in on either page, so that they would pull only the appropriate data, but the presentational component and css would remain the same. 

### Photos
Used same technique as review so that components were not duplicated. Also decided to store these in a separate table in the database, rather than as an association directly on either the hikes or users table. Benefits: I can store metadata for each photo (caption, hike Id, user Id). By storing references to the hike and user along with each photo, I can easily grab the relevant photos depending on the page of the site, and I also don't need to load the photos at all until needed. I.e. when I load a hike page or a user page, I don't need to load the associated hike/user photos, because they aren't stored on those tables. When a user specifically clicks on the tab for the photos, then I can make an ajax call to my photos table to get the relevant data and add it to my front-end state. 