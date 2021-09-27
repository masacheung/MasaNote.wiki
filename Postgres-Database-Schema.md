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

* Index on email, unique: true
* Index on username, unique: true
* Index on session_token, unique: true
* Users have many notes
* Users have many notebooks

# `notes`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `body`          | text          |                                |
| `user_id`       | integer       | not null, indexed, foreign key |
| `notebook_id`   | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on `user_id` - Notes belong to an user
* Index on `notebook_id` - Notes belong to a notebook

# `notebooks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on `user_id` - notebooks belong to user
* Title does not have to be unique 
* Notebooks have many notes

# `tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on `user_id` - Tags belong to user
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
