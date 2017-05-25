# Controllers

View Logic is run here then passed as variables to the views.
```php
namespace App\Controllers;

use View, Auth;

class MainController extends Controller {
   public function login(Request $data){
      $username = $params->post->username;
      return View::make('index', [
         'username' => $username,
      ]);
   }
}
```
By typehinting Request you will get a Request object back. By no typehinting you will get an array with both $_post and $_get

To make a JSON API just return an array insted of a View.

### Returning a view:

```php
View::make($page, $vars);
```

$page is the pug or php file you want to render. you can use . (dot) instead of a / (slash) when dealing with directories.

layout/head = layout.head
