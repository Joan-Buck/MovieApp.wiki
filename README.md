## CinemAddict

[Check it out here](https://movie-app-aa.herokuapp.com/users/signup)


### Description

CinemAddict is a clone of GoodReads for movies. Overall, users can create an account. Once signed in, users can track movies they watch or want to watch on their lists, as well as review movies.

### Structure

#### Back end
The app was built in JavaScript, using Express for the backend and a postgreSQL database to store data. The backend utilizes some API requests with RESTful endpoints, as well as traditional HTML requests. 

#### Front end
The front end is built using JavaScript, Pug templates for HTML, and CSS.

### Features

#### User Authorization
The app utilizes the bcrypt library for secure password hashing. Upon signing in, a user's password is compared with the hashed password stored in the database and upon approval, the user's session is persisted.


#### Movies
All site visitors can view movies on the home page. Movies are stored in the database, and are not accessible as editable features to users. Each movie has a detail page that contains information on the movie, as well as the functionality for users to read or write reviews, and add a movie to their lists.

#### Reviews
Users can dynamically add a review to an individual movie or delete their review.

#### Lists
Each user has 2 built in lists, 'Watched' and 'To Watch'. They also have the ability to add custom lists to organize their movies. 

### Future Features

#### Ratings
In the future, users will be able to rate movies, as well as see how other users have rated a movie.

#### Tags
User will be able to sort for movies based on tags, such as genre or user rating.

