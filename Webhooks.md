https://plaid.com/docs/transactions/webhooks/#introduction

## Polling
When you first connect an Item in Link, transactions data will not immediately be available. INITIAL_UPDATE and HISTORICAL_UPDATE are both webhooks that fire shortly after an Item has been initially linked and initialized with the Transactions product. These webhooks will let you know when your transactions are ready. 

### INITIAL_UPDATE
[INITIAL_UPDATE](https://plaid.com/docs/api/webhooks/#transactions-initial_update) fires first, after Plaid has successfully pulled 30 days of transactions for an Item. 

### HISTORICAL_UPDATE
The [HISTORICAL_UPDATE](https://plaid.com/docs/api/webhooks/#transactions-historical_update) webhook fires next, once all historical transactions data is available. It typically takes about 10 seconds for INITIAL_UPDATE to fire and 1-2 minutes for HISTORICAL_UPDATE to fire.

### Errors
If you attempt to call `/transactions/get` before `INITIAL_UPDATE` has fired, you will get a `PRODUCT_NOT_READY` error. If you attempt to call `/transactions/get` after `INITIAL_UPDATE` has fired, but before `HISTORICAL_UPDATE` has fired, you will only be able to receive the last 30 days of transaction data. If you did not initialize the Item with Transactions, your first call to `/transactions/get` will result in a `PRODUCT_NOT_READY` error and kick off the process of readying transactions. You can then listen for the `INITIAL_UPDATE` or `HISTORICAL_UPDATE` webhooks to begin receiving transactions.