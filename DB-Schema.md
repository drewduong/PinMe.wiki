# Database Schema

## User
* id - Integer, primary key
* username - String, not-nullable, unique
* email - String, not-nullable, unique
* first name - String, not-nullable
* last name - String, not-nullable
* hashed password - String, not-nullable
  * rel - pins
  * rel - boards

## Pins
* id
* pin
* userId - Integer, foreign key -> User[questions]
  * rel - belongs to one board
  * rel - belongs to one user


## Boards
* id - Integer, primary key
* userId - Integer, foreign key -> User[boards]
* pinId - Integer, foreign key -> Question[answers]
  * rel - has many pins
  * rel - belongs to one user
