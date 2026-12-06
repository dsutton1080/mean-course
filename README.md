# mean-course

A full-stack **MEAN** (MongoDB, Express, Angular, Node.js) social posting app.
Users sign up, log in and create posts with an image; anyone can browse the
paginated feed, and only a post's author can edit or delete it.

I built it while working through a MEAN-stack course, then deployed it to AWS.

## Features

- **Authentication**: sign-up and login with bcrypt-hashed passwords and JWTs
  that expire after an hour. An Angular HTTP interceptor attaches the token,
  and a route guard protects the create and edit pages.
- **Authorization**: the API only lets a post's creator edit or delete it.
- **Posts with images**: reactive form with a custom async MIME-type validator
  and image preview; Multer handles the upload on the server.
- **Pagination**: server-side paging with `skip`/`limit`, driven by an Angular
  Material paginator.
- **Error handling**: a global HTTP interceptor shows API errors in a Material
  dialog.
- **Lazy loading**: the auth pages live in a lazily loaded Angular module.

## Stack

| | |
|---|---|
| Front end | Angular 15, Angular Material, RxJS |
| Back end | Node.js, Express, Multer, jsonwebtoken, bcrypt |
| Database | MongoDB Atlas via Mongoose (with `mongoose-unique-validator`) |
| Hosting | AWS Elastic Beanstalk (API) |

## Branches

The app is deployed two ways, on two branches:

- **`two-app-setup`**: the Angular app and the Express API are deployed
  separately.
- **`one-app-setup`**: Express serves the built Angular app and the API from a
  single server.

## Running locally

Requires Node.js and a MongoDB Atlas cluster.

```bash
npm install
cp nodemon.example.json nodemon.json   # then fill in your own values
npm run start:server                   # API on http://localhost:3000
npm start                              # Angular app on http://localhost:4200
```

To point the front end at the local API, set `apiUrl` in
`src/environments/environment.ts` to `http://localhost:3000/api`.

## API

| Method | Route | Auth |
|---|---|---|
| `POST` | `/api/user/signup` | |
| `POST` | `/api/user/login` | |
| `GET` | `/api/posts?pagesize=&page=` | |
| `GET` | `/api/posts/:id` | |
| `POST` | `/api/posts` | JWT |
| `PUT` | `/api/posts/:id` | JWT, creator only |
| `DELETE` | `/api/posts/:id` | JWT, creator only |
