# Database Schema

## Users
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| email           | string        | not null, indexed, unique|
| password_digest | string        | not null, indexed        |
| session_token   | string	  | not null, indexed, unique|
| share_with      | []user_id	  |                          | <-- array of user_ids
| dosage          | integer       | not null                 | <-- in mLs
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |

## Infusions
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| date            | date          | not null                 |
| dose            | integer       | not null                 |<-- in mLs
| bleed_id        | []integer	  | indexed                  |<-- may have multiple bleeds per infusion
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |

## Bleed
| Column Name     | Data Type     | Details                  |
| --------------- |:-------------:| ------------------------:|
| id              | integer       | not null, primary key    |
| date            | date          | not null                 |
| location        | string        | not null                 |
| created_at      | datetime	  | not null                 |
| updated_at      | datetime	  | not null                 |