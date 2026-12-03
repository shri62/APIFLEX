1. The Over-fetching Problem
Over-fetching means getting more data than you need. In REST, each endpoint always sends the same set of data. Say I only want a user's name. I call /users/123, but I also get their email, age, and address. That extra data is wasted.

Under-fetching means one request is not enough. Say I want a user and their posts. I must call /users/123 first, then /users/123/posts. Each extra call makes the app slower.

GraphQL fixes both problems. I write a query that lists only the fields I want, and the server sends back only those fields. I can also ask for the user and their posts in one query. GitHub's docs give a real example: getting 10 followers and their followers takes 11 REST requests, but only 1 GraphQL request.
_______________________________________________________________________________________________
2. Endpoint and Schema Philosophy
REST has many endpoints, one for each type of data, like /users, /posts, and /comments. The server decides what each one sends back. If the frontend needs different data, the backend often has to build a new endpoint.

GraphQL usually has just one endpoint, /graphql. The frontend sends a query and decides what it gets back.

GraphQL also has a strongly-typed schema. This is a list of all the data you can ask for and the type of each field, like text or number. It helps frontend developers because:

They can see all the available data in one place.
Mistakes in a query are caught early.
Tools can create code from the schema automatically.
When the design changes, they just change the query, and the backend needs no new work.

_________________________________________________________________________________________________
3. Caching and Complexity
Caching means saving a response so you don't have to ask the server again.

In REST, caching is easy. Each piece of data has its own URL, like /users/123. The browser can save the answer and match it to that URL next time. REST uses the normal HTTP caching the web already supports.

In GraphQL, caching is harder. Almost every request goes to the same URL, /graphql, but asks for different data. So the URL alone can't tell the browser what was saved, and the team has to add extra caching tools. GraphQL also takes more work to set up on the server.

GraphQL can still be the better choice. A good example is a social media app with web and mobile versions. Each screen needs different connected data, like users, posts, and comments, and phones often have slow internet. Here, fewer requests and smaller responses matter more than easy caching.
________________________________________________________________________________________________
Recommendation
Use REST for simple apps, public APIs, and when caching is important. Use GraphQL for big apps with lots of connected data and many different screens or devices. Many teams use both.