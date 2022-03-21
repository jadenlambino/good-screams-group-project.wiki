
<img width="1169" alt="Screen Shot 2022-03-16 at 8 47 11 AM" src="https://user-images.githubusercontent.com/95773936/158633583-704ab204-d519-4e02-8961-3d066809af9a.png">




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
| Column      | DataType     | Details     |
|-------------|--------------|-------------|
| SerialId    | Int          | Pk Not Null |
| name        | Varchar(255) | Not Null    |
| rating      | Numeric(4,2) | Not Null    |
| releaseDate | Datetime     | Not Null    |
| description | Text         | Not Null    |
| budget      | Int          | Not Null    |
| revenue     | Int          | Not Null    |
| subGenreId  | Int          | Not Null    |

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

## Types
| Column   | DataType     | Details     |
|----------|--------------|-------------|
| SerialId | Int          | Pk Not Null |
| name     | Varchar(100) | Not Null    |

## Site
| Column   | DataType     | Details     |
|----------|--------------|-------------|
| SerialId | Int          | Pk Not Null |
| name     | Varchar(100) | Not Null    |

## Media
| Column   | DataType     | Details     |
|----------|--------------|-------------|
| SerialId | Int          | Pk Not Null |
| name     | Varchar(150) | Not Null    |
| key      | Varchar(150) | Not Null    |
| siteId   | Int          | Not Null FK |
| typeId   | Int          | Not Null FK |
| movieId  | Int          | Not Null Fk |

***Foreign Key "siteId" Reference Sites "Id"***

***Foreign Key "typeId" Reference Types "Id"***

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