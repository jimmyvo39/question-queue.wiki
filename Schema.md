# Postgres Database Schema

## `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null,                 |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null,                 |
| `updated_at`      | datetime  | not null,                 |

+ index on `username`, unique: true
+ index on `email`, unique: true
+ index on `session_token`, unique: true
+ `has_many questions`
+ `has_many answers`
+ `has_many votes`

## `questions`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `title`       | string    | not null                       |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `author_id`
+ `belongs_to author`
+ `author_id` references `users`

## `answers`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `body`        | string    | not null                       |
| `author_id`   | integer   | not null, foreign key, indexed |
| `question_id` | integer   | not null, foreign key, indexed |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `author_id`
+ index on `question_id`
+ `belongs_to author`
+ `belongs_to question`
+ `author_id` references `users`
+ `question_id` references `questions`

## `votes`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `voter_id`    | integer   | not null, foreign key, indexed |
| `answer_id`   | integer   | not null, foreign key, indexed |
| `vote_value`  | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

+ index on `voter_id`
+ index on `answer_id`
+ `belongs_to author`
+ `belongs_to answer`
+ `voter_id` references `users`
+ `answer_id` references `questions`
+ `vote_value` limited to -1, 0, 1
