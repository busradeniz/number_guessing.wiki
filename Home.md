#SWE-545 Assignment1 : basic_rpc_client and number guessing

## Requirements 
### Part 0: Basic rpc client
Write a XML-RPC client that uses the test functions served from http://www.advogato.org/xmlrpc.html
Your client should do the following using the RPC functions provided by the server
(i) select and print two random numbers
(i) print the sum of these two numbers
(iii) print the product of these two numbers


### Part 1: Number guessing game server
Write the server and the client parts for the number guessing game. Server guesses a number between 0 and 100 and client tries to find the number with the feedback provided. (e.g. “bigger than this” or “smaller than this”)
You can assume that at any time only one player can play. New users that wants to start a game should be refused while a game goes on.
When it ends server deallocates all the resources for that game session.