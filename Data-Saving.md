# Data Saving

In keeping with the whole idea of Google Apps Script's being free to host the idea of saving things freely came to mind and resulted in what is going to be described here. This feature allows you to save data on a server up 24/7 for free just like your Google Apps Script.

### DataMap.gs
I developed DataMap.gs to save data using a Google Drive spreadsheet in the form that a map generally does it with a Key Value pair (So if you want to save an integer '7' its key could be  'myAge' and the value would be '7'. Sort of like a var and its respective value). 

### List.gs
Similar to DataMap.gs, List.gs was developed with the same intention of saving data, but this time in a list structure, not a key value pair. No documentation is yet available but it should be simple enough to use after reading through this guide. The [code](https://github.com/wreed12345/GroupMe-Bots-With-Google-Apps-Script/blob/master/Data%20Saving/DataMap%20Saving/List.gs) is here if you want to give it a shot.

### Set up
To get your project going with the DataMap.gs file first copy [this code](https://raw.githubusercontent.com/wreed12345/GroupMe-Google-Apps-Script-Examples/master/Data%20Saving/DataMap%20Saving/DataMap.gs) and paste it into a file in your Google Apps Script editor with the file name of 'DataMap.gs'. Then from there you are free to initialize the class and be on your way.

### Example Usage
```javascript
var dataMap = new DataMap('your spreadsheet link here. under same account as google apps script one');

function doPost(e) {
  //parse data and get name + text here. see full file in repo.
  if(text.toLowerCase().substring(0, 5) == "!sale"){
    madeSale(name);
  }else if(text.toLowerCase().substring(0, 9) == "!my sales"){
    getSales(name);
  }
}

function madeSale(name){
  var currentSales = parseInt(dataMap.get(name));
  if(dataMap.get(name) == undefined)
    currentSales = 0;
  currentSales ++;
  dataMap.set(name, currentSales.toString());
}

function getSales(name){
  var currentSales = dataMap.get(name);
  sendText(name + " has made " + currentSales.toString() + " sales!");
}

//implementations hidden see full file in repo.
var botId = "your bot id here";
function sendText(text){}
function doGet() {}
```
First you create the DataMap object with the file to your Google Drive Spreadsheet as a parameter. In the URL it often has a lot of junk at the end so cut it off after '/edit' in the URL if it does not work without doing that. DataMap has methods for setting / getting the URL being used and for getting / setting data values.

The actual saving part is shown in the madeSale(name) method. There it takes the users name as a parameter and records that they made a sale. The method first checks if the user has any data previously added, if it does not it sets the users sales to 0 and then increases it. To actually save the data use: 
`dataMap.set(name, currentSales.toString());` where name is your key and currentSales.toString() would be your value. In this case the (key, value) is (the persons username, the amount of sales they made).

Getting values are very simple. The example shows getting the value with `dataMap.get(name);` where name is the key involved. It really is that simple. That code returns your data and you are free to do whatever with it. It may be wise to parse it into an integer if it is a string or something similar.

Getting and saving data can now be done quite easily and free most importantly. So you can save data between executions of your code.