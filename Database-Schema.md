
<img width="1440" alt="Screen Shot 2022-03-16 at 1 56 20 AM" src="https://user-images.githubusercontent.com/95773936/158623368-2b80198a-fdbe-4040-897a-0d54a0c9e012.png">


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

***Foreign Key "subGenreId" Reference subGenre "Id"***

## Lists
| Column   | DataType     | Details     |
|----------|--------------|-------------|
| SerialId | Int          | Pk Not Null |
| name     | Varchar(255) | Not Null    |
| userId   | Int          | Not Null FK |

***Foreign Key "userId" Reference Users "Id"***

## Reviews
| Column   | DataType | Details     |
|----------|----------|-------------|
| SerialId | Int      | Pk Not Null |
| content  | Text     | Not Null    |
| userId   | Int      | Not Null FK |
| movieId  | Int      | Not Null FK |

***Foreign Key "userId" Reference User "Id"***

***Foreign Key "movieId" Reference Movies "Id"***

## Join Tables

### MoviesList
| Column   | DataType | Details     |
|----------|----------|-------------|
| SerialId | Int      | Pk Not Null |
| moviesId | Int      | Not Null FK |
| listId   | Int      | Not Null FK |

***Foreign Key "moviesId" Reference Movies "Id"***

***Foreign Key "listId" Reference Lists "Id"***

### FavGenre

| Column     | DataType | Details     |
|------------|----------|-------------|
| SerialId   | Int      | Pk Not Null |
| userId     | Int      | Not Null FK |
| subGenreId | Int      | Not Null FK |

***Foreign Key "userId" Reference Users "Id"***

***Foreign Key "subGenreId" Reference SubGenre "Id"***