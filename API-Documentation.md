# API Routes 

This web app uses the following API routes. 

## Auth 
* `GET /api/auth`
* `POST /api/auth/login`
* `GET /api/auth/logout`
* `POST /api/auth/signup`

## Questions 
* `GET /api/questions/`
* `GET /api/questions/:questionId`
* `POST /api/questions/`
* `PUT /api/questions/:questionId`
* `DELETE /api/questions/:questionId`

## Answers 
* `GET /api/answers`
* `GET /api/questions/:questionId/answers`
  * get answers to a specific question
* `POST /api/questions/:questionId/answers`
  * post answer to a specific question
* `GET /api/answers/:answerId`
* `PUT /api/answers/:answerId`
* `DELETE /api/answers/:answerId`



