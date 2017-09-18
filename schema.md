# `users`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|username|string|not null, unique, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed|
|email|string|not null, unique|
|first_name|string|not null|
|last_name|string|not null|

# `businesses`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|name|string|not null|
|address|string|not null|
|city|string|not null|
|hours|string[][]|not null|
|main_image|string|not null|

# `types`
| column name| data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|biz_id|integer| not null, foreign key|
|name|string|not null|
- `biz_id` references `businesses`

# `reviews`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|author_id|integer|not null, foreign key|
|biz_id|integer|not null, foreign key|
|body|text|not null|
|rating|integer|not null, inclusion: 1..5|

- `author_id` references `users`
- `biz_id` references `businesses`