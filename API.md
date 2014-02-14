###progressJs([targetElm])

Creating an ProgressJS object.

**Available since**: v0.1.0

**Parameters:**
 - targetElm : String (optional)
   Should be defined to start progress-bar for specific element, for example: `#targetElement`.

**Returns:**
 - progressJs object.

**Example:**
```javascript
progressJs() //without selector, set progress-bar for whole page
progressJs("#targetElement") //start progress-bar for element id='targetElement'
```

-----

###progressJs.start()

Start the progress-bar for defined element(s).

**Available since**: v0.1.0

**Returns:**
 - progressJs object.

**Example:**
```javascript
progressJs().start()
```
-----

###progressJs.setOption(option, value)

Set a single option to progressJs object.

**Available since**: v0.1.0

**Parameters:**
 - option : String
   Option key name.

 - value : String/Number
   Value of the option.

**Returns:**
 - progressJs object.

**Example:**
```javascript
progressJs().setOption("theme", "black");
```

----

###progressJs.setOptions(options)

Set a group of options to the progressJs object.

**Available since**: v0.1.0

**Parameters:**
 - options : Object
   Object that contains option keys with values.

**Returns:**
 - progressJs object.

**Example:**
```javascript
progressJs().setOptions({ 'theme': 'black', 'overlayMode': true });
```

----
