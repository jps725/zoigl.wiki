![database schema](https://github.com/jps725/zoigl/blob/main/images/zoigl-db-schema.png)

# Users
| Column Name    | Data Type     | Details          |
|----------------|---------------|------------------|
| id             | integer       | pk, not null     |
| username       | varchar(50)   | unique, not null |
| email          | varchar(50)   | unique, not null |
| hashedPassword | string.binary | not null         |
  
  * Users has many Images
  * Users has many Reviews
  * Users has many Breweries


# Images
| Column Name | Data Type |  Details                          |
|-------------|-----------|-----------------------------------|
| id          | integer   | pk, not null                      |
| userId      | integer   | FK references: Users.id, not null |
| beerId      | integer   | FK references: Beers.id           |
| breweryId   | integer   | FK references: Breweries.id       |
| imageUrl    | string    | not null                          |

  * Images belongs to Users
  * Images belongs to Beers
  * Images belongs to Breweries


# Breweries
| Column Name | Data Type   | Details                           |
|-------------|-------------|-----------------------------------|
| id          | integer     | pk, not null                      |
| name        | varchar(50) | not null                          |
| beerId      | integer     | FK references: Beers.id           |
| userId      | integer     | FK references: Users.id, not null |

  * Breweries has many Beers
  * Breweries belongs to Users
  * Breweries has many Events


# Beers
| Column Name | Data Type    | Details      |
|-------------|--------------|--------------|
| id          | integer      | PK, not null |
| name        | varchar(50)  | not null     |
| style       | varchar(30)  | not null     |
  
  * Beers has many Reviews
  * Beers belongs to Breweries 

# Events
| Column Name | Data Type    | Details                               |
|-------------|--------------|---------------------------------------|
| id          | integer      | PK, not null                          |
| eventType   | varChar(100) | not null                              |
| eventDate   | date         | not null                              |
| breweryId   | integer      | FK references: Breweries.id, not null |
| eventNotes  | string(256)  |                                       | 

  * Events belongs to Breweries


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
