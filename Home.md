# Frontend Master API Design in Node.js V3

## What is an API?

> In this context, we're gonna be talking about servers

TL;DR a server that creates an HTTP interface for interacting with some data.

- API was abbreviation of Application Programming Interface.
- Usually a server on some remote machine that dictates how another application can interact with some data.
- Usually most APIs, their interface is built around Create, Read, Update, Destroy (CRUD).
  - If we have data sitting on a database, we want to do operations, we want to create new data, for instance, when someone signs up, i'm creating a new user.
  - After that, let's say I wanna be able to read that data as in, I have a page on my app that shows the user settings. So I need too read that user and pull it down.
  - I have an update where i'm gonna update the email or the password of this user.
  - And then i have a destroy, which is deleting the user account.

  > it's the usual operations that people want to perform or application want to perform on a database. So the API, because it's sitting in front of the database, and it's the layer between the client and the database. It has to allow you to perform those operations somehow.

## What is REST?

TL;DR the most popular API design pattern, but it's not the silver bullet. Very blurry.

> It's just some ideas that people came up with, and then, eventually people just go off and just create their own different version of it that's completely different than what the idea started with. Never really seen of a strict REST API.

- An API design that combines database resources, route paths, and HTTP verbs to allow applications describe what action (CRUD action) they are trying to perform.

> If i have resources, like a user and an account, and I wanna be able to perform CRUD on an account, the REST interface would allow me to perform those different actions based on the combinations of the route that i send to the server and the verb. So it could be `/user` with a delete, now the API knows i want to delete user. That type of thing.

- It was popularized when SaaS products started offering APIs for integration. So all these SaaS products started coming out, and when you're building an API for yourself internally, as in your web app is using your API, you don't really need to use REST, you can just do whatever you want because it really depends on whatever your client needs, it'll be just very specific domain, like API.<br> But, would you open that API for developers to use, to integrate? Well, now you gotta have some type of standards and some type of form. You can't just be whatever you want. So that's kind of where REST decided to show.

- Works with basic data models, basically it's really hard to scale with complex data models. Basic data models is basic relational, hopefully flat data models that don't really depend on each other.

> So for instance, if you have like a graph database, like if you're the facebook of the world, and all your data is linked with nodes and dependencies down here, that's a graph database. The REST is really hard for that, it doesn't really work for that. You'll basically just been extending what REST can do and you might as well implement something else.

## Node.js and APIs

TL;DR basically Node.js is built for high concurrent APIs that are not CPU intensive.

- Node.js is javascript, so it's async and event driven. That allows it to take on a lot of high concurrent request. Because it is a bit event driven, when request do come in, they get sent off to the event loop to be handled asynchronously so that way you can register mode requests so it is very high concurrent.

- Because it is single threaded, it's not gonna be great for CPU intensive things. You're not gonna be doing things like machine learning and that type of stuff.

> You can optimize it for it not be single threaded, but you're probably better off using something like python or something similar to do something big CPU intensive operations.

- When you keep Node async, it can handle a lot of concurrent requests, and the key here is that you do keep it async.

- Not great for CPU intensive work (data crunching, machine learning, big math, etc).

- Many open source tools to help build APIs with Node.

## Express

TL;DR Express is basically the standard API for Node.js.

> Without Express, you could totally build an API. Express is not something that implements APIs for Node, express just make it easier.<br>
> Node has the ability to create its own APIs with its own internal modules, it's just really difficult to do.

- Handles all the tedious tasks like managing sockets, route matching, error handling, delegating to controllers, handling async execution, and more.

- Open source

- Has a huge community and support from anything that has to do with APIs in Node.js

> If there is a plugin or a library that you wanna use in your API, if that maintainer wants their project to be used, they most likely made it compatible with Express because they know everybody uses express.

## MongoDB

TL;DR the go to non-relational database.

- MongoDB is a non-relational document store.

> To compare that to a relational database (Postgres or SQL), it's not relational, basically what that means it doesn't really care about how data relates to each other. It's basically just storing json in a blob like here you go.

- Tons of hosting solutions.

- ORM (Object Relational Mapping) / ODM (Object Data Mapping) and other libs are some of the best for any database.

