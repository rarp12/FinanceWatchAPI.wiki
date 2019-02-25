Welcome to the FinanceWatchAPI wiki!

FinanceWatch API
Stock Ticker Symbol Lookup
Requirements
Implement a program that exposes an HTTP REST API endpoint that takes a stock ticker symbol and returns a json object containing;

●	The latest stock price
●	A path to the company logo
●	Link to a latest news article for the company


Also, the program must log the incoming request to a file and track;
●	The request URL path
●	The time of the request in the format of MM/DD/YY HH:mm:ss
●	If the request was fulfilled successfully or if it failed to respond to the requestor.

The program must be written using only core node APIs. No npm libraries are allowed.
While implementing the program think about
●	Code and file structure
●	Separation of concerns
●	Code reuse
●	Modularization
●	Readability
●	Testability

The following APIS can be used to aggregate the stock information:
●	https://iextrading.com/developer/docs/#quote
●	https://iextrading.com/developer/docs/#logo

●	https://iextrading.com/developer/docs/#news

Code should be accessible via a public code repository like github.
Provide instructions for building and running the program locally.

Provide  a sample CURL command for calling the REST API.

Bonus points for adding unit tests


