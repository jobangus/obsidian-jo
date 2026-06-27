
In node.js we can use its api to create mongodbs

we do:
```
mongodb = require("mongodb")
let client = mongodb.client()

main function something{
	await client.connect()
	let collection = mongodb.collection("bruh")
	let db = client.db("data")
}.then(function(){

})


app.get('/', async function(req, res){
	let deletemsg = 
})
```