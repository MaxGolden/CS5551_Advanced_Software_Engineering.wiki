# Welcome to Hongkun Jin Wiki <b>ICP8<b> page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1 <br>
Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---
## Create an application using client-server model from MEAN stack framework

* Code Link: [ICP8_Code](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP8/Source/Client%20Server)

* YouTube Link: https://youtu.be/4Kn8wroA9ak

---

## 1. Use your project's specific web service and display relevant results



### The Price API coding from my project

```javascript
            var placeEntered = document.getElementById("txt_placeName").value;
            if (placeEntered != null) {
                document.getElementById('div_ReviewList').style.display = 'none';
                var handler = $http.get("http://api.walmartlabs.com/v1/search?apiKey=vwtzj6yrpv53yrp62squshbm&ls" +
                    "PublisherId={Your%20LinkShare%20Publisher%20Id}&query=" + placeEntered);
                handler.success(function (data) {
                    if (data != null && data.items != null) {
                        for (var i = 0; i < 1; i++) {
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
                handler.error(function (data) {
                    alert("There was some error processing your request. Please try after some time.");
                });
            }
```
* For requesting info

```javascript
        $scope.getReviews = function (venue) {
            $scope.showt=true;
            $scope.shows=false;
            // console.log($scope.mostRecentReview);
            $scope.ReviewWithSentiment = {
                "Name" : venue.name,
                "SalePrice": venue.price,
                "Msrp": venue.Msrp,
                "Desc": venue.Desc };
            document.getElementById('div_ReviewList').style.display = 'block';
        };
```
* For table to showing info

* The price Api is from the Walmart Lab, and I uesd them to request based on nodejs server.  <br>
For the showing page, the user can search the product name and the page will give the price and other information.


### Start the nodejs server
![1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP8/Documentation/Screenshots/1node.png)
* Use Terminal and type `node server.js`

### Open the website `localhost:8081/index.html`


![2](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP8/Documentation/Screenshots/2index.png)
* Input the website address.


## 2. REST calling should be on the server side and parse the data to the frontend

![3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP8/Documentation/Screenshots/3priceApi.png)
* And this is the result for the product I was searching for, also showing the name, price, intro, etc. 

---
## Thank you

`Edited by Hongkun Jin (Max)`
