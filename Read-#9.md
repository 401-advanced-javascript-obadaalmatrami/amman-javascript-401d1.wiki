Read #9 :

Sub Documents in Mongoose
Mongoose is a schema driven ORM, which gives us the opportunity to provide structure to our Mongo documents. By default, Mongo (all NoSQL Databases, really) are not structured by default. Mongoose takes some of that pain away from us as developers and allows us to provide some level of rules and validation around our data models.

Joining Data/Documents in Mongo
There are definitely other scenarios where you’ll want data to be joined in real time. Take for example, a sports team, where you have a list of teams and a list of players. Generally speaking, players only play on one team at a time. So when modeling a team with a list of players, it would be advantageous to somehow link those two collections together.

API Server

router.param(name, callback)
Using router.param is similar to app.use—which uses middleware for each http method. router.param triggers middleware only when a route with the parameter name is used. It's a way of making a piece of middleware run only for certain routes.

mongoose
Mongoose is a way to model data put into a mongo database. When the mongoose module is installed in a program, it can be used to add methods to a schema that allow us to interact with mongo. It saves us the trouble of writing a bunch of code/logic to read/write/edit/delete records in mongo. It uses middleware called hooks to do this.

