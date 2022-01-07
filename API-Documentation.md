# API-Routes
This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Questions
> * A logged in user may delete one of their own questions, removing it from the list of visible questions without causing a refresh/redirect.
  > * `DELETE /api/questions/:id`

## Answers
> * A logged in user may delete one of their own answers, removing it from the list of visible answers without causing a refresh/redirect.
  > * `DELETE /api/answers/:id`

## Comments
> * A logged in user may delete one of their own comments, removing it from the list of visible comments without causing a refresh/redirect.
  > * `DELETE /api/comments/:id`
