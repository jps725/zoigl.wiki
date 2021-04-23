![database schema](https://github.com/jps725/zoigl/blob/main/images/zoigl-db-schema.png)

# Users
| Column Name    | Data Type     | Details          |
|----------------|---------------|------------------|
| id             | integer       | pk, not null     |
| username       | varchar(50)   | unique, not null |
| email          | varchar(50)   | unique, not null |
| hashedPassword | string.binary | not null         |


# Images
| Column Name | Data Type |  Details                          |
|-------------|-----------|-----------------------------------|
| id          | integer   | pk, not null                      |
| userId      | integer   | FK references: Users.id, not null |
| beerId      | integer   | FK references: Beers.id           |
| breweryId   | integer   | FK references: Breweries.id       |
| imageUrl    | string    | not null                          |


# Breweries
| Column Name | Data Type   | Details                           |
|-------------|-------------|-----------------------------------|
| id          | integer     | pk, not null                      |
| name        | varchar(50) | not null                          |
| beerId      | integer     | FK references: Beers.id           |
| userId      | integer     | FK references: Users.id, not null |


# Beers
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| id          | integer      | PK, not null |
| name        | varchar(50)  | not null     |
| style       | varchar(30)  | not null     |


# Events
| Column Name | Data Type    | Details                               |
|-------------|--------------|---------------------------------------|
| id          | integer      | PK, not null                          |
| eventType   | varChar(100) | not null                              |
| eventDate   | date         | not null                              |
| breweryId   | integer      | FK references: Breweries.id, not null |
| eventNotes  | string(256)  |                                       | 


#Beers
| Column Name | Data Type | Details                           |
|-------------|-----------|-----------------------------------|
| id          | integer   | PK, not null                      |
| userId      | integer   | FK references: Users.id, not null |
| beerId      | integer   | FK references: Beers.id, not null |
| review      | string    |                                   |
| checkin     | boolean   | default: false                    |
| rating      | integer   | not null                          |
