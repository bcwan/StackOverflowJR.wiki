# Backend Routes

## HTML
 * `GET /StaticPagesController #root`

## API Endpoints
## `users`
 * `GET /api/users` - returns information about their reputation and descriptions 
 * `POST /api/users` - sign up
 * `PATCH /api/users` - updates an user's credentials

## `session`
 * `POST /api/session` - login
 * `DELETE /api/session` - logout

## `questions`
 * `GET /api/questions` - returns index of questions
 * `GET /api/questions/:id` - returns a particular question
 * `POST /api/questions` - creates a question
 * `PATCH /api/questions/:id` - updates a question based on id
 * `DELETE /api/questions/:id` - deletes a questions

## `reputations`
 * `POST /api/questions/:id/reputations` - increase a question's reputation
 * `DELETE /api/questions/:id/reputations` - decrease a question's repuation