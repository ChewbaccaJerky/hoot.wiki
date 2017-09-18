# `users`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|username|string|not null, unique, indexed|
|password_digest|string|not null|
|session_token|string|not null, indexed|
|email|string|not null, unique|
|first-name|string|not null|
|last-name|string|not null|

# `businesses`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|name|string|not null|
|address|string|not null|
|city|string|not null|
|types|string[]||
|hours|string[][]|not null|

# `reviews`
| column name | data type | details |
|---|---|---|
|id|integer|not null, primary key, unique|
|author_id|integer|not null, foreign key|
|biz_id|integer|not null, foreign key|
|body|text|not null|
- `author_id` references users
- `biz_id` references businesses