> ODM is basically the javascript representation of how we interact with the models in database.<br>
> If you have an ORM for SQL or postgres, ODM is the equivalent of that but in MongoDB and in this course, we're gonna use Mongoose.

## Setting Up Express Routes

```javascript
app.post('/data', (req, res) => {
  res.send(req.body)
})
```

In `POST` case above, let's just know that the `body` that's being sent to this post request is gonna be attached to a property called `body` on request object.

If we `POST` request something like this:
```json
{
  "email": "email@email.com"
}
```

The result would be the same:
```sh
{
  "email": "email@email.com"
}
```

## What is Route

You can think of a route on the server as a combination of a path and a verb. This is an example of routes:
```javascript
app.get('/data', ...
)
```
`get` was the verb and `/data` was the path or url.

## What is Controllers

From this example:
```javascript
app.get('/data', (request, response) => {
  response.send({ "message": "hello world" })
})
```
the controllers is:
```javascript
(request, response) => {
  response.send({ "message": "hello world" })
}
```

## What is Middleware

TL;DR list of functions that execute, in order, before your controllers. Between your request and your response.

- Allow you to execute functions on an incoming request with guaranteed order.

> Order is very important, so however you register the Middleware and the routes with Express, that's the order that they're gonna execute. And that's important, because some Middleware might be relying on previous Middleware to do some type of enhancement on the request object or do some logging, or do some database creating before this other one executes.

- Great for authenticating, transforming the request, tracking, error handling.

> Some different types of scenarios you might use Middleware for, are gonna be authenticating, which we're gonna be doing. Transforming the requests, which is already happening in this example:
> ```javascript
> import express from 'express'
> import { json, urlencoded } from 'body-parser'
> import morgan from 'morgan'
>
> // CORS stands for Cross-Origin Resource Sharing
> // CORS basically allows your API to be used by other domains
> // that are on the browser
> // Server to server communication doesn't really respect CORS,
> // it's mostly just browsers
> import cors from 'cors'
>
> export const app = express()
>
> // all this was Middleware that was installed to transform
> // the request when it comes in, and because these were defined before our
> // routes, they happened first
> app.use(cors())
> app.use(json())
> // allows us to attach paramaters to a URL, like query string, question mark, etc
> app.use(urlencoded({ extended: true }))
> // does the logging
> app.use(morgan('dev'))
>
> // this is route and controller
> app.get('/data', (req, res) => {
>   res.send({ 'message': 'hello' })
> })
> ```
> Middleware don't really respond to the requests, they just transform the request, then go to the next one in that order.

- Middleware can also respond to request like a controller would (if they need to), but that's not their intention.

### Custom Middleware

The Middleware was similar to controllers, this is the example:
```javascript
// `next` function will executes the next middleware after this function
// unless there's an error or a response before the `next` function executed
const log = (req, res, next) => {
  console.log('logging')
  next()
}
```
and if we want to use the Middleware, there are two ways we can do:
1. Use the Middleware to run on specific route, before the controllers run, like this:
```javascript
// still using the log Middleware from before
app.get('/data', log, (req, res) => {
  res.send({ data: [1, 2, 3] })
})

// we can also pass an array of Middleware
// the example below will run in order log1, log2, log3
app.get('/data', [log1, log2, log3], (req, res) => {
  res.send({ data: [1, 2, 3] })
})
```

2. Use the Middleware to run for the entire server, like this:
```javascript
app.use(log)
```

> The Middleware intent is to not respond, but to mutate whatever it's requests and pass on those requests to controllers and controllers intent is to respond.

#### Pass Data Along to Some Other Middleware Controllers

Attach the data to the request object
```javascript
// pass some data to other controllers
const log = (req, res, next) => {
  console.log('logging')
  req.mydata = 'hello'
  next()
}

app.get('/data', log, (req, res) => {
  res.send({ data: req.mydata })
})
```

## REST Routes with Express

TL;DR Express was designed with REST in mind and has all you need.

> We know that when we build a REST API, it can be a combination of a route matching a verb. So like `/user` with a `post`, `get`, `delete`, or something else. Express was designed with that in mind, that makes it really easy to do these combinations of routes and verbs.

- Express has a robust route matching system that allows for exact, regex, glob, and parameter matching.

