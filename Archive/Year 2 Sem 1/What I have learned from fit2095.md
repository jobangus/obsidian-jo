## Assignment 1
A lot of the things that I have learnt are really useful skills to make a web app. Node.js, express are fundamental components to building a backend, and it is incredibly simple to create the features of your application.

U need to:
	let express = require("Express")
	let app = express()
	let ejs = require("Ejs")
	app.engine("html", "ejs")
	app.set("urlencoded: true")
	express.static

Getters are simple. Basic structure: 
	app.get("/getter", function (req, res){
		req.body
	})

When you create post functions, under the html forms tag we need action="route"

And that is basically the functions that you can use to create a dynamic web page.

