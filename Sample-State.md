```javascript
{
  entities: {
    users: {
      1: {
        id: 1,
        username: 'johndoe',
        email: 'johndoe@gmail.com',
      },
      2: {
        id: 2,
        username: 'idlesband',
        email: 'idles@partisanrecords.com',
      },
      3: {
        id: 3,
        username: 'sufjanstevens',
        email: "sufjanstevens@gmail.com",
      },
    },
    artists: {
      4: {
        id: 4,
        name: 'ILDES',
        location: 'Bristol, UK',
        description: null,
        userId: 2,
      },
      5: {
        id: 5,
        name: 'Sufjan Stevens',
        location: 'New York, New York',
        description: 'Sufjan Stevens is a singer-songwriter living in New York City.',
        userId: 3,
      },
    },
    albums: {
      6: {
        id: 6,
        name: 'Ultra Mono',
        description: 'Following Brutalism (2017) and Joy as an Act of Resistance (2018)...',
        artistId: 2,
      },
      7: {
        id: 7,
        name: 'Joy as an Act of Resistance',
        description: null,
        artistId: 2,
      },
      8: {
        id: 8,
        name: 'The Ascension ',
        description: 'All songs performed, recorded, engineered, arranged, mixed...',
        artistId: 3,
      }
    },
    tracks: {
      9: {
        id: 9,
        name: 'War',
        ord: 1,
        lyrics: null,
        artistId: 4,
        albumId: 6
      },
      10: {
        id: 10,
        name: 'Grounds',
        ord: 2,
        lyrics: null,
        artistId: 4,
        albumId: 6,
      },
      11: {
        id: 11,
        name: 'Colossus',
        ord: 1,
        lyrics: null,
        artistId: 4,
        albumId: 7,
      },
      12: {
        id: 12,
        name: 'Make Me An Offer I Cannot Refuse',
        ord: 1,
        lyrics: 'Move me/nMove like the waters I cannot drink...',
        artistId: 5,
        albumId: 8,
      },
    },
  },
  ui: {
    loading: true/false,
  },
  errors: {
    login: ["Incorrect username/password combination"],
    albumForm: ["Album name cannot be blank"],
  },
  session: { currentUserId: 2 },
}
```