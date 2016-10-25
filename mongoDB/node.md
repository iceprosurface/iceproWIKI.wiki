## 1. introduction

There is an introduction of working mongo with node, the environment contains **express** framwork.

这里将会介绍如何让mongoDB和nodejs运行,这里的node使用 **exrpess** 框架。

## 2. environment

Firstly,you may setup your work path.

首先需要设置一下你的工作路径。

```bash
mkdir node-mongo
cd node-mongo
touch app.js db.js
#using any other editor which you prefer
vim 
```

## 3. dependence

```bash
#cnpm performs beter than npm in china
cnpm install express mongodb --save
```

## 4. demo

```javascript
//==./app.js
ar express = require('express');
var db = require('./db');
var serveStatic = require('serve-static');
var app = express();

app.use(serveStatic(__dirname + '/dest'));

app.get('/', function(req, res){
	  res.send('hello world');
});

db.connectDB(function(){
        //after connected ,the express should run in this time
	app.listen(8888);
	console.log('Express listening on port 8888');
});
```

```javascript
//==./db.js
var MongoClient = require('mongodb').MongoClient
  , assert = require('assert');
var db =  exports.db; 
var onConnect = exports.onConnect;
// Connection URL
var url = 'mongodb://localhost:27017/test';

exports.connectDB = function(callback){
	 // Use connect method to connect to the server
	MongoClient.connect(url, function(err, db) {
		if (err) return console.log(err);
		db  = db;
		if(callback)  callback();
		console.log("Connected successfully to server");
	});
};

```