> Example:
> ```javascript
> // exact: match exactly /data
> app.get('/data', log, (req, res) => {
>   res.send({ data: req.mydata })
> })
>
> // regex: match anything that start with me
> app.get('^(me)', log, (req, res) => {
>   res.send({ data: req.mydata })
> })
>
> // glob: match anything after /user/
> app.get('/user/*', log, (req, res) => {
>   res.send({ data: req.mydata })
> })
>
> // parameters: match on parameter ID
> app.get('/:id', log, (req, res) => {
>   res.send({ data: req.mydata })
> })
> ```
> REST is a resource, and then sometimes a resource followed by ID.

- Express also supports HTTP verbs on a route based level. So, together with the routing, you can create REST APIs.

> Example:
> ```javascript
> // about CRUD
> // Create
> app.post('/data', (req, res) => {
>   console.log(req.body)
>   res.send({ ok: true })
> })
>
> // Read
> app.get('/data', log, (req, res) => {
>   res.send({ data: req.mydata })
> })
>
> // Update
> app.put('/data', (req, res) => {
>   // still not sure how to use this at this point
> })
>
> // Delete
> app.delete('/data', (req, res) => {
>   // still not sure how to use this at this point
> })
> ```

> The difference between POST and PUT was, POST is creating something new (new resource, new user, etc) and PUT is updating something. But they both send some type of data to the server and expect some type of mutation on the database, and then they both expect some type of response. If they are creating something, they expect that new created thing to be sent back. If they are updating something, they expect the updating thing to be sent back. And that what REST describes.

- For abstraction, Express allows you to create sub routers that combine to make a full router.

> Everything so far, we've just been creating everything on the root router level. But, because we're gonna have many different resources for our REST API, we can create sub routers which allows a different part of our API to have its own router, its own middleware, its own everything, and whether it's an opt-in to inherit from a parent router or not. You can think of it as a nested router, or if you think of routes as a tree, this is just a branch on that route basically.

> ```javascript
> const app = express()
> const router = express.Router()
> ```
> The router and app, when it comes to routing, they're basically the same thing. A router can't do things like listen on a port and stuff like that.

The example of the router:
```javascript
router.get('/me', (req, res) => {
  res.send({ me: 'hello'})
})
```
Right now, the `router` is disconnected. All we did was make a `router` and I registered a route on it, and that won't do anything. We can't actually go to this route because we have to register this `router` with the route `router`, which is our `app`.

> `app` is always a route router.

The way to register or attach the `router` with the app is, just like Middleware which is called `mounting` something like this:
```javascript
router.get('/me', (req, res) => {
  res.send({ me: 'hello'})
})

// if the request comes in for any verb that has `/api` on it,
// we want to use the router that we created above
app.use('/api', router)
```

> We can also register Middleware with `router` too, like this:
> ```javascript
> router.use()
> ```

Why would we use `router` over `app`?

> The reason you would use `router` is if you didn't want to put everything in the same file. Or, if some part of your API had its own set of rules that you wanted to isolate just for that part of the API, then you would make another `router` for it.
>
> For instance, let's say you had an API that serves static assets, that also serves json, it served this proprietary machine learning thing, and the json one had a different authentication strategy than a machine learning one did.
>
> So, if you added the authentication strategy as Middleware to the `route`, it'll lock the whole API down. That's not what you want, you need a different authentication strategies for different things. So, you would make another router for this part of your API, for the json, and register it's authentication strategy on it's Middleware and then the machine learning one would have it's authentication strategy on it's Middleware, and they don't conflict with each other.

> We can't check which `router` in which file, but at some point, we need to tie the `router` down to the `app`.

## Route Order

Not only do Middleware order matter, but route definition order matters too. So if we had two that matched the exact same thing, for example:
```javascript
app.get('/data' (req, res) => {
  res.send({ data: 1 })
})

app.get('/data' (req, res) => {
  res.send({ data: 2 })
})
```
we get back `data: 1` because that was the first one that matched so it was executed. But, if we do use `next` function like this:
```javascript
app.get('/data' (req, res, next) => {
  next()
})

app.get('/data' (req, res) => {
  res.send({ data: 2 })
})
```
we will get back `data: 2`, it will go the the next one that match.

