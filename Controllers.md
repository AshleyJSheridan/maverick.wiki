#Controllers
Controllers in your application should handle the business logic, and all controllers should inherit from the <code>base_controller</code> class:

```php
class main_controller extends base_controller
{}
```

Within the class, all methods that will be called by a route should be public. You can use private methods internally where you may need to share parts of logic across various route methods.

There are no requirements on what you do or return within a controller, but typically you would create a <code>view</code>