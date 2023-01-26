## Database Transaction

Database Transaction is purposing for performing transaction in the database from our code.  

The procedure is simple "we will perform a transaction if there's any transaction that is not consistent or ambigous value we will not perform the transaction"

That gives us the idea to create a transaction. Mainly to do transaction we should have two actors and account balance. The actors is `Buyer` and `Seller`. Let's think the buyer as `Account1` and the Seller as `Account2`. Here we should create the Entries model, Transfer model and the Account model. 

```dbml
Table accounts as A { 
  id bigserial [pk]
  owner varchar [not null]
  balance bigint [not null]
  currency varchar [not null]
  created_at timestamp [not null]
  Indexes { 
    owner
  }
}

Table entries {
  id bigserial [pk]
  account_id bigint [ref: > A.id, not null]
  amount bigint [not null]
  created_at timestamp [not null, default: `now()`]
  Indexes { 
    account_id
  }
}

Table transfers { 
  id bigserial [pk]
  from_account_id bigint [ref: > A.id, not null]
  to_account_id bigint [ref: > A.id, not null]
  amount bigint [not null]
  created_at timestamp [not null, default: `now()`]
  Indexes { 
    from_account_id
    to_account_id
    ( from_account_id, to_account_id)
  }
}
```

From the code above compile into sql with `dbml2sql`. After that we can provide the sql query for creating the migration. 

after we migrate all the sql we can provide the database query for the database. Here's the query to be start with.  

1. `accounts.sql`

```sql

-- name: CreateAccount :one
INSERT INTO accounts (
  owner,
  balance,
  currency
) VALUES (
  $1, $2, $3
) RETURNING *;

-- name: GetAccount :one
SELECT * FROM accounts WHERE accounts.id = $1 LIMIT 1;

-- name: ListAccounts :many
SELECT * FROM accounts order by id LIMIT $1 OFFSET $2;

-- name: UpdateAccount :one
UPDATE accounts SET balance = $2 WHERE accounts.id = $1 RETURNING *;

-- name: DeleteAccount :exec
DELETE FROM accounts WHERE accounts.id = $1;
```

2. `entries.sql`

```sql
-- name: CreateEntries :one
INSERT INTO entries (
  account_id,
  amount
) VALUES (
  $1, $2 
) RETURNING *;

-- name: GetEntries :one
SELECT * FROM entries WHERE entries.id = $1 LIMIT 1;

-- name: ListEntries :many
SELECT * FROM entries order by id LIMIT $1 OFFSET $2;

-- name: UpdateEntries :one
UPDATE entries SET amount = $2 WHERE entries.id = $1 RETURNING *;

-- name: DeleteEntries :exec
DELETE FROM entries WHERE entries.id = $1;
```

3. `transfers.sql`

```sql
-- name: CreateTransfer :one
INSERT INTO transfers (
  from_account_id,
  to_account_id,
  amount
) VALUES (
  $1, $2 ,$3
) RETURNING *;

-- name: GetTransfer :one
SELECT * FROM transfers WHERE transfers.id = $1 LIMIT 1;

-- name: ListTransfer :many
SELECT * FROM transfers order by id LIMIT $1 OFFSET $2;

-- name: UpdateTransfer :one
UPDATE transfers SET amount = $2 WHERE transfers.id = $1 RETURNING *;

-- name: DeleteTransfer :exec
DELETE FROM transfers WHERE transfers.id = $1;
```

after we create the query we can start using the makefile for sqlc for creating the CRUD Functions.

```bash
make sqlc 
```

After creating the sqlc program we can use the create the function for the transactions.

Now Let's code the transactions testing for implementing the transactions.

```go
package db

import (
	"context"
	"testing"

	"github.com/stretchr/testify/require"
)

func TestTransferTx(t *testing.T) {
	store := NewStore(testDB)
	account1 := createRandomAccount(t)
	account2 := createRandomAccount(t)

	// run a concurrent goroutine
	n := 5
	amount := int64(10)
	// send the channel into errors
	errs := make(chan error)
	// send the results into results
	results := make(chan TransferTXResult)
	for i := 0; i < n; i++ {
		go func() {
			// this function return a result or an error
			result, err := store.TransferTX(context.Background(), TransferTXParams{
				FromAccountID: account1.ID,
				ToAccountID:   account2.ID,
				Amount:        amount,
			})
			// send data into error
			errs <- err
			// send data into results
			results <- result
		}()
	}

	// check the results
	for i := 0; i < n; i++ {
		// error from the channel
		err := <-errs
		require.NoError(t, err)

		// result from the channel
		result := <-results
		transfer := result.Transfer
		require.NotEmpty(t, transfer)
		require.Equal(t, account1.ID, transfer.FromAccountID)
		require.Equal(t, account2.ID, transfer.ToAccountID)
		require.Equal(t, amount, transfer.Amount)
		require.NotZero(t, transfer.ID)
		require.NotZero(t, transfer.CreatedAt)

		// check the transafer in the database
		_, err = store.GetTransfer(context.Background(), transfer.ID)
		require.NoError(t, err)

		//check the account entries from
		fromEntry := result.FromEntry
		require.NotEmpty(t, fromEntry)
		require.Equal(t, account1.ID, fromEntry.AccountID)
		require.Equal(t, -amount, fromEntry.Amount) // money is going out
		require.NotZero(t, fromEntry.ID)
		require.NotZero(t, fromEntry.CreatedAt)

		_, err = store.GetEntries(context.Background(), fromEntry.ID)
		require.NoError(t, err)

		//check the account entries
		toEntry := result.ToEntry
		require.NotEmpty(t, toEntry)
		require.Equal(t, account2.ID, toEntry.AccountID) // to accountID
		require.Equal(t, amount, toEntry.Amount)         // money is going in
		require.NotZero(t, toEntry.ID)
		require.NotZero(t, toEntry.CreatedAt)

		_, err = store.GetEntries(context.Background(), toEntry.ID)
		require.NoError(t, err)

		// TODO check the account balance
	}
}
```

After put the code then we can try to go test the code with this.  

```bash
make test
```

It should be all passed.