## Router Verb Methods

Express allows us to make writing routes simpler.

Instead of writing five different route combination like this:
```javascript
const routes = ['get /cat', 'get /cat/:id', 'post /cat', 'put /cat/:id', 'delete /cat/:id']
```
we can do something like this:
```javascript
// .route allows you to pass any route
router.route('/cat')
  .get()
  .post()

router.route('/cat/:id')
  .get()
  .put()
  .delete()
```

## Schemas for Schemaless Database

TL;DR you should always use a Schema for models, mangoose makes it easy to create those Schemas.

- MongoDB is a Schemaless document store, but you should always use Schemas if you want to go crazy.

> The story from instructor:<br>
> He works with organization that switched over from something like postgres to some relational database, and then they used MongoDb because it was schemaless. They went with that and they just threw everything in the database. And then, at some point, you're gonna have to check the data.<br>
> So, guess where they decided to do it? on the frontend. So on the frontend, it's literally just validating all the data that comes back from an API, and it is the worst place to do it. The frontend was full of errors, there was no test, it was really bad.<br>
>
> That's what happens if you don't have a schema. At some point, you're gonna have to validate that data, you better validate it before it goes in the database.<br>
> Otherwise, every single client that use that data is gonna have to do some type of validation in order to work.

- MongoDB has created support for creating Schemas, but Mongoose is much better.

> Mongoose is a separate package than MongoDB.

- We can create the models for each REST resource we want, and then we can expose it to the API.

> If we take a look at `src/resources/user/user.model.js`, we can see that we have a Schema that describes what fields this user resource is gonna have on it. And then we use that Schema to create a model, and a model is the javascript representation of that database resource that we're gonna use.<br>
> This is how we interact with users and the databases by using this `User` model.<br>
>
> How Mongoose works:<br>
> - You create a Schema.
> - That Schema used to create a model.
> - That model holds instruction for that schema so you can use it in javascript.

> For every single resource that we want to expose through our API, in this case, we have a user, a list, and an item, we need to create a Schema and a model for.<br>
> But in a REST API, you might have resources that are private that aren't exposed to the REST API. So that means you might have database models that don't have resources attached to the routes. Like you have some internal private analytics thing that you're tracking or something completely different that you don't wanna expose to the REST API that doesn't mean you have to make a resource for it. You don't have to.<br>
> Just because you have routes doesn't mean you have models to go with them, they don't always go hand in hand.<br>
>
> But according to REST, the resources line up to something that you're trying to do in the database.<br>
> Should they be called the same? Maybe you should call them the same to save people's sanity, but they don't have to.<br>
>
> This is how it usually lines up:<br>
> A resource lines up with a model, and a model created from a Schema.

## Schemas to Models

TL;DR Schemas are the instructions for the models.

> You can't create a model without creating a schema first.

- Schemas hold the instructions for models. Things like validations, names of the fields, indexes, and hooks. Pretty much anything a database will support, it goes through to the schema.

> Design your data with Schemas, convert those Schemas to models, and then you have your controllers use the models to query and perform CRUD (Create, Read, Update, Destroy), finally the resources activate the controllers. There you go, you have a REST API.

> Orders in the Schema definition do not matter at all, but on the indexes like in `itemSchema.index(...)` orders matters.
>
> Let's say we have `itemSchema.index({ list: 1, name: 1 })`, that means we search for schema `list` and then search the component `name` inside of the searching result before. and `1` means the sorting order is from the first item. `itemSchema.index(...)` is for compound index.
>
> For more info about indexes: https://mongoosejs.com/docs/guide.html#indexes
>
> For more info about compound index: https://docs.mongodb.com/manual/core/index-compound/

> MongoDB use BSON, which is like JSON which does have ordering.

## Controllers and Working With Models

### Routes and Controllers

TL;DR controllers are just middleware but with the intent on returning some data.

- Controllers handle what a Route + Verb combo can access from the database.

- Think of controllers as the final Middleware in the stack for a request. There is no intent to proceed to another Middleware function after a controller.

