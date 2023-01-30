Let's implement the GIN framework into our program. The goals is to create the REST API that can perform CRUD into the accounts table. 

First of all we need to create the folder called api. 

```bash
mkdir api
```

Then we will create the server configuration for creating the restful enpdoint.

```bash
touch api/server.go
```

inside the `api/server.go` we can see that the purpose of the file is to create the server configuration. Let's code the `api/server.go` 

![create-server-go](./media/gif/create-server-go.gif)

And after that we can create the handler

![create-server-go](./media/gif/create-handler-go.gif)

if we already create the server then we need to create the main.go file.

```go
package main

import (
	"database/sql"
	"log"

	db "github.com/gricowijaya/go-transaction/db/sqlc"
	"github.com/gricowijaya/go-transaction/api"
	_ "github.com/lib/pq"
)

const (
	driverName     = "postgres"
	dataSourceName = "postgresql://postgres:password@localhost:5000/user_golang?sslmode=disable"
  serverAddress = "0.0.0.0:3940"
)

func main() {
  // connect to the database
  conn, err := sql.Open(driverName, dataSourceName)
	if err != nil {
		log.Fatal("Cannot Connect to the Database because ", err)
	}

  store := db.NewStore(conn)
  server := api.NewServer(store)

  err = server.Start(serverAddress)
  if err != nil {
    log.Fatal("Cannot start server -> ", err)
  }
}
```

Don't forget to update the makefile.  

```make
server:
  go run main.go
```

start the server by typing the `make server` 

Now you can test the request in postman.
