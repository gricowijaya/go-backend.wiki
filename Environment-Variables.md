Environment variables is useful when you want to import the settings from server or any settings without going into the source code and hardcode the code if you change the configuration.  

you can just use an .env file, let's create the .env file first.

```bash
touch .env; touch .gitignore; echo ".env" >> .gitignore
```

After that we can create the .env file for managing the variables.
In golang we need to import the library called viper.  

```bash
go get github.com/spf13/viper
```

Keep in note that `.env` file should be uppercase we can create the first configuration just like this. We can copied the const configuration from the main function. 

```go
const (
	driverName     = "postgres"
	dataSourceName = "postgresql://postgres:password@localhost:5000/user_golang?sslmode=disable"
  serverAddress = "0.0.0.0:3940"
)
```

And migrated into the .env just like below.

```sh
DRIVER_NAME="postgres"
DATA_SOURCE_NAME="postgresql://postgres:password@localhost:5000/user_golang?sslmode=disable"
SERVER_ADDRESS="0.0.0.0:3940"
```

After we created the .env file then we can create an utility called `config.go`

```bash
touch util/config.go
```

In the util/config.go we can see create the viper configuration function.    

![create-load-config-function](./media/gif/create-load-config-function.gif)

Now run the `make server` and see how it goes!
