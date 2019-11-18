# Database Schema

## `Users`
|  column name      | data type   | details                   |
|-------------------|-------------|---------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | string      | not null, indexed, unique |
| `email`           | string      | not null, indexed         |
| `picture_url`     | string      |                           |
| `description`     | string      | not null, indexed         |
| `password_digest` | string      | not null                  |
| `session_token`   | string      | not null, indexed, unique |
| `created_at`      | datetime    | not null                  |
| `updated_at`      | datetime    | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`


## `Servers`
| `column name` | `data type` | `details`             |
|---------------|-------------|-----------------------|
| `id`          | integer     | not null, primary key |
| `name`        | string      | not null, indexed     |
| `description` | string      | not null              |
| `admin_id`    | integer     | not null, indexed     |
| `created_at`  | datetime    | not null              |
| `updated_at`  | datetime    | not null              |

* indexed on `name`
* admin_id references users
* has_many channels

## `Channels`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `name`        | string      | not null, indexed              |
| `server_id`   | integer     | not null, indexed, foreign key |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |

* server_id references server
* belongs_to server

## `Messages`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `body`        | string      | not null                       |
| `user_id`     | integer     | not null, indexed, foreign key |
| `channel_id`  | integer     | not null, indexed, foreign key |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |

* user_id references users
* channel_id references channels

## `Comments`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `body`        | string      | not null                       |
| `user_id`     | integer     | not null, indexed, foreign key |
| `message_id`  | integer     | not null, indexed, foreign key |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |

* user_id references users
* message_id references messages

## `Likes`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `symbol`      | string      | not null, primary key          |
| `user_id`     | string      | not null, indexed, foreign key |
| `message_id`  | string      | not null, indexed, foreign key |
| `created_at`  | datetime    | not null                       |
| `updated_at`  | datetime    | not null                       |

* index on [:message_id, :user_id], unique: true
* user_id references users
* message_id references message

## `User-Server Joins Table`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `user_id`     | string      | not null, indexed, foreign key |
| `server_id`   | string      | not null, indexed, foreign key |

* user can belong to many servers
* index on [:server_id, :user_id], unique: true


## `Friends Joins Table`
| `column name` | `data type` | `details`                      |
|---------------|-------------|--------------------------------|
| `id`          | integer     | not null, primary key          |
| `user1_id`    | integer     | not null, indexed, foreign key |
| `user2_id`    | integer     | not null, indexed, foreign key |
| `pending`     | Boolean     | not null                       |

* index on [:user1_id, :user2_id], unique: true
* index on [:user2_id, :user1_id], unique: true
