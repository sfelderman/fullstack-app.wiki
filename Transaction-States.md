# Transaction States
Transactions that are not done are put in `pending`. When switch from `pending` true to false, it triggers a WEBHOOK https://plaid.com/docs/transactions/transactions-data/#handling-pending-and-posted-transactions.

## Switching from Pending
Plaid does not model the transition of a pending to posted transaction as a state change for an existing transaction; instead, the posted transaction is a new transaction with a `pending_transaction_id` field that matches it to a corresponding pending transaction. When a pending transaction is converted to a posted transaction, Plaid removes the pending transaction, sends a [TRANSACTIONS_REMOVED webhook](https://plaid.com/docs/api/webhooks/#transactions-transactions_removed), and returns the new, posted transaction. The posted transaction will have a `pending_transaction_id` field whose value is the `transaction_id` of the now-removed pending transaction. The posted transaction’s date will reflect the date the transaction was posted, which may differ from the date on which the transaction actually occurred.

## Errors
In some rare cases, Plaid will fail to match a posted transaction to its pending counterpart. On such occasions, the posted transaction will be returned without a pending_transaction_id field, and its pending transaction is removed.