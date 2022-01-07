# User-facing routes

## `/`
This would be the landing page for be both the login and signup forms for Cara
> * `GET /` (would render the form for login or signup
> * `POST /`(would submit the login form or sign up form 

## `/home`
This page displays the ten most recent questions, answers, and upvotes, as well as a navigation bar with logout buttons Each question has an update and delete button if it belongs to the currently logged in user.
> * `GET /home`
> * `POST /questions`
> * `DELETE /questions/:id`

## `/questions`
This page displays a form with which a logged in user can draft a new Question, as well as a navigation bar with login/signup or logout buttons
> * `GET /questions`
> * `POST /questions`

## `/questions/:id`
This page displays individual questions with associated comments, as well as a navigation bar with our logout button. If the logged in user owns the questions, this page also displays an update and delete button. Logged in users can post comments to questions. The logged in owners of those comments can update or delete them.
> * `GET /questions/:id`
> * `POST /questions/:id/comments`
> * `DELETE /comments/:id`
