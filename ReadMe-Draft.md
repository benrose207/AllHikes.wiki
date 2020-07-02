# AllHikes

[Live Site Link](http://all-hikes.herokuapp.com/)

## About
AllHikes is an AllTrails.com clone, on which users can find detailed information about hikes they are interested in, as well as add reviews and photos of hikes they have completed. A given hike page includes information about the hike itself, including any notable features, distance, route type, and a map of the route itself. Users can read, create, edit, and remove reviews about any hike, as well as upload photos to document their experience for others. 

The AllHikes backend is built using the Ruby on Rails framework, a PostgreSQL database, and AWS S3 storage for user-submitted photos. The frontend of the site it built using React and CSS3, with Redux managing the front-end state. The site makes use of the Mapbox GL JS library and Directions API to generate and display the maps of hikes; jQuery's $.ajax() function is used for all AJAX calls on the site.

## Features

### Re-usable Reviews and Photos components
These needed to be displayed both on individual hike pages, but also in a user's profile page. In order to minimize repeated code, I create one component for each of these two "feeds", and made them flexible enough to plug in on either page, so that they would pull only the appropriate data, but the presentational component and css would remain the same.


### Photos Storage
AllHikes allows users to upload individual or multiple photos for any given hike. These photos are then displayed on the hike page, and are also accessible within a user's profile, where they can see all the photos they have uploaded to the site. This flexibility presented an initial challenge when designing the database schema for this project, as the AWS photos could not simply be stored as direct relationship to an individual table. To solve this, I created a separate table in the database specifically to store each image uploaded to the site. This design also only allows 1 photo to be associated with each row in the photos table, which means that relevant metadata can easily be stored for each photo (e.g. captions), and selections of photos can be queried easily by referencing the foreign keys for hikes and users. Additionally, because the photos are directly associated with a hike or a user, I can initially load hike pages and user profiles without including any of the more taxing photo loading until the user specifically clicks on the tab to display photos. Separating the concerns into different tables and storage ultimately allows the pages to be more performant, more detailed data to be stored, and photo components to be re-used more easily across the site. 