<h1>Instructions</h1>

In this project, you will implement an auto-bidding system. You should have at least 4 client programs and 1 server running in at least 2 separate computers/servers. Server and client programs should run on different machines. The server program starts by randomly creating some items and initial bidding price. Then it broadcasts to clients, invite bidding, and then wait for clients to submit bids. Each client program first connects with the server, receive the product information, and then repeat the bidding process. During each bidding, a client randomly choose one product and submit a higher than "current" price and waits to see if it wins. If it does not win, it will continue submitting higher price bid until it reaches its maximum acceptable price. The server should receive all bids and inform the results to each client. Your programs should continue until terminated "externally".

Please note that there is a limit on the number of units per item. Server needs to track how many units remain. If an item has been sold out, no bidding solicitation is broadcasted to clients. A client has a probability of "not bidding" of 30%, representing its preference.

The server should invite clients to bid for "one (1)" unit of each item but it does not expect all client to bid. This process continues until all units of all items are sold out. For deciding the winner of each bidding, the server should have a deadline for closing the bid, e.g., 1 minute. Since not all clients bid for each item, the server may keep broadcasting "new high price" either immediately or defer for a small period of time. You should also implement such that the current highest price bidder does not bid upon the receipt of the broadcast.

Screen output: need to display major events such as when a bidding starts, the winner of each item unit, and a list of items and units a client has successfully purchased.

Testing: a demo is required for grading of your project. Each group needs to set up programs in the lab and provide a live demo and explanation of the results.

Submission: One zip file containing the following should be submitted:

    All source code
    Client profile (items and highest acceptable prices)
    A report that describes program output results and analysis