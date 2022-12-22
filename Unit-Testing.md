Creating Unit Testing is a foundation of TDD ( Test Driven Development ). This test driven development is purposing to create a testing unit with automation so we just need to see the result of the command `go test` instead of manually testing. First of all we can create the file called `user_test.go` in the directory of `./db/sqlc/`, Let's write it.

```
touch ./db/sqlc/user_test.go
```

The first code we need to write is just like this

```go
package db

import (
	"context"
	"database/sql"
	"log"
	"testing"
	"user-model-db/app/util"

	"github.com/stretchr/testify/require"
)

```

We need the module of [ require ](https://github.com/stretchr/testify/require) that purposes for validating the requirement in each element.

Also we will create a random user so we will need to create a code for generating the random User, let's call it `func createRandomUser()` the function will be coded just like below.

```go
func createRandomUser(t *testing.T) User { 
	arg := CreateUserParams{
		// reference : https://stackoverflow.com/questions/60792313/unable-to-use-type-string-as-sql-nullstring
		Email:    sql.NullString{String: util.RandomOwner(), Valid: true},
		Username: sql.NullString{String: util.RandomOwner(), Valid: true},
		Password: sql.NullString{String: "super-password", Valid: true},
	}

	user, err := testQueries.CreateUser(context.Background(), arg)
	require.NoError(t, err)   // check the error must be nil
	require.NotEmpty(t, user) // user should be not an empty object

	require.Equal(t, arg.Email, user.Email)
	require.Equal(t, arg.Password, user.Password)
	require.Equal(t, arg.Username, user.Username)
  
  return user
}
```

In the above code we are creating a random user as you can see there are the `require.Equal in the syntax` which means that is for validating the user value is equal to one another.

Then after that we can create the Test Function that will call the `createRandomUser(*testing.T) User` function.

```go
func TestCreateUser(t *testing.T) {
  createRandomUser(t);
}
```

Now let's run the file with `go test -v -cover ./...` here go will scan all the file and searches for the Test File.

Now let's proceed to the next Operation and that is getting the User (Read). The next operation is to create the Test file first just like below to get only one user. First in the Function we need to call the create random user for the test case example.  

```go
func TestGetOneUser(t *testing.T) {
  createUser := createRandomUser(t);  
  user, err := testQueries.GetOneUser(context.Background(), createUser.ID)
  if (err != nil) { 
    log.Fatal(err)
  }

  require.Equal(t, createUser.ID, user.ID)
  require.Equal(t, createUser.Email, user.Email)
  require.Equal(t, createUser.Password, user.Password)
  require.Equal(t, createUser.Username, user.Username)
}
```

After the Get One User we can do testing for the update operation function. We will create just like this.

```go
func TestUpdateEmail(t *testing.T) { 
  createUser := createRandomUser(t)

  arg := UpdateEmailParams{
    ID: createUser.ID,
    Email: createUser.Email,
  }

  err := testQueries.UpdateEmail(context.Background(), arg)

  if (err !=nil ) { 
    log.Fatal(err)
  }
}
```

The Update email will test the the UpdateEmail function that'll update the value if there's an error we will log an error. Now we can try to Test the `DeleteUser` function. just like below.    

```go

func TestDeleteUser(t *testing.T) {
  createUser := createRandomUser(t)

  err := testQueries.DeleteUser(context.Background(), createUser.ID)
  if err != nil { log.Fatal(err) }

  // for checking the user that we create
  checkUser, err := testQueries.GetOneUser(context.Background(), createUser.ID)
  require.Error(t, err)
  require.Empty(t, checkUser)
}
```

Now let's update the makefile to add the `test` command just like below.


```make
createdb:
	docker exec -it docker-user-golang-database-1 createdb --username=postgres --owner=postgres user_golang

dropdb:
	docker exec -it docker-user-golang-database-1 dropdb --username=postgres user_golang

migrateup:
	migrate -path db/schemas -database "postgresql://postgres:password@localhost:5433/user_golang?sslmode=disable" --verbose up

migratedown:
	migrate -path db/schemas -database "postgresql://postgres:password@localhost:5433/user_golang?sslmode=disable" --verbose down

sqlc:
	docker run --rm -v ${CURDIR}:/src -w /src kjconroy/sqlc generate

test: 
	go test -v -cover ./...
```

so after we save the makefile we can just type `make test` instead of `go test -v cover ./...`

Now Let's Test it!

![result](./media/image/make-test-result.png)
