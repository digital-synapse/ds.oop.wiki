## ds.make.namespace( nsstring, code )
This function accepts a string that will be used to construct a new namespace object.

###Arguments
* **nsstring `<string>`**  
  used to create the namespace

* **code `<function|object|array> (optional)`**  
  this is the optional object that will be injected into the new namespace

###Example Usage
    ds.make.namespace('A.Great.Bit.Of.Extra.Typing', {value:2}); 

    console.log(A.Great.Bit.Of.Extra.Typing.value);  // prints '2'

[Back to Home](Home)