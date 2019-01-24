## The Stanford Daily Authors Plugin

### Get Authors List
Returns a list of authors (author ID, name, and profile image) in each section (e.g., "News", "Opinions").

* **URL:** `/authors`
* **Method:** `GET`
* **URL Params:** None
* **Data Params:** None
* **Example:** https://www.stanforddaily.com/wp-json/tsd/v1/authors

### Get Author Info
Returns an author's information including author ID, name, email, cover image, funny image, profile image, blurb, hometown, time at daily, tap order, dining hall, study spot, find you, section.

* **URL:** `/authors/:id`
* **Method:** `GET`
* **URL Params:** `id=[integer]`
* **Data Params:** None
* **Example:** https://www.stanforddaily.com/wp-json/tsd/v1/authors/1001827

## The Stanford Daily - Locations

### Get Locations List
Returns a list of locations (name, aliases, description, coordinates, tag slug, number of articles).

* **URL:** `/locations`
* **Method:** `GET`
* **URL Params:** None
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations

### Get Location Info
Returns articles (three articles per `page`) related to a location.

* **URL:** `/locations/info/:name/:page`
* **Method:** `GET`
* **URL Params:** `name=[string]` (a location's code name), `page=[integer]`
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations/info/haas_center/1

### Search Locations
Returns a list of locations relevant to the searched words.

* **URL:** `/locations/search/:text`
* **Method:** `GET`
* **URL Params:** `text=[string]` (may include anything including white spaces)
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations/search/Memorial%20Church

### Search Coordinates
Returns a list of locations within the input radius (in miles) of the input coordinates.

* **URL:** `/locations/coordinates/:lat,:long/:radius`
* **Method:** `GET`
* **URL Params:** `lat=[decimal]`, `lat=[decimal]`, `radius=[positive decimal]` (in miles)
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations/coordinates/37.425608,-122.170691/0.3