> Once you get to controllers, your intent is like "i'm done". I'm not gonna call `next` here, because this is the final Middleware.<br>
> The only time that you could ever see yourself calling `next` inside of controllers, it's the same case in the Middleware, is if you have error handler somewhere at the end of your routing that's gonna handle all errors.<br>
> So if you have an error in your controllers, you call `next` and you pass an error, and you delegate to that error handler.<br>
> Other than that, you will never call next inside of a controllers, because then it's just become a Middleware.

- Controllers implement the logic that interacts with our database models.

> Where create database models, where do we use them? We use them in the controllers. That's basically how they're gonna work.

- Can generalize controllers to work for many models because we're going with a REST approach which requires CRUD (Create, Read, Update, Destroy) actions on resources.

> The sweet thing about REST and how Express gives us tools for route matching and verbs, and then how MongoDB kinda ties a lot if this stuff is that we can actually generalize our controllers to work for many different models.

> Signing up and creating a new item are two different things. Signing up as a user is not as simple as like doing CRUD (Create, Read, Update, Destroy) on a user.<br>
> Normally when you create a user, we don't create a user for someone else, they sign themselves up. So they're not a user yet, and how they perform CRUD? That's why it's special with user and stuff.

> But for most resource based stuff in our database, it's mostly the same thing.<br>
> Because of that similarity we can actually generalize our controllers too. They're all doing the same thing.<br>
> For example:<br>
> If a list has a controller to get one list by an ID, then that logic would be exactly the same as an item controller getting one item by an ID. The only difference is at the database model (one is a list model and the other one's an item model). But because mangoose makes all the models exactly the same (as far as the methods you can use on them), then we can just generalize the controllers and just create one controller for every single CRUD (Create, Read, Update, Destroy) action and then just pass in the model.
>
> Technically that should work if you follow REST exactly to the T. Where that gets crazy is when you got to do special things like, we got to remove the password from the user or we had to populate this field and stuff like that. But then you're not doing REST, that's where it gets blurry.

## Express Response Object

Example from file `src/resources/item/item.router.js`:
```javascript
import { Router } from 'express'
import controllers from './item.controllers'

const router = Router()

// /api/item
router
  .route('/')
  .get((req, res) => {
    // set the status code of the response that we want to send back
    // we're not responding, we're just setting the code before we respond
    // anytime you want to end this response, you can put `.end()` like this
    // res.status(404).end()
    // or
    // res.end()
    // at any point you can do that, there's be no message that's send back or anything. you'll just end it.
    res.status(404)
  })
  .post(controllers.createOne)

// /api/item/:id
router
  ...

export default router
```

`.status()` is chainable, it always returns the response object itself so that way we can chain it with a `.end()` like example above, or from what we've been using, we can use `.send()` like this `res.status(404).send({ message: 'not found' })`.

`.send()` attempt to figure out what type of data you're sending it, whether it's JSON, whether it's string, whether it's some type of data. It tries to get smart about it but it's not the best. So, there's explicit ways to do that.<br>
For example:
we can use `res.json({ message: 'not found' })` which is explicitly saying that we want to send back some JSON and it'll set the appropriate JSON headers and stuff like that to make sure you send it back.

> Most of the time, because this is an API server that's always serving JSON, you can do `.send()` and it's smart enough to know that you're sending back JSON so it'll convert to JSON to figure it out.
>
> But if you're serving static assets or anything like that with no Node and Express, which the instructor didn't recommend, then you couldn't do `.send()`. You had to set the mime type, you might have to set some different headers, that way the browsers and the other clients can read those type of files. You can't send back a javascript file as a string and not set the type to javascript, then the browser can't read it. So you have to set those mime types.

## Using Models

TL;DR Mongoose models work very nicely with CRUD (Create, Read, Update, Destroy).

> The models are gonna be normalized. Doesn't matter what schema it is, it's still gonna be the same model. They're still gonna have the same methods. They're gonna work exactly the same.

- Create in CRUD: `model.create()`, `new model()`

> `new model()` doesn't really create the model but it creates one that's ready to be saved.

> You can create one item or an array of them so it can create many item like this:
> ```javascript
> model.create([{}, {}, {}])
> ```

- Read in CRUD: `model.find()`, `model.findOne()`, `model.findById()`

> Example (create the database first before using one of Read command):
> ```javascript
> import { Item } from './resources/item/item.model'
> import mongoose from 'mongoose'
> import { connect } from './utils/db'
>
> const run = async () => {
>   await connect('mongodb://localhost:27017/api-test')
>
>   const item = await Item.create({
>     name: 'clean up',
>     createdBy: mongoose.Types.ObjectId(),
>     list: mongoose.Types.ObjectId(),
>   })
>
>   console.log(item)
> }
>
> run()
> ```
>
> Example of `model.findById()`:
> ```javascript
> import { Item } from './resources/item/item.model'
> import mongoose from 'mongoose'
> import { connect } from './utils/db'
>
> const run = async () => {
>   await connect('mongodb://localhost:27017/api-test')
>
>   const item = await Item.create({
>     name: 'clean up',
>     createdBy: mongoose.Types.ObjectId(),
>     list: mongoose.Types.ObjectId(),
>   })
>
>   // .exec() (abbreviation for execute) to make sure it's a real promise
>   // also .exec() is just like "i'm done, i'm not adding anymore query parameters to this"
>   console.log(await Item.findById(item._id).exec())
> }
>
> run()
> ```

- Update in CRUD: `model.update()`, `model.findByIdAndUpdate()`, `model.findOneAndUpdate()`

> When you do an update on REST, the reponse is expecting back the updated object, so you wanna get the updated object that was just updated.<br>
> Mongoose doesn't do that by default, so you gotta tell it to.
>
> Example of `model.findByIdAndUpdate()`:
> ```javascript
> import { Item } from './resources/item/item.model'
> import mongoose from 'mongoose'
> import { connect } from './utils/db'
>
> const run = async () => {
>   await connect('mongodb://localhost:27017/api-test')
>
>   const item = await Item.create({
>     name: 'clean up',
>     createdBy: mongoose.Types.ObjectId(),
>     list: mongoose.Types.ObjectId(),
>   })
>
>   // what `new` in here means return the new object that was updated
>   // if you didn't include `new: true` that means it will return the object before it was updated
>   const updated = await Item.findByIdAndUpdate(
>     item._id,
>     { name: 'typing' },
>     { new: true }
>   ).exec()
>
>   console.log(updated)
> }
>
> run()
> ```
>
> Example of `model.findOneAndUpdate()`:
> ```javascript
> import { Item } from './resources/item/item.model'
> import mongoose from 'mongoose'
> import { connect } from './utils/db'
>
> const run = async () => {
>   await connect('mongodb://localhost:27017/api-test')
>
>   const item = await Item.create({
>     name: 'clean up',
>     createdBy: mongoose.Types.ObjectId(),
>     list: mongoose.Types.ObjectId(),
>   })
>
>   // update one or a list of things
>   // in this example, update the one that has the name of 'clean up'
>   // this is where you get into indexing and stuff.
>   // so, you want to make sure you have an appropriate index for that.
>   const updated = await Item.findOneAndUpdate(
>     { name: 'clean up' },
>     { name: 'typing' },
>     { new: true }
>   ).exec()
>
>   console.log(updated)
> }
>
> run()
> ```

- Delete in CRUD: `model.remove()`, `model.findByIdAndRemove()`, `model.findOneAndRemove()`

> Similar to the Update part in CRUD, the difference is that, instead of update the item, this remove the item from data.<br>
> Also, this will send back the object that got removed before the item get removed.
> Example of `model.findByIdAndRemove()`:
> ```javascript
> import { Item } from './resources/item/item.model'
> import mongoose from 'mongoose'
> import { connect } from './utils/db'
>
> const run = async () => {
>   await connect('mongodb://localhost:27017/api-test')
>
>   const item = await Item.create({
>     name: 'clean up',
>     createdBy: mongoose.Types.ObjectId(),
>     list: mongoose.Types.ObjectId(),
>   })
>
>   const removed = await Item.findByIdAndRemove(item._id).exec()
>
>   console.log(updated)
> }
>
> run()
> ```

## Authentication With JSON Web Tokens (JWTs)

### Auth Basics

TL;DR you can never truly protect an API, but requiring authentication makes it a bit safer.

> You can lock down an API wit JWTs or something like that, but at the end of the day, people are gonna find a way to get to it anyway. Your vulnerabilities are gonna be your users, they're always gonna be vulnerable, so people can get to the API through them.
>
> So, there is no way you can lock it down because a person has to use it eventually. Or, an application that you're using, their application is insecure.

- Authentication is controlling if an incoming request can proceed or not.

- Authorization is controlling if an authenticated request has the correct permissions to access a resource.

> Even after you authenticate it, we need to see if you're authorized to do what you're asking to do.
>
> Are you authorized to delete workspaces? Are you authorized to change their credit card information, although you're authenticated?

- Identification is determining who the requester is

> What user is it? What application is it? We need to identify who this request is.

### JWT Authentication

TL;DR tokens passed every request to check auth on the server.

> If you compare it to something like sessions and cookies on the server, that's a traditional mechanism where the server keeps track of sessions stored somewhere. You have some session state where it's in redis, in memory, somewhere. You're keeping track of sessions of a user that's interacted with the database and that's how you know they are authenticated or not. When they're not, you get rid of that session. They had to create a new session.
>
> That's a stateful authentication method.
>
> JWT is the quite opposite, it's stateless. The server doesn't keep track of anything, it has no idea what's happening. The server is not keeping track of who's asking for anything. All the server does is create a token and gives it to an authenticated requestor, and from that point on, the requester has to send that token on every single request. It's stateless. It doesn't remember what happened last time. You have to send it every single time, and then it checks every single time to see if you're authenticated or not.

- JWT authentication is basically a bearer token strategy that allows API to be stateless with user auth.

> A bearer tokens basically a way to use a tokens to authenticate in the authorization header. And JWT is just one type of bearer tokens.
>
> There's many types of bearer authentication methods whether it's like API keys or something like that.

> Does bearer mean the same thing as client?
>
> Yeah basically, it's basically saying your API is allowing some untrusted resource to access it. This happened when SaaS company started saying we want to develop a API product and allow people to integrate, so we need a way to have untrusted resources access our API whereas everything before then was all internal (you only use you API for your product, you never really let somebody else use it so you don't have to think about that).

