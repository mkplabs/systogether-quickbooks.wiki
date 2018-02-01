# Methods

#query( String queryString )

Uses the standard Quickbooks query syntax to query Quickbooks and return a list of Obj

````
List<ST4QB.Obj> qbInvoices  = ST4QB.API.query(
  'SELECT * FROM Invoice'
);

List<ST4QB.Obj> qbCustomers = ST4QB.API.query(
  'SELECT * FROM Invoice MAXRESULTS 10'
);

List<ST4QB.Obj> qbPayments  = ST4QB.API.query(
  'SELECT * FROM Payment WHERE Id = \'12345\' '
);
````
