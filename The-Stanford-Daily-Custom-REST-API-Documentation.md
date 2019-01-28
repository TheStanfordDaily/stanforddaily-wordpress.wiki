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

### Get Locations List & Info
Returns a list of locations (ID, name, aliases, description, coordinates, tag slug, number of articles), and returns articles (three articles per `page`) related to a location.

* **URL:** `/locations`
* **Method:** `GET`
* **URL Params:**
  * **Optional**: `id=[integer]` (a location's ID), `page=[integer]`
* **Data Params:** None
* **Example:**
  * http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations
  * http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations?id=1
  * http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations?id=2&page=3

### Search Locations
Returns a list of locations relevant to the searched words.

* **URL:** `/locations_search`
* **Method:** `GET`
* **URL Params:** `q=[string]` (may include anything including white spaces)
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations_search?q=Memorial%20Church

### Search Coordinates
Returns a list of locations within the input radius (in miles) of the input coordinates.

* **URL:** `/locations/coordinates/:lat,:long/:radius`
* **Method:** `GET`
* **URL Params:** `lat=[decimal]`, `lat=[decimal]`, `radius=[positive decimal]` (in miles)
* **Data Params:** None
* **Example:** http://stanforddaily2.staging.wpengine.com/wp-json/tsd/v1/locations/coordinates/37.425608,-122.170691/0.3