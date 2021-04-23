![database schema](https://github.com/jps725/zoigl/blob/main/images/zoigl-db-schema.png)

# Users

| Column Name    | Data Type     | Details          |
|----------------|---------------|------------------|
| id             | integer       | pk, not null     |
| username       | varchar(50)   | unique, not null |
| email          | varchar(50)   | unique, not null |
| hashedPassword | string.binary | not null         |

# Images
