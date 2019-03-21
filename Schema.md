# **Database Schema**

***

**Users**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| username  | string  | not null|
| discord_id  | string  | not null, unique |
| session_token  | string  | not null,unique, indexed  |
| email  | string  | not null, unique,indexed  |
| password_digest  | string  | not null|
| img_url  | string | optional |
| created_at | string | not null |
| updated_at | string | not null |



username are not unique, multiple usernames can have the same name.
<br>
discord_id  is a combination of their discord_id  and a random number that will be generated and attached to their username as a unique identifier 

***


**Servers**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| server_name  | string  | not null, indexed |
| moderator_id | integer  | not null, indexed, foreign key |
| img_url  | string | optional |
| created_at | string | not null |
| updated_at | string | not null 

moderator_id references the creator of the server, a user from the users table

***

**Text Channels**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| server_id  | string  | not null, indexed, foreign key |
| channel_name  | string  | not null |
| created_at  | string | not null |
| created_at | string | not null |
| updated_at | string | not null 

server_id refers to the server which the channel belongs to, a server from the servers table

***

**Messages**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| channel_id  | integer | not null, indexed, foreign key |
| channel_type  | string | not null|
| author_id  | string | not null, foreign key, indexed|
| body  | string | not null|
| created_at | string | not null |
| updated_at | string | not null  

channel_id to refers to the channel in which the message was posted, a channel from one of the channel tables
since there are two types of channels, channel types helps determine which channel the channel_id belongs to
<br>
author_id refers to the author of the message, a user from the users table

***


**User/Server Join table**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| user_id  | integer | not null, indexed, foreign key |
| server_id  | integer | not null, indexed, foreign key |
| created_at | string | not null |
| updated_at | string | not null 

user_id refers to a user from the User Table
<br>
server_id refers to a Server from the Server Table

***
***

# BONUS DB
**Voice Channels**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| server_id  | integer  | not null, indexed, foreign key |
| channel_name  | string  | not null |
| created_at  | string | not null |
| created_at | string | not null |
| updated_at | string | not null 

server_id refers to the server which the channel belongs to, a server from the servers table


***

**Friends Join Table**

| name  | data  | details  |
|---|---|---|
| id  | integer  | not null, unique|
| user_id  | integer | not null, indexed, foreign key |
| friend_id  | integer | not null, indexed, foreign key |
| created_at | string | not null |
| updated_at | string | not null 

user_id refers to a user from the User Table
<br>
friend_id  refers to a user from the User Table
<br>
uniqueness on two col will be enforced to prevent friends from being added twice.  
***
