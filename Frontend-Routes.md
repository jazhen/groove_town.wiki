## Frontend Routes

- `/`
  - `front page`
- `/signup`
  - `SessionForm`
- `/login`
  - `SessionForm`
- `/users/:userId`
  - `UserShow`

- `/artists/:artistId`
  - `AlbumIndex`
    - `AlbumIndexItem`
- `/artists/:artistId/edit`
  - `ArtistForm`

- `/artists/:artistId/albums/new`
  - `AlbumForm`
- `/artists/:artistId/album/:albumId`
  - `AlbumShow`
- `/album/:albumId/edit`
  - `AlbumForm`

- `/album/:albumId/tracks/new`
  - `TrackForm`
- `/track/:trackId/edit`
  - `TrackForm`