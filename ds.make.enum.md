## ds.make.enum( object )
This function accepts an object that will be used to construct the enumerator. This enumerator may be used as both a collection and as an object.

###Object Arguments
The object should be a simple unnested object with properties.

###Example Usage
    var COLOR = ds.make.enum({
        RED: 'red',
        GREEN: 'green',
        BLUE: 'blue'
    }); 

    console.log( COLOR.RED );    // prints 'red'
    console.log( COLOR['RED'] ); // prints 'red'
    console.log( COLOR.red );    // prints 'RED'
    console.log( COLOR['red'] ); // prints 'RED'

[Back to Home](Home)