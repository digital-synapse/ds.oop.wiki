## ds.make.class
    ds.make.class( object )
    ds.make.static.class( object )
This function accepts an object that will be used to construct the class.

###Arguments
* **object**  
  this is the class definition. see object options below

###Object Options
* **type `<string>`**  
  used to name the class/namespace

* **constructor `<function> (optional)`**  
  this is the optional constructor function.

* **inherits `<object|array> (optional)`**  
  specifies classes that should be inherited.

* **implements `<object|array> (optional)`**  
  specifies interfaces that should be enforced.

* **properties `<object> (optional)`**  
  specifies public properties for the object. This is useful for initializing public properties to default values. Also, unlike public properties created with `this.*`, members in the properties object can be inherited.

###Returns
* The class object 

###Example Class
    ds.make.class({
        type: 'System.Utils.Logger',
        constructor: function(useConsole){ 
            this.useConsole=useConsole; 
        },
        log: function(str){ 
            if (this.useConsole) console.log(str); 
        }
    }); 

    var write = new System.Utils.Logger(true);
    write.log('Hello ds.oop!');

###Example Static Class
    ds.make.static.class({
        type: 'System.Utils.Logger',
        log: function(str){ 
            console.log(str); 
        }
    });
    System.Utils.Logger.log('Hello ds.oop!');

For more information on ds.make.class check out the [[Getting Started]] Guide or the [[Tutorial]]

[Back to Home](Home)