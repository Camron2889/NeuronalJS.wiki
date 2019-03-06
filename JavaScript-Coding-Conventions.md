_Work in progress..._

## Variable Declarations
* Variables must be declared `const` by default unless you really need to use `let`.
* **Never** use `var`.  

## Classes
ECMAScript 6 classes won't be used. The `class` keyword is syntactic sugar and doesn't change how JavaScript works internally, but obscures it. For this reason, constructor functions will be used instead.

```javascript
//namespace
this.namespaceName = this.namespaceName || {};

//class enclosure
(function() {
    "use strict";
    
    //constructor
    const ClassName = function() {
        //public non-static data members
        this.propertyName = "value";
    };

    const proto = ClassName.prototype;

    //public static methods
    proto.methodName = function() {
        
    };

    //public static data
    proto.propertyName = "value";

    //private methods
    const _privateMethodName = function() {

    };

    //private data members
    const _privatePropertyName = "value";

    //attach class to namespace
    namespaceName.ClassName = ClassName;
})();
```