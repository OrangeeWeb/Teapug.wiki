# Direct Setup
Direct::[get, post, put, patch, delete, debug](url, [controller@method, controller, callable])
Example:
```php
Direct::get('/', 'MainController@index');
Direct::get('/profile', 'MainController@profile')->auth();

Direct::patch('/profile', 'MainController@update')->auth();
Direct::put('/register', 'AuthController@register');
Direct::get('/login', 'AuthController@login');
Direct::post('/login', 'AuthController@login_handle');

```
url = /test/{var}/{optional?}
add a ? at the end of a variable to make it optional like {var?}

if you do not set a method, it will try to call the route as a method instead
```php
Direct::get("/home", 'MainController');
```
This will try to call the home method in the MainController

## Aditional you can do:
for GET, POST, PATCH, PUT, DELETE at the same time (does not include ERROR)
```php
Direct::all(url, callable);
```
Or if you want more then one method but not all
```php
Direct::on([GET, POST, PATCH, PUT, DELETE, ERROR], url, callable);
```
 ## Filters:
 * ->cache(callable*) //if callable return true page will be cached or if callable = null
 * ->auth()
 * ->mod()
 * ->admin()
 * ->http_code(int) Will set the the http status code for the page
 * ->before(callable($request))
 * ->after(callable($request))