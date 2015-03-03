## ds.extend( dest, src )
This function provides a quick way to extend existing objects. Note: this is a shallow object copy.

###Arguments
* **dest `<object>`**  
  the destination object
* **src `<object>`**  
  the source object containing properties to copy

###Returns
* **undefined**

###Example Usage
    var obj = { a: 1 };
    ds.extend(obj, { b: 2 }); // obj is now { a:1, b:2 }

[Back to Home](Home)