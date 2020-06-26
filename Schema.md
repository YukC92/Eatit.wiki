# **`Users`**

| column name         |   data  type  |   details                   |
|---------------------|:-------------:|----------------------------:|
|`id`                 |    integer    |  not null, primary key      |
|`username`           |    string     |  not null, index, unique    |
|`email`              |    string     |  not null, index, unique    |
|`password_digest`    |    string     |  not null                   |
|`session_token`      |    string     |  not null, index, unique    |
|`created_at`         |   datetime    |  not null                   |
|`updated_at`         |   datetime    |  not null                   |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_many :reviews`
* `has_many :business`


# **`Businesses`**

| column name  |  data type  |  details                   |
|--------------|:-----------:|---------------------------:|
|`id`          |   integer   |   not null, primary key    |
|`user_id`     |    integer  |   not null, index          |
|`name`        |    string   |   not null,                |
|`address`     |    string   |   not null                 |
|`city`        |    string   |   not null                 |
|`state`       |    string   |   not null                 |
|`phone_number`|    string   |   not null                 |
|`website`     |    string   |                            |
|`zipcode`     |   integer   |   not null                 |
|`created_at`  |   datetime  |   not null                 |
|`updated_at`  |   datetime  |   not null                 |

* `has_many :review`
* `belongs_to :user`

# **`Reviews`**

| column name  |  data type  |  details                   |
|--------------|:-----------:|---------------------------:|
|`id`          |    integer  |   not null, primary key    |
|`user_id`     |    integer  |   not null, index          |
|`business_id` |    integer  |   not null, index          |
|`rating`      |    integer  |   not null                 |
|`content`     |    text     |   not null                 |
|`review_id`   |    integer  |   not null                 |
|`created_at`  |   datetime  |   not null                 |
|`updated_at`  |   datetime  |   not null                 |

* `belongs_to :reviewer`
* `belongs_to :review`