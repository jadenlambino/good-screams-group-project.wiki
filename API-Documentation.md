# API-Routes
This web app uses the following API routes to dynamically update the page while the user navigates the site.

## MyLists
* A logged in user may delete and add movies to their personal lists without causing a refresh/redirect.
>* DELETE /api/mylists/:id
>* POST /api/mylists/new
>* GET /mylists/:id
>* PATCH /mylists/:id

## Reviews
* A logged in user may edit and delete their own reviews and it would dynamically update or remove it from the list of reviews without causing a refresh/redirect.
>* POST /reviews
>* DELETE /reviews
>* PATCH /reviews

## Search bar
* We are communicating to our API to return what logged in users search for in the search bar. 
>* POST /search

## Movies 
* The movies dynamically render onto the users webpage in real time.
>* POST /movies
>* DELETE /movies