> JWT are created by a combination of secrets on the API and the payload like a user object. So you'll have, like some secrets, you'll pick out the type of algorithm you wanna run to hash it, and then you basically hash that payload, or whatever algorithm you wanna run on it. And that payload is sometimes something to do with the user. Something to identify about the user. It's role, it's id, something to identify.
>
> So after we verify this data we see on the request, we know who it was. Now we can do our identification part. So we'll authenticate them, then we'll identify them, and we'll allow our controllers to authorize them. We can do all three of those with JWT.

- Must be sent with every request where the API will then try to verify the token was created with the expected secrets.

> So once you send the token, the API tries to verify that token like "was this token created by me with these secrets?" and if it was, it will then undo the process of tokenizing that object and it will get back the payload that was created to make that token.
>
> So, if you created a token off a user object, once the token is verified, you'll get back that same user object. Basically it's a way of passing around a stateless object. And now, you know who the user is, and you can pass that information along access Middleware so your controllers know who it is trying to access some type of data and if they're authorized to do it. It's completely stateless.

- After successful verification, JWT payload is accessible in the server. It can be used to authorization and identification.

> The overhead is a lot simpler than a stateful implementation because there's nothing to setup on the server and pushing off all the work to the client. It's like, the client has to store this token somewhere, not the server.

