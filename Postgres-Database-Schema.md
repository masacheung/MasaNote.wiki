# `Users`

|    **column name**   | **data type**   |             **details**           |
|------------------|-------------|---------------------------------|
| `id`               | integer     | not null, primary key         |
| `email`            | string      | not null, indexed, unique     |
| `username`         | string      | not null, indexed, unique     |
| `password_digest`  | string      | not null                      |
| `session_token`    | string      | not null, indexed, unique     |
| `created_at`       | datetime    | not null                      |
| `updated_at`       | datetime    | not null                      |

* index on email, unique: true
* index on username, unique: true
* index on session_token, unique: true

# `Notes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `body`          | string        |                                |
| `user_id`       | integer       | not null, indexed, foreign key |
| `notebook_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* index on user_id
* index on notebook_id

# `Notebooks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

# `Tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

# `Note_Tags` (Join Table)
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `tag_id`        | integer       | not null, indexed, foreign key |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |


