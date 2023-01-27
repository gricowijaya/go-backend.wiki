Now we will learn to create the database locking. Let's implement the Test Driven Development approach in here. Let's the code in here. First of all we need to create understand why db lock is happening. Let's consider there's two database system such as this one. We can update by updating the account.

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

-- name: GetAccountForUpdate :one
SELECT * FROM accounts WHERE accounts.id = $1 LIMIT 1 FOR NO KEY UPDATE ;

-- name: AddAccountBalance :one
UPDATE accounts SET balance = balance + sqlc.arg(amount) WHERE id = sqlc.arg(id) RETURNING *;

-- name: ListAccounts :many
SELECT * FROM accounts order by id LIMIT $1 OFFSET $2;

-- name: UpdateAccount :one
UPDATE accounts SET balance = $2 WHERE accounts.id = $1 RETURNING *;

-- name: DeleteAccount :exec
DELETE FROM accounts WHERE accounts.id = $1;
```

After we created the query then we can create the function by using the `make sqlc` command we should update the go routine  

```go
	for i := 0; i < n; i++ {
		go func() {
			// this function return a result or an error
      ctx := context.Background()
			result, err := store.TransferTX(ctx, TransferTXParams{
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

```

We also need to use the AddAccountBalance function instead of updating and getting the function for the transaction flow. 

```go

		// get account balance -> Update Account balance using the locking mechanism
		result.FromAccount, err = q.AddAccountBalance(ctx, AddAccountBalanceParams{
			ID:     arg.FromAccountID,
			Amount: -arg.Amount,
		})
		if err != nil {
			return err
		}

		result.ToAccount, err = q.AddAccountBalance(ctx, AddAccountBalanceParams{
			ID:     arg.ToAccountID,
			Amount: arg.Amount,
		})

		if err != nil {
			return err
		}
```

We can also print the logger code by using the fmt package.  

```go
func TestTransferTx(t *testing.T) {
	store := NewStore(testDB)
	account1 := createRandomAccount(t)
	account2 := createRandomAccount(t)
	fmt.Println("Before >>", account1.Balance, account2.Balance)

	// run a concurrent goroutine
	n := 5 
	amount := int64(10)
	// send the channel into errors
	errs := make(chan error)
	// send the results into results
	results := make(chan TransferTXResult)
	existed := make(map[int]bool)
	for i := 0; i < n; i++ {
		go func() {
			// this function return a result or an error
      ctx := context.Background()
			result, err := store.TransferTX(ctx, TransferTXParams{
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

		// check the account balance
		fromAccount := result.FromAccount
		require.NotEmpty(t, fromAccount)
		require.Equal(t, account1.ID, fromAccount.ID)

		toAccount := result.ToAccount
		require.NotEmpty(t, toAccount)
		require.Equal(t, account2.ID, toAccount.ID)

		// check the balance of the account
		fmt.Println("After >>", fromAccount.Balance, toAccount.Balance)
		diff1 := account1.Balance - fromAccount.Balance
		diff2 := toAccount.Balance - account2.Balance
		require.Equal(t, diff1, diff2)
		require.True(t, diff1 > 0)
		require.True(t, diff1%amount == 0)
		k := int(diff1 / amount)
		require.True(t, k >= 1 && k <= n)
		require.NotContains(t, existed, k)
		existed[k] = true
	}

	// check the update balances
	updatedAccount1, err := testQueries.GetAccount(context.Background(), account1.ID)
	require.NoError(t, err)

	updatedAccount2, err := testQueries.GetAccount(context.Background(), account2.ID)
	require.NoError(t, err)
	fmt.Println("After >>", updatedAccount1.Balance, updatedAccount2.Balance)

	require.Equal(t, account1.Balance-int64(n)*amount, updatedAccount1.Balance)
	require.Equal(t, account2.Balance+int64(n)*amount, updatedAccount2.Balance)
}
```

To avoid deadlock when we are performing the update balance `from` account and `to` account. Here are the steps to run the avoid deadlock. 

Our program is creating the deadlock by performing transaction from one account to another account. Here's the transaction of the account. 

```sql
-- TX 1 from account1 to account2
BEGIN;

UPDATE accounts SET balance = balance - 10 WHERE id = 1 RETURNING *;
UPDATE accounts SET balance = balance + 10 WHERE id = 2 RETURNING *;

ROLLBACK;

-- TX 2 from account2 to account1
BEGIN;

UPDATE accounts SET balance = balance - 10 WHERE id = 2 RETURNING *;
UPDATE accounts SET balance = balance + 10 WHERE id = 1 RETURNING *;

ROLLBACK;
```

Now open the postgresql with two console and put the query order just like below.  

![two-database-demo](./media/gif/deadlock-transaction.gif)

You can also check the deadlock status in postgresql just like this.   

```sql
SELECT 
  a.application_name,
  l.relation::regclass,
  l.transactionid,
  l.mode,
  l.locktype,
  l.GRANTED,
  a.usename,
  a.query,
  a.pid
FROM pg_stat_activity a
JOIN pg_locks l ON l.pid = a.pid
WHERE a.application_name = 'psql'
ORDER BY a.pid;
```

![check-deadlock-gif](./media/gif/check-deadlock-gif.gif)

Now we can update the code to implement the deadlock scenario in the testing.

![implement-deadlock](./media/gif/implement-deadlock.gif)

We can implement the deadlock scenario for the testing.
 
The deadlock above is created because the bad query order such as transaction1 update account1 before account2. Meanwhile the other transaction also updating the same account at the same time. So we need to update the query order. 

```sql
-- TX 1 from account1 to account2
BEGIN;

UPDATE accounts SET balance = balance - 10 WHERE id = 1 RETURNING *;
UPDATE accounts SET balance = balance + 10 WHERE id = 2 RETURNING *;

ROLLBACK;

-- TX 2 from account2 to account1
BEGIN;

-- Here we reorder the id 1 first to be queried instead of id 2 
-- Because it'll be consistent to be created 
UPDATE accounts SET balance = balance + 10 WHERE id = 1 RETURNING *;
UPDATE accounts SET balance = balance - 10 WHERE id = 2 RETURNING *;

ROLLBACK;
```

Let's try the query order just like above in the psql console.

![resolve-deadlock-sql](./media/gif/resolve-deadlock-sql.gif)

As you can see that the query order is avoiding the deadlock using the commit statement is gone. Now we come to the conclusion that the order of update should be consistent by the account id.

We should always update in consistent order from the smaller accountID to the bigger accountID. We can modify our `store.go` code to create this validation with the checker. Let's the resolve the deadlock by updating the code below.

![implement-deadlock](./media/gif/resolve-deadlock.gif)

The code above works and the before and after amount is the same. The thing is the checker for from account and to account is to long. Let's create a function instead called `addMoney(ctx context, q, account1, amount1, account2, amount2)`.    

```go
/* 
* function addMoney is transfering the money from account1 to account2 
* also the reverse order
* taking parameteres of context, queries, from account and to account 
* with the amount they are carrying
*/ 
func addMoney(
	ctx context.Context,
	q *Queries,
	account1ID int64,
	amount1 int64,
	account2ID int64,
	amount2 int64,
) (account1 Accounts, account2 Accounts, err error) {
	account1, err = q.AddAccountBalance(ctx, AddAccountBalanceParams{
		ID:     account1ID,
		Amount: amount1,
	})
	if err != nil {
		return
	}

	account2, err = q.AddAccountBalance(ctx, AddAccountBalanceParams{
		ID:     account2ID,
		Amount: amount2,
	})
	return
}
```

After creating the function we can implement it like below.

![refactor-deadlock](./media/gif/refactor-deadlock.gif)


