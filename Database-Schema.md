DATABASE SCHEMA


## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| hashedPassword | string | not null |
| profilePhotoUrl | string |  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* SQLAlchemy `hasMany` `Posts` association
* SQLAlchemy `hasMany` `Comments` association
* SQLAlchemy `hasMany` `Likes` association
* SQLAlchemy `hasMany` `Follows` association


## `Posts`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| caption     | text       |  |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* `userId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
* SQLAlchemy `hasMany` `Photos` association
* SQLAlchemy `hasMany` `Comments` association
* SQLAlchemy `hasMAny` `Likes` association


## `Photos`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| postId      | integer    | not null, foreign key |
| photoKey     | string(S3)  | not null |
* `postId` references `Posts` table
* `photoKey` references `Amazon S3`
* SQLAlchemy `belongsTo` `Posts` association


## `Comments`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| postId      | integer    | not null, foreign key |
| userId      | integer    | not null, foreign key |
| content     | text       | not null |
* `userId` references `Users` table
* `postId` references `Posts` table
* SQLAlchemy `belongsTo` `Users` association
* SQLAlchemy `belongsTo` `Posts` association
* SQLAlchemy `hasMany` `Likes` association

## `Likes`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| postId   | integer    | foreign key |
| commentId   | integer    | foreign key |
* `userId` references `Users` table
 * SQLAlchemy `belongsTo` `Users` table 
* `postId` references `Posts` table 
 * SQLAlchemy `belongsTo` `Posts` table
* `commentId` references `Comments` table
 * SQLAlchemy `belongsTo` `Comments` table 

## `Follows`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| followerId  | integer   | not null, foreign key |
| followedId  | integer   | not null, foreign key |
* `followerId` references `Users` table
* `followedId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
