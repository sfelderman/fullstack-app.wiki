## Webhook Flows
### Pre Conditions
- Ability to Link new Items

### A user Links an Item
- Pass webhook to begin receiving notifications
- Wait for Webhook to be ready
  - wait for the initial call
  - wait for the historical call
- Pull all transactions in sync flow

### Updates Available 
- Receive webhook call that an update is available
- pull last 2 weeks of data
- add data, without losing any of the current changes

### Items Removed
- Receive webhook call that transactions have been removed
- use ID's and remove Transactions with those ID's