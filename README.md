# Koodi Works

A course platform built with the MERN stack. Visitors can browse courses and read about the teachers, and an admin app is used to add, edit and delete courses.

## Structure

The code is in `web-project3/`:

| Folder | What it is |
| --- | --- |
| `client/` | React app for visitors |
| `Admin/` | React app for managing courses |
| `server/` | Express API backed by MongoDB |

**Front end:** React 17, Redux, React Router, Material-UI, Bootstrap
**Back end:** Node.js, Express, Mongoose, JSON Web Tokens, bcrypt

## API

| Method | Route | Purpose |
| --- | --- | --- |
| POST | `/user/register` | Create an account |
| POST | `/user/login` | Log in |
| POST | `/user/refresh_token` | Get a new access token |
| GET | `/user/information` | Current user, requires a token |
| GET | `/user/logout` | Log out |
| GET | `/course/get` | List courses |
| GET | `/course/get/:id` | Get one course |
| POST | `/course/add` | Add a course |
| PATCH | `/course/update/:id` | Update a course |
| DELETE | `/course/delete/:id` | Delete a course |

## Run it

Set your own values in `web-project3/server/.env`:

```
MONGODB_URL=
ACTIVATION_TOKEN_SECRET=
ACCESS_TOKEN_SECRET=
REFRESH_TOKEN_SECRET=
CLIENT_URL=
```

Start the API, which listens on port 5000:

```bash
cd web-project3/server
npm install
npm start
```

Then start either front end in a second terminal:

```bash
cd web-project3/client   # or web-project3/Admin
npm install
npm start
```

This was a learning project from 2021. The course routes don't check for a login, so add that before using it for anything real.
