# Schema

## `Users`

| Column Name       | Data Type | Details                        |
|-------------------|-----------|--------------------------------|
| `id`              | integer   | not null, primary key, indexed |
| `nickname`        | string    | not null, indexed, unique      |
| `email`           | string    | not null, indexed, unique      |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* index `user_id`
* index on `nickname, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`

## `Tracks`

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key, indexed |
| `title`         | string    | not null                       |
| `album_id`      | integer   | not null, foreign key, indexed |
| `annotation_id` | integer   | not null, foreign key, indexed |
| `comment_id`    | integer   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

* index `track_id`
* `album_id` references `albums` table
* index on `artist_id`
* `annotation_id` references `annotations` table
* index on `annotation_id`
* `comment_id` references  `comments` table
* index on `comment_id`

## `Annotations`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `body`       | text      | not null                       |
| `user_id`    | integer   | not null, foreign key, indexed |
| `track_id`   | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* `user_id` references `users` table
* index `annotation_id`
* index on `user_id`
* `track_id` references `tracks` table
* index on `track_id`

## `Comments`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `body`       | text      | not null                       |
| `user_id`    | integer   | not null, foreign key, indexed |
| `track_id`   | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index `comment_id`
* `user_id` references `users` table
* `track_id` references `tracks` table

## `Artist`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `name`       | string    | not null                       |
| `album_id`   | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index `artist_id`
* `album_id` references `albums` table
* index on `track_id`

## Albums

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `title`      | string    | not null                       |
| `artist_id`  | integer   | not null, foreign key, indexed |
| `track_id`   | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

* index `artist_id`
* `artist_id` references `artists` table 
* `track_id` references `tracks` table
* index on `artist_id`
* index on `track_id`