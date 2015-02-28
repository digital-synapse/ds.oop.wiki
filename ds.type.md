## ds.type( object )
This function will return the type of the class or object as the fully qualified namespace. ds.type also works with built in javascript objects.

###Example Usage
    var C = ds.make.class({
        type: 'Example.Class'
    });
    var object = new C;

    console.log( ds.type( C ) );                // prints 'Example.Class'
    console.log( ds.type( object ) );           // prints 'Example.Class'
    console.log( ds.type({}) == TYPE.Object );  // true
    console.log( ds.type([]) == TYPE.Array );   // true

[Back to Home](Home)