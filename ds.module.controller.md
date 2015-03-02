## ds.module.controller( name, dependencies )
This function accepts a string that will be used to create a controller. Note: This is similar to controller in angularJS. If you are using angular you should use the angular controller instead. 

###Arguments
* **name `<string>`**  
  a unique name for this controller

* **dependencies `<array>`**  
  this is the list of controller dependencies. 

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

  .controller('Parent', ['Child', function(Child) {
     alert(Child);
  }]);

[Back to Home](Home)