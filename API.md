## Endpoints provided by the API

**Note:** Every request with body must implement the Content-Type header with value "application/json".

**Note 2:** Every request that need authentication (will be marked as *secure action*) must implement the X-Auth-Token header, providing the user token to validate him. Also, everyone of this actions can throw the following errors:

###### **401 UNAUTHORIZED**
```json
{
    "status": "WRONG_TOKEN",
    "message": "String"
}
```
###### **404 NOT FOUND**
```json
{
    "status": "USER_NOT_FOUND",
    "message": "String"
}
```
###### **500 INTERNAL SERVER ERROR**
```json
{
    "status": "ERROR",
    "message": "String"
}
```
This last error may appear in every possible request.


### Users:

##### 1. Register new user:
```
POST /users
```
###### a. Expected body:
```json
{
    "username": "String",
    "email": "String",
    "password": "String",
    "first_name": "String?",
    "last_name": "String?",
    "profile_pic": "String?",
    "role": "USER/ADMIN"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE",
    "user": {
        "id": "Integer",
        "email": "String",
        "first_name": "String?",
        "last_name": "String?",
        "profile_pic": "String?",
        "username": "String",
        "online": "Boolean",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```
###### b.1. Header response:
X-Auth-Token: String with the token needed to perform further actions.
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 2. User login:
```
POST /users/login
```
###### a.1. Expected body (App login):
```json
{
  "email": "String",
  "password": "String",
}
```
###### a.2. Expected body (Facebook login):
```json
{
  "facebook_token": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE",
    "user": {
        "id": "Integer",
        "email": "String",
        "first_name": "String?",
        "last_name": "String?",
        "profile_pic": "String?",
        "username": "String",
        "online": "Boolean",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```
