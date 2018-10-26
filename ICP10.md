# Welcome to Hongkun Jin Wiki <b>ICP10<b> page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1 <br>
Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---
## ICP10-Make changes to Heroku app:

* Code Link: <br>
[ICP10_Code_Hongkun_Jin](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP10/Source/Hongkun_20/HerokuIcp10) <br>


* YouTube Link: <br>
https://youtu.be/d82qZnHgsG4

---

## 1. Create a webservice using Node.js framework needed for your project and deploy it to the cloud

### Webservice by using Node.js framework

```html
	<body class="body" background="bgform.jpg">
		<div  ng-controller="View1Ctrl" style="top: 200px">
		  <div class="menu" id="div_SearchContainer">
			  <h1 align="absolute" style="text-align: center; color: #5e5e5e"><b>Product Searching</b></h1>
			  <input type="text" id="txt_placeName" placeholder="Enter the product name you want to search for" style="margin-left: 100px"/>
			  <button id="btn_getReview" ng-click="getVenues()">Submit</button>
		  </div>
		  <div id="div_VenueList">
			<ul>
			 <div ng-repeat="venue in venueList" style="font-size: medium; color: #5e5e5e; text-align: center; list-style: none; list-style-position:inside;">
				 <li>
					 <img height="30%" width="30%" src="{{venue.imageUrl}}"/>
				 </li>
				 <li  href="" ng-click="getReviews(venue)" style="font-size: large; color: #5e5e5e; text-align: center;">
					{{venue.name}},:${{venue.price}}
				</li>
			  </div>
			</ul>
		  </div>
		  <div id="div_ReviewList" style="display:none;"  >
			  <p ng-model="ReviewWithSentiment">
			  <TABLE BORDER=2 CELLPADDING=4 ng-show="showt"> <TR> <TH style="color: aliceblue; background:#8a97a0" COLSPAN=2>More specific for this product name </TH> </TR>
			  <TR> <TD>Name</TD> <TD>{{ReviewWithSentiment.Name}}</TD> </TR>
			  <TR> <TD>SalePrice</TD> <TD>{{ReviewWithSentiment.SalePrice}}</TD> </TR>
			  <TR> <TD>MSRP</TD> <TD>{{ReviewWithSentiment.Msrp}}</TD> </TR>
			  <TR> <TH style="color: aliceblue; background:#8a97a0" COLSPAN=2 BGCOLOR="#5e5e5e">{{ReviewWithSentiment.Desc}}</TH> </TR>
			  </TABLE>
			  <span ng-show="shows" style="text-align: center;">{{noText}}</span>
			  </p>
		  </div>
		</div>
```
* The HTML file which showing the UI and how to display the info from back-end

![1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP10/Documentation/Screenshots/1ui.png)
* This is the HTML page, I use the same service I used before, and it also related to my project. It is for searching product information by requesting price API.



```javascript
// `https://ase5551-icp10.herokuapp.com/server` can be change to `localhost` to deploy in local
var handler = $http.get("https://ase5551-icp10.herokuapp.com/server", {params: {name: placeEntered}});
                handler.success(function (data) {
                    if (data != null && data.items != null) {
                        for (var i = 0; i < 3; i++) {
                            $scope.venueList[i] = {
                                "name": data.items[i].name,
                                "price": data.items[i].salePrice,
                                "imageUrl": data.items[i].mediumImage,
                                "Msrp": data.items[i].msrp,
                                "Desc" : data.items[i].longDescription
                            };
                        }
                    }
                });
```
* The most important part for requesting server of nodojs local or heroku


### Deploy webservice to the heroku

```javascript
var express = require('express')
var app = express();
var cors = require('cors');
var request = require('request')
var bodyParser = require("body-parser");
var port = process.env.PORT || 8080;
app.use(cors());
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: true }));
app.use(express.static(__dirname + '/public'));
app.get('/', function(req, res) {
	res.render('index');
})

app.get('/server', function(req, res) {
	var url = 'http://api.walmartlabs.com/v1/search?apiKey=vwtzj6yrpv53yrp62squshbm&lsPublisherId={Your%20LinkShare%20Publisher%20Id}&query=' + req.query.name
	request(url, function (error,response, body) {
	if(error){
		return console.log("Error: ", error)
	}
	res.send(body)
	})
});
app.listen(port, function() {
	console.log('app running')
})

```
* The code is for dealing with the request from HTML and as a server by local or Heroku


```
$ heroku login
$ heroku git:remote -a ase5551-icp10
$ git add .
$ git commit -am "make it better"
$ git push heroku master
```
* Then type `heroku open` the server will start

![1-1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP10/Documentation/Screenshots/1-1.png)
* The server starts and it shows `The main page of my webservice`, also I set the server at `/server` 

![1-2](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP10/Documentation/Screenshots/1-2.png)
* The request URL is `https://ase5551-icp10.herokuapp.com/server`

![1-3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP10/Documentation/Screenshots/1-3.png)
* Another search by the server
---
## Thank you
---
`Edited by Hongkun Jin (Max)`