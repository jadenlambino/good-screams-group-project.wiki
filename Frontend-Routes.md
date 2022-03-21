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
This page displays when the user first accesses the website. It displays the navigation bar, footer, and a small description of the website with a button that prompts the user to enter the website through our user authentication system.
* GET /

## /home 
This is the page that displays after a user is registered and authenticated. This page allows for users to see recommendations based on their favorite genres displayed on the side.

# Other Routes

## /mylists
This page displays the various lists that are owned by the logged in user. There is also a button displayed that allows users to create a new list. It displays the default list "Want To Watch" and users can change the list and it will update dynamically.
* GET /mylists
* POST /mylists

## /movies
This page displays all movies contained in the database.
* GET /movies

## /movies/:id
This page displays the information about a specific movie. There should be an add button in order to add the movie to a list. The reviews of the movie should also be shown here. 
* GET /movies/:id
* POST /movies/:id
* PATCH /movies/:id
* DELETE /movies/:id