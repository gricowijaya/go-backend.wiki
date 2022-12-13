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
  gender string(10)
}

```

Save the above syntax as `user.dbml`. Now the above syntax is from the DBML or the database code for your database design. What's fun about it you don't have to use the mouse a lot to create a diagram of the database. Another cool thing about DBML we can create the SQL Query using the command line tools that they have right [here](https://www.dbml.org/cli/). The CLI program can be installed with the npm or yarn.  

using npm 

```bash
npm i -g @dbml/cli
```

using yarn

```bash
yarn global add @dbml/cli
```

## DBMS Setup

We will use [postgresql](https://www.postgresql.org/) Using the PostgreSQL to get create the database. In Mac Environment you install postgresql using [homebrew](https://brew.sh/)  

```bash
brew install postgresql
```

then start the service 
    
```bash
brew services start postgresql
```

In Linux you should read the distro documentation but i'll recommend this [arch postgresql](https://wiki.archlinux.org/title/PostgreSQL)

In windows you can use the WSL instead to follow the linux way to install it or you can follow this [windows installation](https://www.postgresql.org/download/windows/)   

If it's already installed then you can test the database with command

```bash
psql -v
```

## Golang Migrate 

After designing the database schema we can create the database with golang code using the [golang-migrate](https://github.com/golang-migrate/migrate). In the golang-migrate library documentation in the readme we can see that we can import the modules like this.

We can install the golang migrate using the command line we can install the binary program with this [documentation](https://github.com/golang-migrate/migrate/tree/master/cmd/migrate). 

In mac we can use

```
brew install golang-migrate
```

In windows we can install it with [scoop](https://scoop.sh/)

Install in linux you can install using [yay migrate program](https://aur.archlinux.org/packages/migrate) if using the arch base system. 

Or you can download the prebuilt binary using `curl`

```bash
curl -L https://github.com/golang-migrate/migrate/releases/download/$version/migrate.$platform-amd64.tar.gz | tar xvz
```

The Golang Migrate library is to define the database we will create to get the migration so that we can implement the REST API using the `GO PROGRAMMING`. 

If it's already installed then we can try to use the command of


```bash
migrate -v
```

it should be outputing the version of the program.  
After that we can create 


After that we can create the database setup to migrate using the `dbml cli` just like this. We need to create the up and down schemas for this migrations.

```bash
migrate create -ext sql -dir db/migrations -seq init_schema
```

With the command above we can generate the sequential migration in the `db/migrations`. The generated file is that `000001_init_schema.down.sql` for the down migration and for the up migrations it'll generate the `000001_init_schema.up.sql`.  

Now we have both of the down and up migrations file the next step is to create the generated up query by using the `dbml2sql` cli tools. Let's run the command just like below 

```bash
dbml2sql user.dmbl -o 000001_init_schema.up.sql
```

From the command above we can get the generated SQL just like below  

```sql

-- SQL dump generated using DBML (dbml-lang.org)
-- Database: PostgreSQL
-- Generated at: 2022-12-06T08:48:33.842Z

CREATE TABLE "Users" (
  "id" integer PRIMARY KEY,
  "email" varchar(50),
  "username" varchar(12),
  "password" varchar(20)
);

CREATE TABLE "UserDetails" (
  "id" integer PRIMARY KEY,
  "user_id" integer,
  "fullname" varchar(50),
  "phone" varchar(13),
  "gender" varchar(20)
);

ALTER TABLE "UserDetails" ADD FOREIGN KEY ("user_id") REFERENCES "Users" ("id");
```

Now in the Makefile we can write the command just like this.  

```make
createdb:
	createdb user-golang

dropdb:
	dropdb user-golang

migrateup:
	migrate -path db/migrations -database "postgresql://gricowijaya:rico12wijk5@localhost:5432/user-golang?sslmode=disable" --verbose up

migratedown:
	migrate -path db/migrations -database "postgresql://gricowijaya:rico12wijk5@localhost:5432/user-golang?sslmode=disable" --verbose down
```
From the above makefile we can see that the database is created by using the url of the datbase. Now let's go to the next step and that is creating  migrations with gorm. 

