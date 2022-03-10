<img width="1073" alt="Screen Shot 2022-03-07 at 4 24 45 PM" src="https://user-images.githubusercontent.com/95773936/157771245-56fd2515-9f4e-46de-afd3-97b1f1baf6a5.png">


## Users
| Column       | DataType     | Details     |
|--------------|--------------|-------------|
| SerialId     | Int          | Pk Not Null |
| firstName    | Varchar(50)  | Not Null    |
| lastName     | Varchar(50)  | Not Null    |
| email        | Varchar(255) | Not Null    |
| hashPassword | Binary       | Not Null    |

## SubGenre
| Column   | DataType    | Details     |
|----------|-------------|-------------|
| SerialId | Int         | Pk Not Null |
| name     | Varchar(50) | Not Null    |

## Movies
| Column     | DataType     | Details     |
|------------|--------------|-------------|
| SerialId   | Int          | Pk Not Null |
| name       | Varchar(255) | Not Null    |
| subGenreId | Int          | Not Null FK |
| rating     | Numeric(4,2) |             |

## Lists
| Column   | DataType     | Details     |
|----------|--------------|-------------|
| SerialId | Int          | Pk Not Null |
| name     | Varchar(255) | Not Null    |
| userId   | Int          | Not Null FK |

## Reviews
| Column   | DataType | Details     |
|----------|----------|-------------|
| SerialId | Int      | Pk Not Null |
| content  | Text     | Not Null    |
| userId   | Int      | Not Null FK |
| movieId  | Int      | Not Null FK |

## Join Tables

### MoviesList
| Column   | DataType | Details     |
|----------|----------|-------------|
| SerialId | Int      | Pk Not Null |
| moviesId | Int      | Not Null FK |
| listId   | Int      | Not Null FK |

###FavGenre

| Column     | DataType | Details     |
|------------|----------|-------------|
| SerialId   | Int      | Pk Not Null |
| userId     | Int      | Not Null FK |
| subGenreId | Int      | Not Null FK |