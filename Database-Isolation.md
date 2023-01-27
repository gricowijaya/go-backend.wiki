The ACID Property should be implemented. If the Database Isolation is perfect then the all concurrent transaction will not affect each other. the inteference is Called Read Phenomenon.

1. Dirty Read. 
2. Non Repeatable Read.
3. Phantom Read.
4. Serialization Anomaly.

There are four standard isolation level by ANSI.

1. READ UNCOMMITED => transaction can see data written by other.
2. READ COMMIT => can see data by committed transaction
3. REPEATABLE READ => read query always return same result
4. SERIAZABLE => same result transaction serially instead concurrently.

Let's update the yaml file for the docker container we've created before. 

```yaml
version: '3.8'
services:
  user-golang-database-postgres:
    image: postgres:14.1-alpine
    restart: always
    environment:
      - POSTGRES_USER=postgres
      - POSTGRES_PASSWORD=password
    ports:
      - '5000:5432'
    volumes:
      - db:/var/lib/postgresql/data

  user-golang-database-mysql:
    image: mysql:8
    restart: always
    environment:
      - MYSQL_ROOT_PASSWORD=secret-password
      - MYSQL_USER=mysql
      - MYSQL_PASSWORD=password
      - MYSQL_DATBASE=user_golang_mysql
    ports:
      - '3307:3306'
    expose:
      - '3307'
    volumes:
      - my-db:/var/lib/mysql

volumes:
  db:
    driver: local
  my-db:
    driver: local
```

Let's up the service of the databases for mysql and postgres, Here's the demo.

![create-mysql-instance](./media/gif/create-mysql-instance.gif)

We can try to create the isolation level in mysql but you need to setup for the mysql first.

Now let's learn isolation in postgresql.

Let's open two postgresql console session. 

There are a few isolation in database which we implement the isolation such as `repeatable read`, `read committed`, `read uncommitted`, `serializable`. the behaviour of this isolation can be check later. 

Let's try the repeatable read first. Don't forget to begin every transaction in every console.

do this sql command below

```sql
BEGIN;
SHOW TRANSACTION ISOLATION LEVEL; 
```

Here's the demo.

![first-level](./media/gif/first-level.gif)

As you can see the default isolation level in database is repeatable read. Let's change the isolation level into the next level. 


## READ UNCOMMITTED

```sql
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
```

Here's the demo.

![change-level-to-read-uncommitted](./media/gif/change-level-to-read-uncommitted.gif)

The next one is to run the repeatable read

## REPEATABLE READ

```sql
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
```

Here's the demo.

![change-level-to-repeatable-read](./media/gif/change-level-to-repeatable-read.gif)

The next one is the serializable

## SERIALIZABLE

```sql
SET TRANSACTION ISOLATION LEVEL SERIALIZABLE;
```

Here's the demo

![change-level-to-serializable](./media/gif/change-level-to-serializable.gif)

