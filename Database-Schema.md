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

## `Tracks`

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key, indexed |
| `title`         | string    | not null                       |
| `user_id`       | integer   | not null, foreign key, indexed |
| `annotation_id` | integer   | not null, foreign key, indexed |
| `comment_id`    | integer   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

## `Annotations`

| Column Name  | Data Type | Details                        |
|--------------|-----------|--------------------------------|
| `id`         | integer   | not null, primary key, indexed |
| `body`       | text      | not null                       |
| `user_id`    | integer   | not null, foreign key, indexed |
| `comment_id` | integer   | not null, foreign key, indexed |
| `created_at` | datetime  | not null                       |
| `updated_at` | datetime  | not null                       |

## `Comments`

| Column Name     | Data Type | Details                        |
|-----------------|-----------|--------------------------------|
| `id`            | integer   | not null, primary key, indexed |
| `body`          | text      | not null                       |
| `user_id`       | integer   | not null, foreign key, indexed |
| `annotation_id` | integer   | not null, foreign key, indexed |
| `created_at`    | datetime  | not null                       |
| `updated_at`    | datetime  | not null                       |

## `Upvotes`

