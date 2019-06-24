_Work in progress..._

## Variable Declarations
* Variables must be declared `const` by default unless you really need to use `let`.
* **Never** use `var`.  

## Classes
ECMAScript 6 classes won't be used. The `class` keyword is syntactic sugar and doesn't change how JavaScript works internally, but obscures it. For this reason, constructor functions will be used instead.

### Template
```javascript
//namespace
this.namespaceName = this.namespaceName || {};

//class enclosure
(function() {
    "use strict";
    
    //constructor
    const ClassName = function() {

        //public non-static

        this.methodName = function() { 
          //It's rarely necessary for a method to be non-static.
        };

        this.propertyName = "value";
    };

    const proto = ClassName.prototype;

    //public static

    proto.methodName = function() {
        
    };

    proto.propertyName = "value";

    //private static

    const _methodName = function() {

    };

    const _propertyName = "value";

    //attach class to namespace
    namespaceName.ClassName = ClassName;
})();
```