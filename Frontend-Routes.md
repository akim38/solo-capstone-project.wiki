
## `/`
For unauthenticated users, this will re-route to /login but for logged in users this page will show the list of questions that have been asked. 

```
GET /
```

## `/login`
This page displays a log in form along with a button for signing up if user does not have an account.

```
GET /login
```

## `/question/:id`

This page displays the question along with context and answers that users may have posted to the question. 

```
GET /question/:id
```


