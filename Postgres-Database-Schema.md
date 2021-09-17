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

* Index on email, unique: true
* Index on username, unique: true
* Index on session_token, unique: true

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

* Index on user_id
* Index on notebook_id

# `Notebooks`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `title`         | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on user_id
* Title does not have to be unique

# `Tags`
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `name`          | string        | not null                       |
| `user_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on user_id
* [name, user_id], unique need to be true

# `Note_Tags` (Join Table)
| **column name** | **data type** | **details**                    |
|-----------------|---------------|--------------------------------|
| `id`            | integer       | not null, primary key          |
| `tag_id`        | integer       | not null, indexed, foreign key |
| `note_id`       | integer       | not null, indexed, foreign key |
| `created_at`    | datetime      | not null                       |
| `updated_at`    | datetime      | not null                       |

* Index on tag_id
* Index on note_id

