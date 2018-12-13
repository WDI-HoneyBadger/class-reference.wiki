# Servers, Express, Concepts:

## What is Node and NPM?

### > Node:
Node is a "javascript runtime environment".  All this means is that Node is a place that runs javascript.  This doesn't sound like a big deal, but it is.  Before Node javascript was something that was primarily run in the browser.  When Node came out it gave developers the ability to run javascript on their computers.  Which enabled developers to easily make javascript servers!  That's what we are using it for - we are using Node to run our express apps.  For example `node index.js` runs our server by running the `index.js` file we setup in our app, which then runs the rest of the files in our app.

### > What is "module.exports" and "require"?
In addition to running javascript, Node also lets us create files that can communicate with each other.  The way it does this is by calling every javascript file a "module".  Then we can export data from these "modules" by using the `module.exports` command:

```javascript
// in dog.js:
var dog = {
  name: 'Fido',
  breed: 'husky'
}

module.exports = dog;
```

Then if you want to access that data in another file you use the `require` command:
```javascript
// in fileTwo.js
var dog = require('dog');  // we don't need to write 'dog.js' because Node assumes it is a javascript file and attaches the '.js' automatically
```

Now 

### > NPM:
Node comes with the Node Package Manager built into it.  NPM lets us easily install libraries (or "packages") from a massive collection of packages. You can find all of NPM's packages on their website: [](https://www.npmjs.com/).  We use NPM to install all of the "dependencies" (a fancy word for "libraries we need") we need for our app.  For example you can find express on npm [here](https://www.npmjs.com/search?q=express), as well as [body-parser](https://www.npmjs.com/package/body-parser), [pg-promise](https://www.npmjs.com/package/pg-promise), [mustache-express[(https://www.npmjs.com/search?q=mustache-express), etc.

### > 


### > What's Up With `npm init`, `npm install`, `npm install --save package1 package2 package3`, `node-modules`?
* `npm init`:  creates the package.json file.
* `package.json`: The package.json file is a file that we create when we run `npm init`.  This file stores high-level information about the application like version number, github url, description, etc.  Additionally, the package.json stores information about the dependencies (libraries) that are used in the app (like express, mustache, body-parser, etc).
* `npm install --save package1 package2 package3`: this installs all of the packages!  This will install them in the `node-modules` directory.  Additionally, the `--save` means that we are changing the `package.json` and updating it with a list of the packages used in this project.  We use this command when we are setting up a new project.
* `npm install`: this command looks at the list in the `package.json` file and installs the list of libraries in there.  We typically use `npm install` (with no --save) for projects that are already done and need the libraries installed.
* `node-modules`: a special place in the app where the code for the packages lives.  For example, ALL of the express library lives in a directory in the `node-modules` directory.  Same for `body-parser`, `pg-promise`, etc.  We NEVER TOUCH THESE FILES.

## What Does a Server Do?
Simply put - a server serves data!  The data can anything from a raw javascript object, to text, to a full html page.  For us, we are using express to serve html pages that have data inside.

When we write our own servers we are building instructions for how we want to handle the url.  Like, "hey computer, when a user goes to `/dogs` we want to get all the dogs from our database and send them to the user".

## What are the request and response objects?
When a client goes to a URL they are sending a "request" to a server.  The request is basically a piece of data that says "I want to get data from ___ url from ___ IP address blah blah blah".  Or for a POST request: "I want to send ____ data to ___ url to be written into their db".  This data is received by express as a big javascript object!  We can then access some data from the request like the parameter of the url in `req.params`.  Or we can access data from a form by accessing `req.body`.  In order for our server to work, a big part of it is getting the data we need from the request object send by the client!

The response object is the data that the server sends back to the client, which is a similar-looking object.


## What does Express do?


## What is the Router?
### > How do we set up routes?



## What is MVC?



## What Does a Model Do?




## What Does a Controller Do?



## What Does a View Do?

### > What is a Template Engine?






# Libraries:


## Mustache (Views):

### Use:

### Configuration:




## Body Parser (Views/Model):

### Use:

### Configuration:



## Method Override:

### Use:

### Configuration:



## Morgan:

### Use:

### Configuration:



# Odds n' Ends:

## Connecting CSS:


## The Edit Route:


## Starting a New Project: