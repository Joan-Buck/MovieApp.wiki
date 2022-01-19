## Users
  ### Sign Up
  * As an unregistered user, I want to be able to sign up for the website via a sign-up form, so I can use the site's functionality.

      - [ ] A link/button appears in the navigation for Sign Up when not already signed in
      - [ ] When clicking the link/button the user is redirected to a sign up form.
      - [ ] After filling out the form and clicking a Submit button an account is created. 
      - [ ] If the form has errors upon submission, the errors are displayed back to the user and the form is re-rendered with fields filled with the user's previous input
      - [ ] The user is redirected to the home page.
      - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in.

 ### Sign In
  * As an unauthorized user, I want to be able to sign into my account, so that I can access the site's functionality specific to my account

       - [ ] A link/button appears in the navigation for Sign In when not already signed in
       - [ ] When clicking the link/button the user is redirected to a sign in form requiring email and password, potentially a pop up sign in
       - [ ] After filling out the sign-in form with email and password and clicking a sign in button the user is logged in
       - [ ] If the user mistypes their sign in or sign in information doesn't match the database of users, a error message will be rendered and the sign-in form will be re-rendered
       - [ ] The user is redirected to their account's home page
       - [ ] The navigation bar now displays a 'log out' button so the user knows they are logged in

 ### Demo User
  * As an unregistered user and unauthorized user, I would like to be able to sign in as a demo user, so that I can explore the site's functionality without signing up 

       - [ ] A demo user login button is clearly visible on both the /signup and /sign-in pages


 ## Movies / User Homepage
### View Movies
  * As an unauthorized and unlogged in user, I can view all movies and their associated reviews on the homepage
       - [ ] All movies and average ratings(optional) will display on the home page
  * As an unauthorized and unlogged in user, I can click on a movie and be redirected to the movie's individual page
       - [ ] Movie information will display on /movies/:id page    
  
 ## Movies / Details
### View Movie Details
  * As an unauthorized and unlogged in user, I can view all individual movies and their associated information(reviews, ratings)
       - [ ] Each /movies/:id page will have an add to list button to tempt users to sign up or sign in
  * As a logged in user, I can view movie details and edit reviews and lists
       - [ ] Each movie has an button to add movie to a list or create a new list   

 ## Movie Lists
### Create Movie Lists
  * As a logged in user, I would like to be able to create custom named movie lists, so that I can organize my movies in unique ways

       - [ ] In addition to the 2 built in movie lists ("watched" and "to watch"), users can select to "add new list" and use the input field to specify a custom movie list name

 ## Movie Lists
### Read Movie Lists
  * As a logged in user, I would like to be able to view my movie lists, so that I can understand my watch history and what I plan to watch

       - [ ] Users can view their movie lists on their /my-list page
       - [ ] Each movie list links to a new page that renders all the movies and associated data specific to that movie list
       - [ ] Each movie in a list links to the movie details page /movies/:id

 ## Movie Lists
### Update Movie Lists
  * As a logged in user, I would like to be able to remove movies from my movie lists, so that I can organize my movie lists

       - [ ] Users can delete movies from a watch list
       - [ ] Each movie in a watch list has a remove from watch list button that when clicked removes the button from the watch list


 ## Movie Lists
### Delete Movie Lists
  * As a logged in user, I would like to be able to delete my movie lists, so that I can organize my movies

       - [ ] Movie lists have a delete button
       - [ ] Once the delete button is clicked, that movie list is removed from the user's movie lists
       - [ ] Optional dynamic feature to remove movie list from page immediately


 ## Reviews - all review functionality is API
### Create Reviews
  * As a registered user, I would like to be able to write a review for a specific movie, so that I can share my thoughts on recently watched movies.

       - [ ] Each movie has a review button that renders a form
       - [ ] The form has an input for user review title, review content and a submit button
       - [ ] When the submit button is clicked the review is added to the movie's reviews 
       - [ ] user can only add 1 review per movie 

### Read Reviews
  * All users are able to read reviews for a specific movie, so that they can decide if they want to watch the movie or add it to the movie list.
       
       - [ ] Each movie has a reviews sections (/movies/:id) that lists all the reviews associated with that movie, including username associated with review

### Update Reviews
  * As a logged in and authorized user, I would like to be able to edit reviews that I've written, so that I can make adjustments to my reviews if I change my mind on a movie

       - [ ] The reviews section of a movies/:id page has an edit button on reviews associated with the authorized user's id

### Delete Reviews 
  * As a logged in and authorized user, I would like to be able to delete reviews that I've written, so that I can get rid of reviews that I know longer want public.

       - [ ] The reviews section of a movies/:id page has a delete button associated with the authorized user's id
       - [ ] Upon clicking the delete button, the review is removed from the page

 ## Ratings - optional 4th MVP, dynamic
### Create Ratings
  * As a logged user, I would like to be able to add a rating to a movie, so that I can share my thoughts on recently watched movies.

       - [ ] Each individual movie page has a 5 star rating option
       - [ ] Users can select their rating by clicking the desired number of stars
       - [ ] Users can only rate a movie once

### Read Ratings
  * As a logged in and authorized user, I would like to be able to see ratings for a specific movie, so that I can decide if I want to watch the movie or add it to my movie list

       - [ ] Each movie has an average rating that displays on its page (/movies/:id) and possibly homepage

### Update Ratings
  * As a logged in and authorized user, I would like to be able to edit ratings that I've given, so that I can make adjustments if I change my mind on a movie

       - [ ] The ratings section of a movies/:id page can be edited 

### Delete Ratings - TBD 
  * As a logged in and authorized user, I would like to be able to delete ratings that I've given, so that I can get rid of ratings that I know longer want public.

       - [ ] The ratings section of a movies/:id page can be deleted 






