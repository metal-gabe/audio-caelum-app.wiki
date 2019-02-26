# Gabriel Lujan - Fullstack Project: AudioCaelum (Schema) 

### `USERS` 

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed         |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null, unique          |
| `session_token`   | string    | not null, indexed, unique |

Associations: 
* has_many :songs 
* has_many :follows 
  * has_many :followers through: :follows 
* has_many :playlists (**bonus**) 

### `SONGS` 

| column name    | data type | details               |
|----------------|-----------|-----------------------|
| `id`           | integer   | not null, primary key |
| `song_title`   | string    | not null, indexed     |
| `artist_id`    | integer   | not null, foreign key |
| `album_id`     | integer   | not null, foreign key |

Associations: 
* belongs_to :user 
* has_many :comments 
* has_one :album (**bonus**) 

### `COMMENTS` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `body`      | text      | not null              |
| `author_id` | integer   | not null, foreign key |
| `song_id`   | integer   | not null, foreign key |

Associations: 
* belongs_to :song 
* has_one :author 

### `FOLLOWS (joins table)` 

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | integer   | not null, primary key          |
| `follows_id`   | integer   | not null, indexed, foreign key |
| `followers_id` | integer   | not null, indexed, foreign key |

Associations: 
* has_many :follows 
* has_many :followers 

### `ALBUMS (bonus)` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `name`      | string    | not null              |
| `song_id`   | integer   | not null, foreign key |

Associations: 
* has_many :songs 

### `SONG LIKES (joins table) (bonus)` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `song_id`   | integer   | not null, foreign key |
| `user_id`   | integer   | not null, foreign key |

Associations: 
* belongs_to :song 
* has_one :user 

### `PLAYS (bonus)` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `song_id`   | integer   | not null, foreign key |

Associations: 
* belongs_to :song 

### `REPOSTS (bonus)` 

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`        | integer   | not null, primary key |
| `song_id`   | integer   | not null, foreign key |
| `user_id`   | integer   | not null, foreign key |

Associations: 
* belongs_to :song 
* has_one :user 
