# **Database Schema**

***

**Users**

| name  | data  | details  |
|---|---|---|
| username  | string  | not null|
| username_identifier  | string  | not null, unique|
| password_digest  | string  | not null, unique  |
| session_token  | string  | not null,unique  |
| email  | string  | not null, unique  |
| img_url  | string | optional |


username are not unique, multiple usernames can have the same name.
<br>
username_identifier is a combination of their current_username and a random number that will be generated and attached to their username as a unique identifier 

***


**Servers**

| name  | data  | details  |
|---|---|---|
| server_name  | string  | not null |
| moderator_id | integer  | not null, indexed, foreign key |
| img_url  | string | optional |

moderator_id references the creator of the server, a user from the users table

***

**Text Channels**

| name  | data  | details  |
|---|---|---|
| server_id  | string  | not null, indexed, foreign key |
| created_at  | string | not null |

server_id refers to the server which the channel belongs to, a server from the servers table

***

**Voice Channels**

| name  | data  | details  |
|---|---|---|
| server_id  | integer  | not null, indexed, foreign key |
| created_at  | string | not null |

server_id refers to the server which the channel belongs to, a server from the servers table

***

**Messages**

| name  | data  | details  |
|---|---|---|
| channel_id  | integer | not null, indexed, foreign key |
| channel_type  | string | not null|
| author_id  | string | not null|
| body  | string | not null|

channel_id to refers to the channel in which the message was posted, a channel from one of the channel tables
since there are two types of channels, channel types helps determine which channel the channel_id belongs to
<br>
author_id refers to the author of the message, a user from the users table

***


**User/Server Join table**

| name  | data  | details  |
|---|---|---|
| user_id  | integer | not null, indexed, foreign key |
| server_id  | integer | not null, indexed, foreign key |

user_id refers to a user from the User Table
<br>
server_id refers to a Server from the Server Table

***

# BONUS DB

**Friends Join Table**

| name  | data  | details  |
|---|---|---|
| user_id  | integer | not null, indexed, foreign key |
| friend_id  | integer | not null, indexed, foreign key |

user_id refers to a user from the User Table
<br>
friend_id  refers to a user from the User Table
<br>
uniqueness on two col will be enforced to prevent friends from being added twice.  
***
