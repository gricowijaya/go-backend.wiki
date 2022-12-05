Now Let's design the database to learn about creating the User CRUD API with Golang. First of all let's create a database design with [DB Diagram](https://dbdiagram.io) it uses code to create a diagram database.   


Here we create two table called Users and User Details below are the code for it 

```txt
Table Users { 
  id integer PK
  email string(50)
  username string(12)
  password string(20)
}

Table UserDetails {
  id integer PK
  user_id integer [ref: - Users.id]
  fullname string(50)
  phone string(13)
  gender enum
}

```

We will use [postgresql](https://www.postgresql.org/) 

After designing the database schema we can create the database with golang code using the [golang-migrate](https://github.com/golang-migrate/migrate). 

In the golang-migrate library documentation in the readme we can see that we can import the modules like this.

```go
import (
    "github.com/golang-migrate/migrate/v4"
    "github.com/golang-migrate/migrate/v4/database/postgres"
    "github.com/golang-migrate/migrate/v4/source/github"
)

func main() {
    m, err := migrate.New(
        "github://mattes:personal-access-token@mattes/migrate_test",
        "postgres://localhost:5432/database?sslmode=enable")
    m.Steps(2)
}

```

The Golang Migrate library is to define the database we will create. 