###### b.1. Header response:
X-Auth-Token: String with the token needed to perform further actions.
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "WRONG_CREDENTIALS",
    "message": "String"
}
```

##### 3. User logout (SECURE-ACTION):
```
POST /users/logout
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LOGGED_OUT",
    "message": "String"
}
```

##### 4. User connect (SECURE-ACTION):
```
PUT /users/online
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE",
    "user": {
        "email": "String",
        "first_name": "String?",
        "id": "Integer",
        "last_name": "String?",
        "online": "Boolean",
        "profile_pic": "String?",
        "username": "Strng",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```

##### 5. User disconnect (SECURE-ACTION):
```
PUT /users/offline
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "OFFLINE",
    "user": {
        "email": "String",
        "first_name": "String?",
        "id": "Integer",
        "last_name": "String?",
        "online": "Boolean",
        "profile_pic": "String?",
        "username": "Strng",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```

##### 6. User's teams (SECURE-ACTION):
```
GET /users/teams
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "teams": [
        {
            "description": "String?",
            "location": "String?",
            "welcome_message": "String?",
            "role": "String",
            "team_name": "String",
            "id": "Integer"
        }
    ]
}
```

##### 7. User's team channels (SECURE-ACTION):
```
GET users/teams/<team_id>/channels
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "channels": [{
        "channel_id": "Integer",
        "team_id": "Integer",
        "name": "String",
        "creator": {
            "id": "String",
            "username": "String?",
            "first_name": "String?",
            "last_name": "String?"
        },
        "visibility": "String?",
        "description": "String?",
        "welcome_message": "String?"
    }]
}
```

##### 8. User's profile (SECURE-ACTION):
```
GET /users/profile
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE/OFFLINE",
    "user": {
        "email": "String",
        "first_name": "String?",
        "id": "Integer",
        "last_name": "String?",
        "online": "Boolean",
        "profile_pic": "String?",
        "username": "Strng",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```

##### 9. Update user information (SECURE-ACTION):
```
PATCH /users/profile
```
###### a. No body
```json
{
    "username": "String",
    "email": "String",
    "password": "String",
    "first_name": "String?",
    "last_name": "String?",
    "profile_pic": "String?"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE",
    "user": {
        "email": "String",
        "first_name": "String?",
        "id": "Integer",
        "last_name": "String?",
        "online": "Boolean",
        "profile_pic": "String?",
        "created": "Date",
        "username": "String",
        "role": "USER/ADMIN"
    }
}
```
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 10. Recover password:
```
POST /users/profile/password/recover
```
###### a. No body
```json
{
    "email": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "SENT",
    "message": "String"
}
```
This service will immediately sent an email to the given user with re recovery token.

##### 11. Regenerate token:
```
POST /users/profile/password/regenerate
```
###### a. No body
```json
{
    "email": "String",
    "recovery_token": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ACTIVE",
    "user": {
        "id": "Integer",
        "email": "String",
        "first_name": "String?",
        "last_name": "String?",
        "profile_pic": "String?",
        "username": "String",
        "online": "Boolean",
        "created": "Date",
        "role": "USER/ADMIN"
    }
}
```
###### b.1. Header response:
X-Auth-Token: String with the token needed to perform further actions.

### Messages:

##### 1. Send direct message (SECURE-ACTION):
```
POST /teams/messages
```
###### a. Expected body:
```json
{
    "team_id": "Integer",
    "chat_id": "Integer",
    "content": "String",
    "message_type": "TEXT/IMAGE/FILE/SNIPPET",
    "mentions": ["Integer"]
}
```
###### b. Response: **200 OK**
```json
{
    "message": "Message sent",
    "status": "SENT"
}
```

##### 2. Get messages from chat (SECURE-ACTION):
```
GET teams/<team_id>/messages/<chat_id>
```
###### a. No body
###### a.1. Query Params:
+ offset: Integer
###### b. Response: **200 OK**
```json
{
    "chat_type": "DIRECT/CHANNEL",
    "messages": [
        {
            "sender": {
                "id": "Integer",
                "type": "String",
                "username": "String?",
                "first_name": "String?",
                "last_name": "String?",
                "name": "String?"
            },
            "content": "String",
            "mentions": [{
                "id": "Integer",
                "type": "String",
                "name": "String?",
                "username": "String?",
                "first_name": "String?",
                "last_name": "String?"
            }],
            "type": "TEXT/IMAGE/FILE/SNIPPET",
            "timestamp": "Datetime",
            "unseen": "Boolean"
        }
    ]
}
```
* User sender will have *type* "USER" and *name* null. On the other hand, bot sender will have *type* "BOT" and *username*, *first_name* and *last_name* null.
* User mentions will have *type* "USER" and *name* null. On the other hand, channel mentions will have *type* "CHANNEL" and *username*, *first_name* and *last_name* null.

###### c.2. Possible errors: **404 NOT FOUND**
```json
{
    "status": "CHAT_NOT_FOUND",
    "message": "String"
}
```

##### 3. Get messages previews (SECURE-ACTION):
```
GET /teams/<team_id>/messages/previews
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "chats": [
        {
            "chat_id": "String",
            "chat_name": "String",
            "chat_picture": "String?",
            "sender": {
                "id": "Integer",
                "type": "String",
                "username": "String?",
                "first_name": "String?",
                "last_name": "String?",
                "name": "String?"
            },
            "content": "String",
            "mentions": [{
                "id": "Integer",
                "type": "String",
                "name": "String?",
                "username": "String?",
                "first_name": "String?",
                "last_name": "String?"
            }],
            "type": "TEXT/IMAGE/FILE/SNIPPET",
            "timestamp": "Datetime",
            "offset": "Integer",
            "unseen": "Boolean"
        }
    ]
}
```
* User sender will have *type* "USER" and *name* null. On the other hand, bot sender will have *type* "BOT" and *username*, *first_name* and *last_name* null.
* User mentions will have *type* "USER" and *name* null. On the other hand, channel mentions will have *type* "CHANNEL" and *username*, *first_name* and *last_name* null.

### Teams:
Every team-action may also throw any of the following errors:

###### **401 UNAUTHORIZED**
```json
{
    "status": "NOT_ENOUGH_PERMISSIONS",
    "message": "String"
}
```
###### **404 NOT FOUND**
```json
{
    "status": "TEAM_NOT_FOUND",
    "message": "Team not found."
}
```

##### 1. Create team (SECURE-ACTION):
```
POST /teams
```
###### a. Expected body:
```json
{
    "team_name": "String",
    "location": "String?",
    "picture": "String?",
    "description": "String?",
    "welcome_message": "String?"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "CREATED",
    "team": {
        "description": "String?",
        "location": "String?",
        "team_id": "Integer",
        "team_name": "String",
        "welcome_message": "String?"
    }
}
```
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 2. Invite user (SECURE-ACTION):
```
POST /teams/invite
```
###### a. Expected body:
```json
{
    "team_id": "Integer",
    "email": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 3. Join team (SECURE-ACTION):
```
POST /teams/join
```
###### a. Expected body:
```json
{
    "invite_token": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 4. Change roles (SECURE-ACTION):
```
PATCH /teams/<team_id>/roles
```
###### a. Expected body:
```json
{
    "user_id": "Integer",
    "new_role": "MEMBER/MODERATOR"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ROLE_MODIFIED",
    "message": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ROLE_UNAVAILABLE",
    "message": "String"
}
```

##### 5. Update team information (SECURE-ACTION):
```
PATCH /teams/<team_id>
```
###### a. Expected body:
```json
{
    "team_name": "String",
    "location": "String?",
    "picture": "String?",
    "description": "String?",
    "welcome_message": "String?"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "UPDATED",
    "team": {
        "description": "String?",
        "location": "String?",
        "team_id": "Integer",
        "team_name": "String",
        "welcome_message": "String?"
    }
}
```
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 6. Search team's users by username (SECURE-ACTION):
```
GET teams/<team_id>/users/<username>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "users": [
        {
            "first_name": "String?",
            "last_name": "String?",
            "online": "Boolean",
            "profile_pic": "String?",
            "user_id": "Integer",
            "username": "String?",
            "created": "Date",
            "role": "MEMBER/MODERATOR/CREATOR"
        }
    ]
}
```

##### 7. List team's users (SECURE-ACTION):
```
GET teams/<team_id>/users
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "users": [
        {
            "first_name": "String?",
            "last_name": "String?",
            "online": "Boolean",
            "profile_pic": "String?",
            "user_id": "Integer",
            "created": "Date",
            "username": "String?",
            "role": "MEMBER/MODERATOR/CREATOR"
        }
    ]
}
```

##### 8. User profile (SECURE-ACTION):
```
GET teams/<team_id>/users/<user_id>/profile
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "user": {
        "first_name": "String?",
        "last_name": "String?",
        "online": "Boolean",
        "profile_pic": "String?",
        "user_id": "Integer",
        "created": "Date",
        "username": "String?",
        "role": "MEMBER/MODERATOR/CREATOR"
    }
}
```

##### 9. Delete user (SECURE-ACTION):
```
DELETE teams/<team_id>/users/<user_id>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 10. Leave team (SECURE-ACTION):
```
DELETE teams/<team_id>/leave
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 11. Delete team (SECURE-ACTION):
```
DELETE teams/<team_id>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 12. Add user (ADMIN-ACTION):
```
POST teams/users
```
###### a. Body:
```json
{
    "team_id": "Integer",
    "add_user_id": "Integer"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 13. Add forbidden word (SECURE-ACTION):
```
PUT teams/forbidden-words
```
###### a. Body:
```json
{
    "team_id": "Integer",
    "word": "String"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 14. List forbidden words (SECURE-ACTION):
```
GET teams/<team_id>/forbidden-words
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "words": [{
        "id": "Integer",
        "word": "String"
    }]
}
```

##### 15. Remove forbidden word (SECURE-ACTION):
```
DELETE teams/<team_id>/forbidden-words/<word_id>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 16. List team's channels (SECURE-ACTION):
```
GET teams/<team_id>/channels
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "channels": [{
        "channel_id": "Integer",
        "team_id": "Integer",
        "name": "String",
        "creator": {
            "id": "String",
            "username": "String?",
            "first_name": "String?",
            "last_name": "String?"
        },
        "visibility": "String?",
        "description": "String?",
        "welcome_message": "String?"
    }]
}
```

### Channels:
Every channel-action may also throw any of the following errors:

###### **401 NOT FOUND**
```json
{
    "status": "CHANNEL_NOT_FOUND",
    "message": "String"
}
```

##### 1. Create channel (SECURE-ACTION):
```
POST /teams/channels
```
###### a. Expected body:
```json
{
    "name": "String",
    "visibility": "String?",
    "description": "String?",
    "welcome_message": "String?"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "CREATED",
    "team": {
        "channel_id": "Integer",
        "team_id": "Integer",
        "name": "String",
        "creator": {
            "id": "String",
            "username": "String?",
            "first_name": "String?",
            "last_name": "String?"
        },
        "visibility": "String?",
        "description": "String?",
        "welcome_message": "String?"
    }
}
```
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 2. Add user (SECURE-ACTION):
```
POST /teams/channels/users
```
###### a. Expected body:
```json
{
    "team_id": "Integer",
    "user_invited_id": "Integer",
    "channel_id": "Integer"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 3. Join channel (SECURE-ACTION):
```
POST /teams/chanels/join
```
###### a. Expected body:
```json
{
    "team_id": "Integer",
    "channel_id": "Integer"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "ADDED",
    "message": "String"
}
```

##### 4. Update channel information (SECURE-ACTION):
```
PATCH /teams/<team_id>/channels/<channel_id>
```
###### a. Expected body:
```json
{
    "name": "String",
    "visibility": "String?",
    "description": "String?",
    "welcome_message": "String?"
}
```
###### b. Response: **200 OK**
```json
{
    "status": "CREATED",
    "team": {
        "channel_id": "Integer",
        "team_id": "Integer",
        "name": "String",
        "creator": {
            "id": "String",
            "username": "String?",
            "first_name": "String?",
            "last_name": "String?"
        },
        "visibility": "String?",
        "description": "String?",
        "welcome_message": "String?"
    }
}
```
###### c. Possible errors: **400 BAD REQUEST**
```json
{
    "status": "ALREADY_REGISTERED",
    "message": "String"
}
```

##### 5. List channel's users (SECURE-ACTION):
```
GET teams/<team_id>/channel/<channel_id>/users
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "users": [
        {
            "first_name": "String?",
            "last_name": "String?",
            "online": "Boolean",
            "profile_pic": "String?",
            "user_id": "Integer",
            "created": "Date",
            "username": "String?"
        }
    ]
}
```

##### 6. Delete user from channel (SECURE-ACTION):
```
DELETE teams/<team_id>/channels/<channel_id>/users/<user_id>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 7. Leave channel (SECURE-ACTION):
```
DELETE teams/<team_id>/channels/<channel_id>/leave
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

##### 8. Delete channel (SECURE-ACTION):
```
DELETE teams/<team_id>/channels/<channel_id>
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "REMOVED",
    "message": "String"
}
```

### Stats:
This endpoints will check for ADMIN permissions to performe the following actions.

##### 1. Get all users (ADMIN-ACTION):
```
GET /stats/users
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "users": [{
        "id": "Integer",
        "facebook_id": "Integer",
        "email": "String",
        "first_name": "String?",
        "last_name": "String?",
        "profile_pic": "String?",
        "username": "String",
        "online": "Boolean",
        "created": "Date",
        "role": "USER/ADMIN"
    }]
}
```

##### 2. Get messages stats (ADMIN-ACTION):
```
GET /stats/messages
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "STATS",
    "messages": [{
        "team_id": "Integer",
        "direct": "Integer",
        "channel": "Integer"
    }]
}
```

### Bots:

##### 1. Create bot (ADMIN-ACTION):
```
POST /teams/bot
```
###### a. No body
```json
{
    "team_id": "String",
    "name": "String",
    "url": "String"
}
```

###### b. Response: **200 OK**
```json
{
    "status": "OK",
    "message": "String"
}
```

##### 2. Get team's bots (SECURE-ACTION):
```
GET /teams/<team_id>/bots
```
###### a. No body
###### b. Response: **200 OK**
```json
{
    "status": "LIST",
    "bots": [{
        "id": "Integer",
        "name": "String"
    }]
}
```