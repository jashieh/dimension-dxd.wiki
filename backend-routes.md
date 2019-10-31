# Backend Routes

## HTML 
* `GET /` `RootController#root`

## API Endpoints

### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - login
* `DELETE /api/session` - logout

### `servers`
* `POST /api/servers` - create server
* `GET /api/servers` - returns all servers a user belongs to
* `GET /api/servers/:id` - return a server
* `PATCH /api/servers/:id` - edit a server
* `DELETE /api/servers/:id` - delete a server

### `servers_users`
* `POST /api/servers_users` - join a server
* `DELETE /api/servers_users` - leave a server

### `Channels`
* `POST /api/servers/:id/channels` - create a channel within a server
* `DELETE /api/servers/:id/channels/:id` - delete a channel from a server
* `GET /api/servers/:id/channels` - return all servers within a channel
* `GET /api/servers/:id/channels/:id` - return a server

### `Messages`
* `POST /api/messages` - create a message within a channel
* `GET /api/messages` - return all messages in a channel

### `Likes`
* `POST /api/messages/:message_id/likes` - add a like to a message
* `DELETE /api/messages/:message_id/likes` - remove a like from a message

