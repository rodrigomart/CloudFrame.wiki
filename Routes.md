Creating Routes in CloudFrame and made through the **Route** method. A single route can route can receive diverssos methods of through the **HttpRequest** request.


## Route method
**Route** method accepts two parameters.

1. The _route_ parameter is a string that defines a virtual path to a procedure.
2. The _procedure_ parameter it is a callback created to perform the processing of the request.

``` php
$cloud->Route('home', function(){
  // Your code
});
```

## Defining routes
The routes are defined in the form of string and accept two types of markers _(:any)_ and _(:num)_.

* The (:any) marker is used for both texts and for numbers.
* The (:num) marker is used exclusively to numbers.

The markers are passed to the callback function as parameters in the same order the url.

``` php
$cloud->Route('home/(:any)', function($slug){
  // Your code
});
```

## Callback functions
CloudFrame can work with four types of procedures.

* Function name in string format.
* A class is a method in string format. (Here and declared Statica but the method must not be static)
* An array element containing an object and the method name.
* A callback function.

``` php
$cloud->Route('home', 'function');
$cloud->Route('home', 'Class::Method');
$cloud->Route('home', [new Class, 'Method']);
$cloud->Route('home', function(){});
```

> Note:
The parameters passed to the callback should be in the order of the markers in the url and can contain a default value.

## Checking routes
You can check if a route is through the method **RouteExists**.

``` php
if($Cloud->RouteExists('home')){
    // Your code
}
```