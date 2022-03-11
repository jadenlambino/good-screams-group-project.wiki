# API-Routes
This web app uses the following API routes to dynamically update the page while the user navigates the site.

## MyLIsts
* A logged in user may delete and add movies to their personal lists without causing a refresh/redirect.
>* DELETE /api/mylists/:id

* A logged in use can create a new lists through a popup within the page and once the required fields are completed, it should be reflected within the list of lists.
>* POST /api/mylists

## Reviews
* A logged in user may edit and delete their own reviews and it would dynamically update or remove it from the list of reviews without causing a refresh/redirect.
>* DELETE /reviews
>* PATCH /reviews

