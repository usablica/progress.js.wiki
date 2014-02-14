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