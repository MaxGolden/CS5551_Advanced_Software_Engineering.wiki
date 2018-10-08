# Welcome to Hongkun Jin Wiki ICP7 page

Name: Hongkun Jin / StudentID 16220459 / ClassID: 20 / TeamID: 13-1 <br>
Subteam member Name: John C Goza / ClassID:14 / TeamID: 13-1

---
## ICP-7  Ionic App with Firebase

* Code Link: [ICP7_Code_src](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/tree/master/ICP7/Source/src)

* YouTube Link: https://youtu.be/duHRNsZxBug

---

## 1. Create your own firebase account enable authentication using email and password 

### Firebase account and authentication

![1](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP7/Documentation/Screenshots/1a19.png)
* This is my firebase account and condition of authentication.


### Email and password using in authentication

```javascript
  async doLogin(user: User) {
    try {
      const result = this.afAuth.auth.signInWithEmailAndPassword(user.email, user.password);
      if (result) {
        this.navCtrl.setRoot('TabsPage');
      }
    }
    catch (e) {
      console.error(e);
    }
  }
```
* The code above is how to use firebase email and password to login

```javascript
async doSignup(user: User) {
    try {
      const result = await this.afAuth.auth.createUserWithEmailAndPassword(user.email, user.password);
      if (result) {
        this.navCtrl.setRoot('TabsPage');
      }
    }
    catch (e) {
      console.error(e);
    }
  }
```
* And this is the how to sign up with the email and password.

![2](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP7/Documentation/Screenshots/2email1.png)
* The pic for using email and password to login.

### Authentication with Google account

```javascript
doGoogleLogin(){
    let nav = this.navCtrl;
    let env = this;
    let loading = this.loadingCtrl.create({
      content: 'Please wait...'
    });
    loading.present();
    this.googlePlus.login({
      'scopes': '', 
      'webClientId': 'MY_CLIENT_ID',
      'offline': true
    })
      .then(function (users) {
        loading.dismiss();

        env.nativeStorage.setItem('user', {
          Google_name: users.displayName,
          Google_email: users.email,
          Google_picture: users.imageUrl
        })
          .then(function(){
            nav.push(SettingsPage);
          }, function (error) {
            console.log(error);
          })
      }, function (error) {
        loading.dismiss();
      });
  }
```
* This code is how to login with Google account.

![3](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP7/Documentation/Screenshots/3goodle1.png)
* Pic of login with Google account.

## Save image to the user’s respective account by firebase storage


### Login page `Username` , `Password` , `Forgot Password?`, `New Users` and `Login` button.

```javascript
            try {
              const options: CameraOptions = {
                sourceType: this.camera.PictureSourceType.PHOTOLIBRARY,
                quality: 100,
                destinationType: this.camera.DestinationType.DATA_URL,
                encodingType: this.camera.EncodingType.JPEG,
              };
              this.camera.getPicture(options).then(imageData => {
                this.picdata = imageData;
              });
              this.picurl =firebase.storage().ref('pictures/maxPics1/');
              this.picurl.child(this.uid()).child('myPhoto.png')
                .putString(this.picdata, 'base64', {contentType: 'image/jpg'})
                .then((savePicture)=>{
                  this.mypicref = savePicture.downloadURL;
              });
            }
            catch (e) {
              console.error(e);
            }
```
* I used the camera plugin to get picture from gallery and save to the firebase storage.

![4](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP7/Documentation/Screenshots/4PIC3.png)
* Select the pic from gallery

![5](https://github.com/MaxGolden/CS5551_Advanced_Software_Engineering/blob/master/ICP7/Documentation/Screenshots/5pic4.png)
* Picture saved

---
## Thank you
---
`Edited by Hongkun Jin (Max)`