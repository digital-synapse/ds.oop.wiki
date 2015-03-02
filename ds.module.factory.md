## ds.module.factory( name, dependencies )
This function accepts a string that will be used to create a factory. Note: This is similar to factory in angularJS. If you are using angular you should use the angular factory instead. 

###Arguments
* **name `<string>`**  
  a unique name for this factory

* **dependencies `<array>`**  
  this is the list of factory dependencies. 

###Returns
* **module scope `<object>`**
  the return object contains 2 functions
  * controller( name, dependencies )
  * factory( name, dependencies ) 
 
###Example Usage
  ds.module('Test',[])

  .factory('Child', [function() {
     return 'I am a dependency of Parent';
  }]);

  .factory('Parent', ['Child', function(Child) {
     alert(Child);
  }]);

[Back to Home](Home)