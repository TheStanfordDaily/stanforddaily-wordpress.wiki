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