DATABASE SCHEMA

![andromedaDia](https://user-images.githubusercontent.com/67036337/109686995-d240e300-7b50-11eb-8884-df3abc7dfba7.png)
## `Users`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| username    | string    | not null, unique |
| email       | string    | not null, unique |
| hashedPassword | string | not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |
* unique constraint on `username`
* unique constraint on `email`
* SQLAlchemy `belongsToMany` `Products` association
* SQLAlchemy `hasMany` `Reviews` association
* SQLAlchemy `hasMany` `Ratings` association


## `Products`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| description     | text       |not null |
| hasPurch     | boolean       |not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* SQLAlchemy `belongsToMany` `Users` association
* SQLAlchemy `hasMany` `Reviews` association
* SQLAlchemy `hasMAny` `Photos` association

## `userProducts`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| productId     | integer  |not null, foreign key |
| userId     | integer  |not null, foreign key |
|quantity    | integer  |not null |
| reviews     | text      |nullable |
| ratings    |integer     |nullable |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


* `productId` references `Products` table
* `userId` references `Users` table

## `Orders`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| productId     | integer  |not null, foreign key |
| userId     | integer  |not null, foreign key |
|quantity    | integer  |not null |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


* `productId` references `Products` table
* `userId` references `Users` table

## `tags`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |


* SQLAlchemy `belongsToMany` `Products` association

## `productTags`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| productId     | integer  |not null, foreign key |
| tagId     | integer  |not null, foreign key |
| createdAt | datetime | not null |
| updatedAt | datetime | not null |

* `productId` references `Products` table
* `tagId` references `Tags` table




## `Photos`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| postId      | integer    | not null, foreign key |
| photoKey     | string(S3)  | not null |
* `postId` references `Products` table
* `photoKey` references `Amazon S3`
* SQLAlchemy `belongsTo` `Products` association


***

maybe have(?)

## `Reviews`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
|productId      | integer    | not null, foreign key |
| userId      | integer    | not null, foreign key |
| content     | text       | not null |
* `userId` references `Users` table
* SQLAlchemy `belongsTo` `Users` association
* `productId` references `Products` table
* SQLAlchemy `belongsTo` `Products` association
* SQLAlchemy `hasOne` `Ratings` association

## `Ratings`
| column name | data type | details               |
| ----------- | --------- | --------------------- |
| id          | integer    | not null, primary key |
| userId      | integer    | not null, foreign key |
| reviewId   | integer    | foreign key |

* `userId` references `Users` table
 * SQLAlchemy `belongsTo` `Users` table 
* `reviewId` references `Reviews` table 
 * SQLAlchemy `belongsTo` `Reviews` table

