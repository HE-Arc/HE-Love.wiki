# Base de données

## User

| Id | LastName | FirstName | BirthDate | Gender | Description | Formation |
|:--:|:--------:|:---------:|:---------:|:------:|:-----------:|:---------:|
|    |          |           |           |        |             |           |

Relations multiples
- Photos (max 6) (blob) to be compressed
- Interests (possible multiple)
- GenderInterest (possible multiple)

## Event

| Id | Title | Date | Description (md) |
|:--:|:-----:|:----:|:----------------:|
|    |       |      |                  |

## Chat

| Id | User_Id_Sender | User_Id_Receiver | Message | Date |
|:--:|:----------:|:------------:|:-------:|:----:|
|    |            |              |         |      |

## Match (N:N)

| Id | User_Id | User_Id | Date | LastMessageDate |
|:--:|:-----:|:-----:|:----:|:---------------:|
|    |       |       |      |                 |

## Gender (a populer nous-même)

| Id  | Description |
|:---:|:-----------:|
|  1  |    Homme    |
|  2  |    Femme    |
|  3  |    Trans    |
|  4  | Non_binary  |
|  5  |    none     |
|  6  | bissexuelle |
|  7  | assexuelle  |
| ... |  ...        |


## Interests (à populer nous-même)

| Id  |   Description    |
|:---:|:----------------:|
|  1  | Prendre un verre |
|  2  |       Café       |
|  3  |      Matin       |
|  4  |    Après-midi    |
|  5  |      Bière       |
| ... |   ...            |


## User_interest (N:N)

| Id  | User_ID | Interest_ID |
|:---:|:-------:|:-----------:|
|     |         |             |

## User_gender_interest (N:N)

| Id  | User_ID | Gender_ID |
|:---:|:-------:|:---------:|
|     |         |           |

## User_Pictures (1:N)

| Id  | User_ID | File (blob) |
|:---:|:-------:|:-----------:|
|     |         |             |