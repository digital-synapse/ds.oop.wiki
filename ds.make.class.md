## ds.make.class( object )
This function accepts an object that will be used to construct the class.

###Object Arguments
* **type `<string>`**  
  used to name the class/namespace

* **constructor `<function> (optional)`**  
  this is the optional constructor function

###Example Usage
    ds.make.class({
        type: 'System.Utils.Logger',
        constructor: function(useConsole){ 
            this.useConsole=useConsole; 
        },
        log: function(str){ 
            if (this.useConsole) console.log(str); 
        }
    }) 

    var write = new System.Utils.Logger(true);
    write.log('Hello ds.oop!');

[Back to Home](Home)