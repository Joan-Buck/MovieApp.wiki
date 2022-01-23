# User-facing Routes
## /users/signin
### This page displays a signin form
    * GET /signin
    * POST /signin

## /users/signup  
### This page displays a signup form
    * GET /signup
    * POST /signup

## / 
### This page displays the home page
    * GET /

## /movies/:id
### This page displays the movie detail page
    * GET /movies/:id

### API Routes: A logged in user can create and delete reviews without causing the page to refresh.
    * GET /movies/:movieId/addReview
    * POST /api/movies/:movieId
    * DELETE /reviews/:reviewId/delete

## /my-lists/
### This page displays a user's movie lists
    * GET /my-lists

## /my-lists/:id
### This page displays a user's specific movie list so a user can view their lists or delete a list
    * GET /
    * GET /:id
    * POST /my-lists/:id/delete
  
## /my-lists/new
### This page displays movie lists so a user can add a new movie list
    * GET /my-lists/new
    * POST /my-lists
    * GET /add-to-list
    * GET /add-movie/:movieId
    * POST /:myListId/movies/:movieId


