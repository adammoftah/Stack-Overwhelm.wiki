# Database Schema

## <mark>`users`</mark>
| column name | data type           | details  |
| ------------- |---------------| ----- |
| id     | integer | not null, primary key|
| display_name    | string      |   not null, indexed, unique|
| email    | string      |   not null, indexed, unique|
| password_digest    | string      |   not null|
| session_token    | string      |   not null, indexed, unique|
| created_at    | datetime      |   not null|
| updated_at    | datetime      |   not null|

* index on `username`, unique: true
* index on `email`, unique: true
* index on `session_token`, unique: true

## <mark>`questions`</mark>
| column name | data type           | details  |
| ------------- |---------------| ----- |
| id     | integer | not null, primary key|
| title    | string      |   not null|
| body    | text      |   not null|
| author_id    | integer      |   not null, indexed, foreign key|
| created_at    | datetime      |   not null|
| updated_at    | datetime      |   not null|

* index on `author_id`
* `author_id` references `users`

## <mark>`answers`</mark>
| column name | data type           | details  |
| ------------- |---------------| ----- |
| id     | integer | not null, primary key|
| body    | string      |   not null|
| author_id    | integer      |   not null, indexed, foreign key|
| question_id    | integer      |   not null, indexed, foreign key|
| created_at    | datetime      |   not null|
| updated_at    | datetime      |   not null|

* index on `author_id`
* `author_id` references `users`
* index on `question_id`
* `question_id` references `questions`

## <mark>`votes`</mark>
| column name | data type | details|
| ---- | ---- | ---- |
| id     | integer | not null, primary key|
| voter_id    | integer      |   not null, indexed, foreign key|
| question_id    | integer      |   not null, indexed, foreign key|
|vote_value| integer | not null, indexed |

* index on `voter_id`
* `voter_id` references `users`
* index on `question_id`
* `question_id` references `questions`
* `vote_value` will be limited to inclusion within the array: [-1, 1}, indicating whether a user is upvoting or downvoting, respectively




## <mark>`favorites`</mark>
| column name | data type           | details  |
| ------------- |---------------| ----- |
| id     | integer | not null, primary key|
| user_id    | integer      |   not null, indexed, foreign key|
| question_id    | integer      |   not null, indexed, foreign key|
| created_at    | datetime      |   not null|
| updated_at    | datetime      |   not null|

* index on `user_id`
* `user_id` references `users`
* index on `question_id`
* `question_id` references `questions`

`