## Testing With Jest

When we say test, it's basically a `describe` block in the test file which run all of them in parallel, at the same time. That's how it runs fast, but that creates issues:

When you log inside of test, sometimes you don't see those logs. If you're ever logged in one of these tests and you didn't see it pop up, that's because it runs in parallel and it may or may not show up. It runs them all in different chopped processes at the same time. So, there's a master process from where you ran, then every `describe` block is ran in a child process.

It introduces problems, because we write tests (for this course) stateless as part of our database, so we had to introduce a script that connect to a different database every single time for every single `describe` block, and then delete that database.

If we take a look at `test-db-setup.js`, we'll see as we're connecting a database before every single describe block, that's happening in parallel and then completely that database after it's done.

For every `describe` block you have, that's how many databases are being created. That's allow you to run in parallel without having to have stateful tests, which is basically a test knowing about a test before it, which is really bad.

Everything in a `__test__` directory that has a ``*.spec.js`` or ``*.test.js`` on it will be tested by default by Jest.

## Extra Notes

### Export

The sweet thing about ES6 stuff is that, if we use
```javascript
export default router
```
we can import it whatever name we want because it's a `default export`

If it's a named export like this
```javascript
export const router = Router()
```
now we have to import it with the name `router` or `import router as <something-else>`.

### Models

