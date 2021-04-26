![database schema](https://github.com/jps725/zoigl/blob/main/images/zoigl-db-schema.png)

# Users
| Column Name    | Data Type     | Details          |
|----------------|---------------|------------------|
| id             | integer       | pk, not null     |
| username       | varchar(50)   | unique, not null |
| email          | varchar(50)   | unique, not null |
| hashedPassword | string.binary | not null         |
| breweryName    | varchar(100)  | unique           |
  
  * Users has many Images
  * Users has many Reviews
  * Users has many Beers
  * Users has many Events


# Images
| Column Name | Data Type    |  Details                          |
|-------------|--------------|-----------------------------------|
| id          | integer      | pk, not null                      |
| userId      | integer      | FK references: Users.id, not null |
| beerId      | integer      | FK references: Beers.id           |
| imageType   | varchar(25)  |                                   |
| imageUrl    | string       | not null                          |

  * Images belongs to Users
  * Images belongs to Beers


# Beers
| Column Name | Data Type    | Details                            |
|-------------|--------------|------------------------------------|
| id          | integer      | PK, not null                       |
| name        | varchar(50)  | not null                           |
| style       | varchar(30)  | not null                           |
| userId      | integer      | FK references: Users.id, not null  |
| status      | varchar(25)  | not null                           |
  
  * Beers has many Reviews
  * Beers belongs to Users
   

# Events
| Column Name | Data Type    | Details                               |
|-------------|--------------|---------------------------------------|
| id          | integer      | PK, not null                          |
| eventType   | varChar(100) | not null                              |
| eventDate   | date         | not null                              |
| userId      | integer      | FK references: Users.id, not null     |
| eventNotes  | string(256)  |                                       | 

  * Events belongs to Users


# Reviews
| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | PK, not null                      |
| userId      | integer   | FK references: Users.id, not null |
| beerId      | integer   | FK references: Beers.id, not null |
| review      | string    |                                   |
| checkin     | boolean   | default: false                    |
| rating      | integer   | not null                          |

  * Reviews belongs to Users
  * Reviews belongs to Beers
