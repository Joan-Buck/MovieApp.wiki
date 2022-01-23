# API Routes
  * This web app uses the following API routes to dynamically update the page to improve user experience on certain features.

## Reviews
  ### A logged in user can create and delete reviews without causing the page to refresh.
    * POST /:movieId/addReview
    * DELETE /reviews/:reviewId/delete


## Ratings - feature coming soon
  ### A logged in user can create, edit, and delete (TBD) ratings without causing the page to refresh.
    * POST /api/ratings/
    * PUT /api/ratings/:ratingId
    * DELETE /api/ratings/:ratingId (TBD)



