# User-facing Routes

## `/`
### This page is the splash page that displays a navigation bar with links to login, signup, and demo login
  * Will also display a listing of current reviews of beers and photos if any
  * Login and signup form modals will display on this page when activated
    * `GET /`
    * `POST /`

## `/profile/:id`
### This is the main profile page that will display the username, brewery name, recent beers, reviews, and photos
  * The user will be able to upload pictures, and edit profile info on this page
    * `GET /profile/:id`
    * `POST /profile/:id`

## `/beers`
### This will display the 10 most recent beers and all of their info. Will have a search function to display those matching the criteria
  * The user will be able to browse the beers uploaded to the site, post, edit and delete reviews.
    * `GET /beers`
    * `POST /beers`
    * `DELETE /beers`

   


