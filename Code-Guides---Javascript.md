# Namen

Variablen und Funktionen -> camelCase:
```javascript
var dismissButton;
function setHeader();
```

Variablen bezogen auf jQuery -> $ als Prefix:
```javascript
var $dismissButton = $('#dismiss-button');
```

IDs und Classes -> Kleinbuchstaben mit "-" verbunden:
```html
<div id="my-div" class="green-div">
```

# Codestruktur (JavaScript)
### Allgemeines

KEIN 
```javascript
location.reload();
```

**Eventhandler:**
```javascript
$('#element').on('event', function (){
    //do something
});
```
oder
```javascript
var $element = $('#element');
$element.on('event', function (){
    //...
});
```
***
**Objekte/Arrays:**

```javascript
var myObject = {};
//nicht:
var myObject = new Object;

var myArray = [];
//nicht:
var myArray = new Array;
```

```javascript
$.each(myObject, function (key, value){
    //...
});

myArray.forEach(function (element, index){
    //...
});

//nicht:
for(i=0; i < myArray.length; i++){
    //...
}
```

### Code Beispiele
Modul:
```javascript
var globalVariable;

var moduleName = (function (){
    var string1 = 'abc',
        string2 = 'def',
        int1 = 51550;

    var init = function (){
        //initialize things
        globalVariable = 42;
    }

    var myFunction = function (parameter1, parameter2){
        //do something
    }

    var publicFunction = function (parameter1, parameter2, parmeter3){
        //do something
    }

    //public functions:
    return {
        init,
        publicFunction,
    }

})();

//document ready:
$(function (){
    moduleName.init();
});
```

Klasse:
```javascript
var Attribute = function(name, standardValue) {
    this.value = 0;
    this.name = name;
    this.changeValue(standardValue);
};

Attribute.prototype = {
    changeValue: function (int){
        if(isNaN(int)){
            this.value = int;
        }else{
            this.value += parseInt(int);  
        }
    }
};