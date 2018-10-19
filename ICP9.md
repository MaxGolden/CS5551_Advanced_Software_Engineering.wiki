# Welcome to Hongkun Jin Wiki <b>ICP9<b> page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1 <br>
Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---
## ICP9-NodeJS & MongoDB

* Code Link: <br>
[ICP9_Code_Hongkun_Jin](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP9/Source/Hongkun_20) <br>


* YouTube Link: https://youtu.be/_5rVewgSoRk

---

## 1. Create a new collection (database table) in your Mlab account and add a user 
![1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/1collections.png)
* In this page, I created the Collections, like the `demoase`


![2](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/2users.png)
* Here, I added a user `test123`


## 2. Create documents and insert them into the database
> Each document should have fields as Class ID, Student name, Course of study, Major and Minor

### HTML for insert items
```html
 <form class="contact_form"  style="background: #FFF; width:100%;" ng-submit="insertData()" name="contact_form">
            <h1>Add Student</h1>
            <ul>
                <li style="width:100%;">
                    <input type="text" class="textbox1" name="fname" placeholder="First Name" ng-model="formData.fname" required />
                    <span class="form_hint">Enter a First Name</span>
                </li>
                <li style="width:100%;">
                    <input type="text" class="textbox1" name="lname" ng-model="formData.lname" placeholder="Last Name" required />
                    <span class="form_hint">Enter a Last Name</span>
                </li>
                <li style="width:100%;">
                    <input type="email" class="textbox1" name="email" ng-model="formData.email" placeholder="example@mail.com" required />
                    <span class="form_hint">Enter a valid email</span>
                </li>
                <li style="width:100%;">
                    <input type="number" class="textbox1" name="classID" ng-model="formData.classID" placeholder="Class ID" required />
                    <span class="form_hint">Enter Class ID</span>
                </li>
                <li style="width:100%;">
                    <input type="text" class="textbox1" name="major" ng-model="formData.major" placeholder="Major" required />
                    <span class="form_hint">Enter Major</span>
                </li>
                <li style="width:100%;">
                    <input type="text" class="textbox1" name="course" ng-model="formData.course" placeholder="A Course of Study" required />
                    <span class="form_hint">Enter a Course of Study</span>
                </li>
            </ul>
            <input type="submit" name="Add" style="width:100%;" value="Add"/>
        </form>
```
* I edited the code base on the code which been given by class, and set the fields like student name, classID, major and course etc.

![3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/3add.png)
* This is what the html page looks like. 

### Insert data to MongoDB

```javascript
    $scope.insertData = function(){
        console.log($scope.formData.lname);
        console.log($scope.formData.fname);
        console.log($scope.formData.email);
        console.log($scope.formData.classID);
        console.log($scope.formData.major);
        console.log($scope.formData.course);
        var req = $http.post('http://127.0.0.1:8081/register',$scope.formData);
        req.success(function(data) {
            console.log(data);
        });
        req.error(function(data) {
            alert( "failure message: " + JSON.stringify({data: data}));
        });
    };
```
* The `console.log` shows the data you upload from local, and then insert data by `http` post from the server I built by node.

```javascript
app.post('/insert', function (req, res) {
    MongoClient.connect(url, function(err, db) {
        if(err)
        {
            res.write("Failed, Error while connecting to Database");
            res.end();
        }
        insertDocument(db, req.body, function() {
            res.write("Successfully inserted");
            res.end();
        });
    });
});
var insertDocument = function(db, data, callback) {
    db.collection('demoase').insertOne( data, function(err, result) {
        if(err)
        {
            res.write("Adding items Failed, Error While adding");
            res.end();
        }
        console.log("Inserted a document into the asedemo collection.");
        callback();
    });
};
```
* The code above is for build post `http://127.0.0.1:8081/insert` and connect to MongoDB and then use `insertDocument` to insert the data.

![4](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/4add1.png)
* Added 5 student samples in MongoDB, thay all have the fields that this ICP9 required.

## 3. Perform a search on the database using the major and display the results

```html
        <form class="contact_form"  style="background: #FFF; width:100%;" ng-submit="searchData()" name="contact_form">
            <h1>Search</h1>
            <ul>
                <li style="width:100%;">
                    <input disabled type="text" class="textbox1" name="search1" placeholder="major" ng-model="formData.search1" required />
                    <span class="form_hint">Enter a Category</span>
                </li>
                <li style="width:100%;">
                    <input type="text" class="textbox1" name="search2" ng-model="formData.search2" placeholder="Input Search" required />
                    <span class="form_hint">Enter what you want to search</span>
                </li>
            </ul>
            <input type="submit" name="Submit" style="width:100%;" value="Submit"/>

            <div ng-repeat="x in itemResults" class="weatherModule">
                 {{x.results1}}
            </div>
        </form>
```
* This is another html code part for building  the search function.

![5](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/5search1.png)
* Only can search by major and results will show down there

```javascript
$scope.searchData = function(){
        var name = $scope.formData.search2;
        var dataUp = { major: name };
        var req = $http.post('http://127.0.0.1:8081/search',dataUp);
        req.success(function(data) {
            var myArray = [];
            for (var i = 0; i < data.items.length; i++) {
                FirstName = data.items[i].fname;
                LastName = data.items[i].lname;
                Email = data.items[i].email;
                myArray.push({
                    results1: "The result: "+" \n First Name: " + FirstName + "  \n Last Name: " + LastName + "  \n Email: " + Email + " \n =============================="
                })
            }
            $scope.itemResults = myArray;
        });
        req.error(function(data) {
            alert( "failure message: " + JSON.stringify({data: data}));
        });
    };
```
* Like the insert part, search part also use `http` post to connect to MongoDB.

```javascript
app.post('/search', function (req, res, next) {
    var resultArray = [];
    MongoClient.connect(url, function(err, db) {
        assert.equal(null, err);
        var cursor = db.collection('demoase').find(req.body);
        cursor.forEach(function(doc, err) {
            assert.equal(null, err);
            resultArray.push(doc)
        }, function () {
            db.close();
            res.send({items: resultArray});
        });
    });
});
```
* And, this the how to build `/search` part by using Node

![6](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/6sample.png)
* Sample: I search the keyword `CS` for searching in the database

![7](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP9/Documentation/Screenshots/11.png)
* And these are the results that displayed in console, which means these 3 students' major is `CS`.
---
## Thank you
`Edited by Hongkun Jin (Max)`