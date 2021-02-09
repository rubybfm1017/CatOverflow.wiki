# users
| column name     | data type  | details  |
|-----------------|------------|----------|
| id              | integer    | not null |
| username        | string.    | not null |
| email           | string     | not null |
| password_digest | string     | not null |
| session_token	  | string     |not null, unique|

# questions
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null              |
| title       | string     | not null              |
| body        | text       | not null              |
| user_id     | integer    | not null, foreign key |

# answers
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null              |
| body        | text       | not null              |
| user_id     | integer    | not null, foreign key |
| question_id | integer    | not null, foreign key             |

# votes
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null              |
| type        | boolean    | not null              |
| user_id     | integer    | not null, foreign key |
| answer_id   | integer    | not null, foreign key |