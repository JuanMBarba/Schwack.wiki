## HTML
- `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
- `GET /api/users/:userId` - returns the information for a certain user
- `GET /api/users` - returns the information for users in the channel (filtered by `data`/`params`)
- `POST /api/users` - sign up a new user

### `session`
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `channels`
- `GET /api/channels` - returns all the available channels (filtered by `data`/`params`)
- `GET /api/channels/:channelId` - returns a specific channel
- `POST /api/channels` - creates a new channel
- `POST /api/channels` - creates a new channel
