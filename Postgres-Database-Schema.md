# `users`

|    **column name**   | **data type**   |             **details**           |
|------------------|-------------|---------------------------------|
| `id`               | integer     | not null, primary key         |
| `email`            | string      | not null, indexed, unique     |
| `username`         | string      | not null, indexed, unique     |
| `password_digest`  | string      | not null                      |
| `session_token`    | string      | not null, indexed, unique     |
| `created_at`       | datetime    | not null                      |
| `updated_at`       | datetime    | not null                      |

* Users have many notes
* Users have many notebooks
* Index on email, unique: true
* Index on username, unique: true
* Index on session_token, unique: true

# `notes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        |                                |
| `body`          | text          |                                |
| `user_id`       | integer       | not null, indexed, foreign key |
| `notebook_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Notes belong to an user
* Notes belong to a notebook
* Index on `user_id`
* Index on `notebook_id`

# `notebooks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null, indexed              |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Notebooks belong to user
* Notebooks have many notes
* Index on `user_id`
* index on `[:name, :user_id]` need to be unique


# `tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Tags belong to user
* Index on `user_id`
* [name, `user_id`], unique need to be true

# `note_tags` (Join Table)
| **column name** | **data type** | **details**           |
|-----------------|---------------|-----------------------|
| `id`            | integer       | not null, primary key |
| `tag_id`        | integer       | not null, foreign key |
| `note_id`       | integer       | not null, foreign key |
| `created_at`    | datetime      | not null              |
| `updated_at`    | datetime      | not null              |

* Note Tags belong to a note
* Note Tags belong to a tag
* [`tag_id`, `note_id`], unique need to be true
