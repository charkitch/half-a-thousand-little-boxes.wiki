The underlying database tables and their respective column information are listed below. Half-A-Thousand-Little-Boxes wouldn't be anywhere without our schema!

# Database Schema

## Users
| Column Name   | Data-Type          | Comment |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, unique, not null  |
| username     | string      |   unique, not null  |
| session token     | string | not needed as unique, not null  |
| password digest | string     |    not unique, not null  |
| email |        string | unique, not null |
| icon image url | string | null: false, set default in model. 
| header image url | string | optional?
| bio | string | optional, this table feels pretty big at this point
|time stamps | default | `` |
index on username| integer | for speedy lookup during login and DB level username, not null
index on email | integer | just for enforcing uniqueness on the database level, not null
index on session token | int | for lookup when we query current user, not null

## Followings
| Column Name   | Data-Type          | Comment |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, unique, not null  |
| follower id   | integer      |   foreign key, unique for followee to follower, not null  |
| followee id   | integer  | foreign key, unique for follower to folowwee, not null  |
| index on follower | integer    |  for both uniqueness and lookup of relationship, not null  |
| index on followee | integer    |  for both uniqueness and lookup of relationship, not null  |

## Frames
| Column Name   | Data-Type          | Comment |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, unique, not null  |
| url id   | string      |   unique, not null  |
| photographer id | integer     |  not null |
| title | string | allowed to be or not to be
| caption | text | null allowed, totes optional
| index on photographer id | integer | for uniqueness, not null
| timestamps | def | --

*Frames have_one_attached, AWS hosted image.

## Taggings  > Bonus
| Column Name   | Data-Type          | Comment |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, unique, not null  |
| tag id    | integer    |  foreign id, not null |
| tagged photo id   | integer | foreign id, not null  |



## Tags > Bonus
| Column Name   | Data-Type          | Comment |
| ------------- |:-------------:| -----:|
| id    | integer | primary key, unique, not null  |
| tag body | string | not null 
|index on body | integer | get all those tags fast!, not null