Example:
```javascript
import mongoose from 'mongoose'

const itemSchema = new mongoose.Schema({
  ...
  // this field is going to use the ID from user and it's required as true.
  createdBy: {
    // ObjectId is how mongo does IDs, they're like uniquely generated strings
    // but represented as objects. they look like strings but they're actually objects.
    type: mongoose.ObjectId,
    // or type: mongoose.SchemaTypes.ObjectId,
    required: true,
    // the reason we put a ref here, although we don't have to, but the reason we do that
    // is when we do what's called population MongoDB which is basically like joining tables at runtime
    // it'll know what collection, in the case of like SQL or table, what table to go look up and add this ID
    // to search for.
    // so if the ID was 1 and we did a population, it knows to go look at the user table with ID of 1 to find the user
    // with that ID.
    ref: 'user',
    // we know the reference was user from `src/resources/user/user.model.js`, if we scrolled down in that file, we can see something
    // similar to this `export const User = mongoose.model('user', userSchema)`.
    // basically it's the collection you want to reference, in this case the collections are the names of the models that you create.
  },
  ...
}, { timestamps: true })
export const Item = mongoose.model('item', itemSchema)
```

### Override Generic REST Controllers

You can override specific controllers like this:
```javascript
...

export default {
  ...crudControllers(Item),
  getOne() {
  ...
  }
}
```

### Code After Sending a Response

Get in the habit of thinking of a response as a return and there's nothing after a response.

The scenario where you can think of where you would write code after you send back a response:<br>
If you were responding to web hooks, let's say stripe, stripe is sending you web hooks for payment information from your clients like updates on payments information. When you have a server that respond to webhooks, you have to reply immediately, you don't want the web hook sender waiting for you to process their web hook for you to respond to them.<br>
So, as soon you get the incoming request from web hook, you're like, cool I got it. And then you want to continue to do what you were doing.

### CRUD Controllers

How do we get the access to ID from route `/:id` inside of our controller so we can use it in our database queries?

> You will be able to access that ID on the request, if you do `req.params` which is an object of all the parameters on a URL, whether it's `/:id`, whether it's a query parameters that someone unexpectedly sent up, Express creates all that stuff for you. So in this case we have a parameters called `id`, that means if it's passed, there will be something on request called `request.params.id`. If the parameters was called `big`, then it would be `request.params.big`.

> `.send()` set the status automatically but if we not use send, we need to explicitly set the status using `.status()`.

### Status Code

What is the difference between 400 and 404?

> Technically, nothing. It's just a number. The only difference is, how the requester or client handles it. A browser handles a 404 different than it handles a 400. So, it depends on what's making the request.
>
> As far as the server's concerned, the status code doesn't really matter. You might have something on your server like watching your API, watching for errors, and it does something different for different status code, but as far as Express concerned, it's just a number. You can set it to whatever you want.

### Data Structure When Send Back the Data

It's a good idea to like namespace your responses from the server with some field on them, so your client knows that the data's always gonna be on this field.

If you just send back just the raw thing like this:
```javascript
res.status(200).json(docs)
```
that's gonna be an array, and if we do it like this:
```javascript
res.status(200).json({ data: docs })
```
that's gonna be an object. Those are two different types of data structures, and now the frontend need to check which one is which.

So it's better to just always send back a namespace, so it's just namespacing the result of the information that you asked for, versus just throwing the whole result of the database as the root object. You kinda lose out a lot of free stuff there.

### Some Routes Don't Work Well With REST

Authentication doesn't work well with REST, you just can't really do authentication REST, it kind of needs their own route.

## References

- [The github repo for the course](https://github.com/FrontendMasters/api-design-node-v3).
- [Mongoose website](https://mongoosejs.com/).
- [Mongoose schema types](https://mongoosejs.com/docs/schematypes.html).
- [Use import in commonjs using babel](https://stackoverflow.com/a/63486356).
