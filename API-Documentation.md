# API Routes
## User Auth
  * A logged out user that is already signed up will be able to login
    * `POST /api/session`
  * A logged in user will be able to logout
    * `DELETE /api/session`
  * A new user will be able to signup
    * `POST /api/users`
  * A logged in users status will persist on refresh and navigating away
    * `GET /api/session`
## Beers
  * A logged in user may create a new beer adding to the visible list of beers without a refresh/redirect.
    * `POST /api/beers`
  * A logged in user may edit a beer in their profile
    * `PUT /api/beers/:id`
  * A logged in user may delete a beer in their profile
    * `DELETE /api/beers/:id`
  * A logged in user can see all of their beers, and others
    * `GET /api/beers`

## Reviews
  * A logged in user may create a new review for a beer
    * `POST /api/beers/:id/reviews`
  * A logged in user may edit a review for a beer
    * `PUT /api/beers/:id/reviews/:id`
  * A logged in user may delete a review for a beer
     * `DELETE /api/beers/:id/reviews/:id`
  * A logged in user may see a listing of reviews,
    * `GET /api/reviews`

## Events
  * A logged in user may create a new event for their profile
    * `POST /api/events`
  * A logged in user may edit an event in their profile
    * `PUT /api/events/:id`
  * A logged in user may delete an event in their profile
    * `DELETE /api/events/:id`
  * A logged in user may see a listing of their events,
    * `GET /api/events`

## Images
  * A logged in user may add a new image to their profile or beer
    * `POST /api/images`
  * A logged in user may edit an image they uploaded
    * `PUT /api/images/:id`
  * A logged in user may delete an image they uploaded
    * `DELETE /api/images:id`
