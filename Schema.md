# Postgres Database Schema

## users

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|username|string|not null, indexed, unique|
|email|string|not null, indexed, unique|
|img_url|string|optional|
|password_digest|string|not null|
|session_token|string|not null, indexed, unique|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on username, unique: true
* index on email, unique: true
* index on session_token, unique: true
* has_many songs
* has_many comments


## songs

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|artist_id|integer|not null, indexed, foreign key|
|title|string|not null|
|genre|string|optional|
|description|string|optional|
|img_url|string|optional|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on artist_id, unique: true
* artist_id references users
* belongs_to artist (user)
* has_many comments

## comments

|column name|data type|details|
|-----------|---------|-------|
|id|integer|not null, primary key|
|body|string|not null|
|author_id|integer|not null, indexed, foreign key|
|song_id|integer|not null, indexed, foreign key|
|created_at|datetime|not null|
|updated_at|datetime|not null|

* index on author_id
* index on song_id
* author_id references users
* song_id references songs
* belongs_to author (user)
* belongs_to song (song)