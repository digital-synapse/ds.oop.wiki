## ds.type( object )
This function will return the type of the class or object as the fully qualified namespace. ds.type also works with built in javascript objects.

###Example Usage
    ds.make.class({
        type: 'Example.Class'
    });
    var object = new 'Example.Class';

    console.log( ds.type( Example.Class ) );    // prints 'Example.Class'
    console.log( ds.type( object ) );           // prints 'Example.Class'
    console.log( ds.type({}) == TYPE.Object );  // true
    console.log( ds.type([]) == TYPE.Array );   // true

[Back to Home](Home)