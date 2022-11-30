# Backend Routes

## HTML
+ `GET` / - `StaticPagesController#root`

## API Endpoints

### users
+ `GET /api/users` - display user info
+ `POST /api/users` - Sign up

### session

+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### questions

+ `GET /api/questions` - returns relevant questions (filtered by data/params)
+ `GET /api/questions/:id` - returns question
+ `POST /api/questions` - creates a question
+ `PATCH /api/questions/:id` - edit a question
+ `DELETE /api/questions/:id` - remove a question

### answers

+ `GET /api/answers` - returns relevant answers (filtered by data/params)
+ `GET /api/answers/:id` - returns answer
+ `POST /api/answers` - creates a answer
+ `PATCH /api/answers/:id` - edit a answer
+ `DELETE /api/answers/:id` - remove a answer

### votes

+ `POST /api/votes` - create/assign vote value



