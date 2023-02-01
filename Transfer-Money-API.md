To implement the transfer money API we will need the procedure or the algorithm to transfer the money.   

sure we've already implement the transaction function in `Store` interface but now we will need the API service for creating for transaction.   

1. It should perform the transaction from the `FromAccount` and `ToAccount` 
1. It should reducing the money for the `FromAccount` and increasing the money for the `ToAccount` 
1. It should have the same currencies.

From the procedure and condition above we can implement the service. 

First of all we need to create the validator. Let's create the utility for checking a supported currency which will return a boolean value.   

```go
package util

// constant transaction in the USD 
const (
	USD = "USD"
	EUR = "EUR"
	CAD = "CAD"
)

// check the supported currency in user transaction
func IsSupportedCurrency(currency string) bool {
	switch currency {
	case USD, EUR, CAD:
		return true
	}
  return false
}
```

Now we create the custom validator API in the `api/` folder. This API is to validate the currencies from both account. Let's call the file `validator.go` and put this code below here.

```go
package api

import (
  "github.com/go-playground/validator/v10"
  "github.com/gricowijaya/go-transaction/util"
)

// this valid currency is checking the validation for the currency in the API 
// of transaction, this api will override the validator function and return 
// a boolean value for returning the ok true
var validCurrency validator.Func = func(fieldLevel validator.FieldLevel) bool {
  if currency, ok := fieldLevel.Field().Interface().(string); ok {
    return util.IsSupportedCurrency(currency) // true
  }
  return false
}
```

Now let's register the custom validator in the `server.go` file

```go
	// register the custom validation from the validator engine
	if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
		v.RegisterValidation("currency", validCurrency)
	}
```

Then we can create the API for the transaction api. Let's create a file called `transaction.go` and put it into `api/` folder. 

```go
package api

import (
	"database/sql"
	"fmt"
	"net/http"

	"github.com/gin-gonic/gin"
	db "github.com/gricowijaya/go-transaction/db/sqlc"
)

type transferRequest struct {
	FromAccountID int64  `json:"from_account_id" binding:"required",min=1`
	ToAccountID   int64  `json:"to_account_id" binding:"required",min=1`
	Amount        int64  `json:"amount" binding:"required",gt=0`                // greater than
	Currency      string `json:"currency" binding:"required,currency""` // the currency of both 2 account should create have the same data type.
}

// this transfer function will validate the currency FROM and TO account
// it is using the implementation of Store interface on Server struct
func (server *Server) createTransfer(ctx *gin.Context) {
	var req transferRequest
	if err := ctx.ShouldBindJSON(&req); err != nil {
		ctx.JSON(http.StatusBadRequest, errorResponse(err)) // return error in bad request
		return
	}

	// put the request body into the argument create transfer functions
	arg := db.TransferTXParams{
		FromAccountID: req.FromAccountID,
		ToAccountID:   req.ToAccountID,
		Amount:        req.Amount,
	}

	// store the data and check the nil
	result, err := server.store.TransferTX(ctx, arg)
	if err != nil {
		ctx.JSON(http.StatusInternalServerError, err)
	}

	ctx.JSON(http.StatusOK, result)
}
```

The code above will work but for consistency of the account entries we will need some function called `validAccount` and implement the function into the `Server` struct. 

```go
func (server *Server) validAccount(ctx *gin.Context, accountId int64, currency string) bool {
	account, err := server.store.GetAccount(ctx, accountId)
	if err != nil {
		if err == sql.ErrNoRows {
			ctx.JSON(http.StatusNotFound, errorResponse(err))
			return false
		}
		ctx.JSON(http.StatusInternalServerError, err)
		return false
	}
	if account.Currency != currency {
		err := fmt.Errorf("this account [%d] is not using the %s meanwhile the desired currency is %s", accountId, account.Currency, currency)
		ctx.JSON(http.StatusBadRequest, errorResponse(err))
		return false
	}
	return true
}
```

The function above should be used in the `CreateTransfer()` in the server. 

```go
...

// this transfer function will validate the currency FROM and TO account
// it is using the implementation of Store interface on Server struct
func (server *Server) createTransfer(ctx *gin.Context) {
	var req transferRequest
	if err := ctx.ShouldBindJSON(&req); err != nil {
		ctx.JSON(http.StatusBadRequest, errorResponse(err)) // return error in bad request
		return
	}

	// check the From Account
	if !server.validAccount(ctx, req.FromAccountID, req.Currency) {
		return
	}

	// check the To Account
	if !server.validAccount(ctx, req.ToAccountID, req.Currency) {
		return
	}

	// put the request body into the argument create transfer functions
	arg := db.TransferTXParams{
		FromAccountID: req.FromAccountID,
		ToAccountID:   req.ToAccountID,
		Amount:        req.Amount,
	}

...
```

After we implement all the function we should create the routes and test the transfer. 

```go
	router.POST("/transfer", server.createTransfer)
```

Now just use postman and test the transfer API.

![testing-transfer-api](./media/gif/testing-transfer-api)
