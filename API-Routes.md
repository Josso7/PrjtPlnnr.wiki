## Auth/Users

Users can login, use a demo account, or signup and create a new account.

- `GET /login`
- `POST /login`
- `GET /signup`
- `POST /signup`

## Projects

Users can view projects created by other users and create their own project server.

- `GET /projects`
- `GET /projects/<project_id>`
- `POST /projects`
- `PUT /projects/<project_id>`
- `DELETE /projects/<projects_id>`


## Messages

Logged in users can add messages on project channels.

- `GET /projects/<project_id>/project-messages`
- `POST /projects/<project_id>/project-messages`
- `PUT /projects/<projecT_id>/project-messages/<message_id>`
- `DELETE /projects/<project_id>/project-messages/<message_id>`
