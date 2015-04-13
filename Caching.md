#Caching
MaVeriCk comes with support for APC or file-based caching, configured through the cache config file. The options within are obvious and well-commented.

To force clear the cache there is a method to force clear the cache, but in order for it to work you must use it within the `index.php` file before the call to the `getInstance()` method, like this:

```php
require_once MAVERICK_BASEDIR . 'vendors/maverick/maverick.php';

\maverick\cache::clear();	// insert this line here

$app = \maverick\maverick::getInstance();
$app->build();
```

Alternatively, you can put it within any route that is called only via POST, as POST routes are not cached because they could change the server state.