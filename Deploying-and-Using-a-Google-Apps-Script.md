# Getting started

### Navigate
First thing is to navigate to [Google Apps Script Homepage](http://script.google.com) and in the top right corner click 'Start Scripting'
![](http://i.imgur.com/2evArrX.png)

### Sign In
After clicking the previous link you will now be prompted to sign it with your Google ID.

### Create Project
After signing in you will prompted to select the type of script you would like to create. Click 'Blank Project'

![](http://i.imgur.com/qeN0WDN.png)

### Code Away
Now you are finally able to code away! For this example a simplified version of the code in Base.gs in this repository will be used since it covers a lot of basics. This is the code I am using: 

```javascript
var botId = "your bot id here";
function sendText(text){
  UrlFetchApp.fetch("https://api.groupme.com/v3/bots/post", {"method":"post", "payload":'{"bot_id":"' + botId + '","text":"' + text + '"}'})
}

//respond to messages sent to the group. Recieved as POST
//this method is automatically called whenever the Web App's (to be) URL is called
function doPost(e){
  var post = JSON.parse(e.postData.getDataAsString());
  var text = post.text;
  var name = post.name
  
  if(text.toLowerCase().substring(0, 3) == "!hi"){
    sendText("Hello, " + name);
  }
}
```
All this code does is respond to any messages with the command '!hi' with the message "Hello, <name>" where <name> is the persons GroupMe name. **Remember to place the botId with the id of your bot.**

### Saving
So let's say you are done coding your project so now you want to save it. So simply go to File > Save, then enter the name of the project in the text box.

![](http://i.imgur.com/8QKEAcM.png)

Next press ok and your project will save.

### Gain Authorization
In order for your app to properly function you must authorize this. To do this go to Run > then click any function that is listed. In the dialog that opens up click continue. In the Google window that opens after that you will have to click accept. Then you are good to go

### Deploying
So once you have saved your code and looked it over for bugs, you are now ready to deploy it! On the taskbar click the 'Deploy as web app...' button that looks like ![](http://i.imgur.com/32kPJyw.png). Once that is clicked a dialog will open. In project version box click 'Save New Version' **_Everytime you change your code for debugging or upgrading the version must be changed. This will be shown latter_** The 'Execute this app as' box should be set to 'me <your email>'. Lastly the 'Who has access to the app' should be set to  'Anyone, even Anonymous' so that the GroupMe API can send you POST messages since it is not signed in to a Google account (at least I do not think so). Before clicking deploy it should look like this

![](http://i.imgur.com/ssLAJ9l.png)

Now click deploy. You should receive a confirmation that the bot has been deployed that looks like

![](http://i.imgur.com/1AAndZy.png)

The URL in that dialog is important. **That will be your callback URL for your bot** If you already created your bot with the [GroupMe API form](https://dev.groupme.com/bots/new) you will need to edit your bot by going  [here](https://dev.groupme.com/bots) and clicking edit next to your bot and adding the URL of your web app to the call back URL field. Remember to click submit. You should now have a fully functional bot!

### Editing Code
If you find yourself debugging the app or adding new features you will have to re deploy the app. But unfortunately it is not simple as clicking the 'Deploy as web app' button again. Go to File > Manage Versions and in the text box add a description (for your reference only) to say what was changed in this version. Then press 'Save New Version'. Next click the 'X' on the top right of the dialog and click deploy as web app. Now before clicking deploy you want to increment your project version box to the version of the app that you just saved.

![](http://i.imgur.com/NnA8jUP.png)

After that you are done and can click deploy. Unfortunately this must be done every time you introduce new code into your web app.