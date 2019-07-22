Our current Database, powered by PostgreSQL is hosted in Heroku. For further information, visit [check it out](https://dashboard.heroku.com/apps/hypechat-db).

## Schema

#### Clients
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK                |       - |

This table has every possible *message sendable*, with an unique key. It nucleates both users and channels.

#### Users
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK - FK           |       - |
| `facebook_id`    | *BIGINT*      | UNIQUE - NULL     |       - |
| `username`       | *VARCHAR*     | UNIQUE - NULL     |       - |
| `email`          | *VARCHAR*     | UNIQUE - NULL     |       - |
| `password`       | *VARCHAR*     | NULL              |       - |
| `first_name`     | *VARCHAR*     | NULL              |       - |
| `last_name`      | *VARCHAR*     | NULL              |       - |
| `profile_pic`    | *VARCHAR*     | NULL              |       - |
| `role`           | *USER-TITLE*  | NOT NULL          |       - |
| `created`        | *DATE*        | NOT NULL          |   now() |
| `auth_token`     | *VARCHAR*     | UNIQUE            |       - |
| `online`         | *BOOLEAN*     | NOT NULL          |    True |

Main information about every user.

#### Password Recovery
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `user_id`        | *INTEGER*     | PK                |       - |
| `recovery_token` | *VARCHAR*     | UNIQUE - NOT NULL |       - |

User's recovery password token.


#### Teams
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK                |       - |
| `name`           | *VARCHAR*     | UNIQUE - NOT NULL |       - |
| `picture`        | *VARCHAR*     | NULL              |       - |
| `location`       | *VARCHAR*     | NULL              |       - |
| `description`    | *VARCHAR*     | NULL              |       - |
| `welcome_message`| *VARCHAR*     | NULL              |       - |

Main information about every team.<br>
**Note:** Teams don't need to have an id indexed with users, channels and bots ids, because you won't message a team, you'll message an user or a channel.

#### Users by Teams
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `user_id`        | *INTEGER*     | PK - FK           |       - |
| `team_id`        | *INTEGER*     | PK - FK           |       - |
| `role`           | *GROUP-TITLE* | NOT NULL          |       - |

Linker table between users and teams.

#### Teams Invites
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `team_id`        | *INTEGER*     | PK - FK           |       - |
| `email`          | *VARCHAR*     | NOT NULL          |       - |
| `invite_token`   | *VARCHAR*     | NOT NULL          |       - |

Invites token information.

#### Forbidden Words
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK                |       - |
| `word`           | *VARCHAR*     | NOT NULL          |       - |
| `team_id`        | *INTEGER*     | FK                |       - |

Team's forbidden words.

#### Channels
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK - FK           |       - |
| `team_id`        | *INTEGER*     | FK                |       - |
| `name`           | *VARCHAR*     | UNIQUE - NOT NULL |       - |
| `creator`        | *INTEGER*     | FK                |       - |
| `visibility`     | *VISIBILITY*  | NOT NULL          |       - |
| `description`    | *VARCHAR*     | NULL              |       - |
| `welcome_message`| *VARCHAR*     | NULL              |       - |

Main information about every channel.

#### Users by Channels
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `user_id`        | *INTEGER*     | FK                |       - |
| `channel_ud`     | *INTEGER*     | FK                |       - |

Linker table between users and channels.

#### Messages
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK                |       - |
| `sender_id`      | *INTEGER*     | FK                |       - |
| `receiver_id`    | *INTEGER*     | FK                |       - |
| `team_id`        | *INTEGER*     | FK                |       - |
| `content`        | *VARCHAR*     | NOT NULL          |       - |
| `send_type`      | *VARCHAR*     | NOT NULL          |       - |
| `message_type`   | *VARCHAR*     | NOT NULL          |       - |
| `timestamp`      | *DATETIME*    | NOT NULL          |   now() |

Main information about every message. The receiver could be both an user or a channel.

#### Mentions
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `message_id`     | *INTEGER*     | PK - FK           |       - |
| `client_id`      | *INTEGER*     | FK                |       - |

Each message's mentions are stored for further use.

#### Chats
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `user_id`        | *INTEGER*     | PK - FK           |       - |
| `chat_id`        | *INTEGER*     | PK - FK           |       - |
| `team_id`        | *INTEGER*     | PK - FK           |       - |
| `unseen`         | *INTEGER*     | NOT NULL          |       0 |

Chat-related table. It shows the unseen messages offset.

#### Bots
| Field            | Type          | Constraints       | Default |
| ---------------- |:-------------:|:-----------------:| -------:|
| `id`             | *INTEGER*     | PK                |       - |
| `team_id`        | *INTEGER*     | FK                |       - |
| `name`           | *VARCHAR*     | UNIQUE - NOT NULL |       - |
| `callback_url`   | *VARCHAR*     | NOT NULL          |       - |
| `auth_token`     | *VARCHAR*     | UNIQUE - NOT NULL |       - |

Main information about every message. The receiver could be both an user or a channel.


## Connections

#### Local:
`psql --host=127.0.0.1 --port=5432 --username=postgres --dbname=hypechat`

#### Beta:
`psql --host=ec2-54-225-116-36.compute-1.amazonaws.com --port=5432 --dbname=dcinvtbtjltkgo --username=ycaztnwyozbeys`

#### Prod:
`psql --host=ec2-54-243-197-120.compute-1.amazonaws.com --port=5432 --dbname=d36s57j4ninthi --username=etfoezrvyytejb`