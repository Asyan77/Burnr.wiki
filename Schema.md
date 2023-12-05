Postgres Database Schema 


## `users`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id`          | bigint    | not null, primary key     |  
| `username`    | string    | not null, indexed, unique |   
| `email`       | string    | not null, indexed, unique |  
| `password_digest`| string   | not null, | 
| `session_token`| string   | not null, indexed, unique |              |   
| `created_at`  | datetime  | not null                  |   
| `updated_at` | datetime  | not null                  |
* validates :username, :email, :password, presence: true
* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :albums`
* `has_many :comments`
* `has_many :photos`
* `has_many :favorite_photos through: faves`

## `photos`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id`          | bigint    | not null, primary key     |  
| `title`       | string    | not null, indexed         |   
| `user_id`    | references| not null, foreign_key: true |
| `tag`       | string    |       | 
| `description` | text      |                           |
| `created_at`  | datetime  | not null                  |   
| `updated_at`  | datetime  | not null                  |
* `user_id` references `users`
* `belongs_to :albums`
* `belongs_to :user_id` 
* `has_many :comments`
* `has_many :favorited_photos through: :faves`
* `has_many :albums through: :album_photos`


## `albums`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id`          | bigint    | not null, primary key     |  
| `title`       | string    | not null                |   
| `user_id`    | bigint    | not null, foreign_key, indexed| 
| `description` | text      |                           |
| `created_at`  | datetime  | not null                  |   
| `updated_at`  | datetime  | not null                  |
* `user_id` references `users` 
* index on `user_id`
* `belongs_to user_id`
* `has_many :photos through: :album_photos`

## `comments`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id`          | bigint    | not null, primary key     |
| `comment`     | text      | not null                  |  
| `user_id`     | bigint    | not null, foreign_key     |   
| `photo_id`    | integer   | not null, foreign_key     |
| `created_at`    | datetime  | not null                |   
| `updated_at`    | datetime  | not null                |
* `user_id` references `users`
* `photo_id` references `photos`
* `belongs_to :photo`
* `belongs_to :user`

## `album_photos`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id          | bigint    | not null, primary key     |  
| `album_id`    | bigint    | not null, indexed         |   
| `photo_id`    | bigint    |                           |
| `created_at`  | datetime  | not null                  |   
| `updated_at`  | datetime  | not null                  |
* index on `[:album_id, :photo_id], unique: true`
* `belongs to album_id`
* `belongs to photo_id`

## `faves`
| column name | data type | details                   |   
|-------------|-----------|---------------------------|
| `id`          | bigint    | not null, primary key     |
| `user_id`     | bigint    | not null, foreign_key     |   
| `photo_id`    | bigint   | not null, foreign_key     |
| `created_at`    | datetime  | not null                |   
| `updated_at`    | datetime  | not null                |

* `user_id` references `users`
* `photo_id` references `photos`
* index on `[:photo_id, :user_id], unique: true`
* `belongs_to :user_id`
* `belongs_to :photo_id` 
* `has many photos`
