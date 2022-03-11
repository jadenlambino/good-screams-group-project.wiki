# User-facing routes

## /login
### Log in page
This page displays a log in form
* GET /login
* POST /login

## /signup
### Sign up page
This page displays a signup form
* GET /signup
* POST /signup

## /
This page displays the different types of genres with a certain amount of movies within each category. It also would displays a navigation bar containing the search bar, login button OR logout button. 
* GET /

## /mylists
This page displays the various lists that are owned by the logged in user. There is also a button displayed that allows users to create a new list.
* GET /mylists
* POST /mylists

## /mylists/:id
This page displays a list specified by id. There would be a dropdown menu displayed in order to edit and delete the list if the user owns the list.
* DELETE /mylists/:id
* PATCH /mylists/:id

## /movies
This page displays all movies contained in the database.
* GET /movies

## /movies/:id
This page displays the information about a specific movie. There should be an add button in order to add the movie to a list. The reviews of the movie should also be shown here. 
* GET /movies/:id
* POST /movies/:id
* PATCH /movies/:id
* DELETE /movies/:id

## /reviews/new
This page contains a form in which users can create a new review. There should be an add button which allows users to submit the review after filling in the required field. There should also be a button which allows the user to exit out of the form and be redirected back to the movie page.
* GET /reviews/new
* POST /reviews/new

## /searchresults
This page displays the movies that fit the criteria of the search query.
* GET /searchresults