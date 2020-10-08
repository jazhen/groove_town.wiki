## HTML
---
- `GET` `/` 
  - `StaticPagesController#root`


## API Endpoints
---

### `session`
- `POST` `/api/session` 
  - log in
- `DELETE` `/api/session` 
  - log out

### `users`
- `GET` `/api/users/:id` 
  - returns an user
- `POST` `/api/users` 
  - sign up as an user
- `PATCH` `/api/users/:id` 
  - updates an user

### `artists`
- `GET` `/api/artists/:id` 
  - returns an artist
- `POST` `/api/artists` 
  - sign up as an artist
- `PATCH` `/api/artists/:id` 
  - updates an artist

### `albums`
- `GET` `/api/artists/:artist_id/albums`
  - returns all of an artist's albums
- `GET` `/api/artists/:artist_id/albums/:id` 
  - returns an artist's album
- `POST` `/api/albums` 
  - creates an album
- `PATCH` `/api/albums/:id` 
  - updates an album
- `DELETE` `/api/albums/:id` 
  - deletes an album

### `tracks`
- `POST` `/api/tracks/tracks` 
  - uploads a track
- `PATCH` `/api/tracks/:track_id` 
  - updates a track
- `DELETE` `/api/tracks/:track_id` 
  - deletes a track