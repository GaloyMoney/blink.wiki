Some recommended reading on accounting for multi currency:
- https://www.mathstat.dal.ca/~selinger/accounting/tutorial.html

Every transaction recorded in the ledger have a currency associated with them, currently either BTC or USD.

When the currency is BTC, there is not much to do, BTC is the native currency of our banking application. When the currency is USD, then there is a need to get USD somewhere. It can either being created synthetically, or being bought/sell from an exchange.

For synthetic contract, this is a good starting point: https://github.com/GaloyMoney/galoy/tree/main/src/dealer
For pegging to another system (typically banking system): TBD.
