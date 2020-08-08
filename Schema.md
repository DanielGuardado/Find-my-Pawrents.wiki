# Postgres Database Schema

***
## `users`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `email` | string      |  not null, indexed, unique   |
| `first_name`      | string | not null |
| `last_name`      | string | not null |
| `password_digest`      | string      |   not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at`      | datetime | not null |
| `updated_at`      | datetime      |   not null |

* Index on `email, unique: true`
* Index on `sesion_token, unique: true`

***

## `shelter`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `shelter_name`      | string      |  optional  |
| `shelter_address`      | string      |  optional  |
| `email` | string      |  not null, indexed, unique   |
| `password_digest`      | string      |   not null |
| `session_token` | string      |    not null, indexed, unique |
| `created_at`      | datetime | not null |
| `updated_at`      | datetime      |   not null |

* Index on `shelter`
* Index on `sesion_token, unique: true`


***

## `dogs`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `shelter_id`      | integer | not null |
| `description` | string      |  optional   |
| `name` | string      |  not null   |
| `age` | integer      | not null  |
| `color` | string      |  not null   |
| `breed` | string      |  not null   |
| `views` | integer      |  not null   |
| `strength` | string      |  not null   |
| `adopted` | boolean      |  not null, default: false   |
| `created_at`      | datetime | not null |
| `updated_at`      | datetime      |   not null |

* `shelter_id` references `shelter`
* index on `shelter_id`

***

## `appointments`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      |   not null, indexed, foreign key |
| `dog_id` | integer      |  not null, indexed  |
| `date`      | date | not null |
| `time`      | time | not null |
| `description`      | string | optional |
| `question`      | string | optional |
| `created_at`      | datetime | not null |
| `updated_at`      | datetime      |   not null |

* `user_id` references `users`
* `dog_id` references `dog`
* index on `[:user_id, :shelter_id, :dog_id] unique: true`


***

## `comments`

| Column Name   | Data Type     | Details|
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `body`      | string      |   not null |
| `author_id` | integer      |  not null, indexed, foreign key   |
| `dog_id`      | integer | not null, indexed, foreign key |
| `created_at`      | datetime | not null |
| `updated_at`      | datetime      |   not null |

* `author_id` references `users, shelter`
* `dog_id` references `dog`
* indexed on `[:author_id, :dog_id]`