# Backend Routes

## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:user_id` - returns the information for a certain user
- `GET /api/users` - returns the information for users in the channel (filtered by `data`/`params`)
- `POST /api/users` - sign up a new user

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `channels`
- `GET /api/channels` - returns all the user's joined channels (filtered by `data`/`params`)
- `GET /api/channels/:channel_id` - returns a specific channel
- `POST /api/channels` - creates a new channel
- `PATCH /api/channels/:channel_id` - edits an existing channel
- `DELETE /api/channels/:channel_id` - deletes an existing channel

### `messages`
- `GET /api/messages` - returns all the needed messages(filtered by `data`/`params`)
- `POST /api/messages` - creates a new message
- `PATCH /api/messages/:message_id` - edits an existing message
- `DELETE /api/messages/:message_id` - deletes an existing message
