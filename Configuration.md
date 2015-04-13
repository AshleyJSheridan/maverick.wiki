#Configuration

All configuration is handled by files within the <code>maverick/config</code> directory. Each config file is processed at the beginning once the framework loads up. You can add your own custom config files here, just remember that each one must return an associative array.

One advantage to keeping the config settings in separate files is that it allows you to have custom config settings for different environments. For example, your DB settings may be different on various server deployments, so you can just swap out that config file as necessary.

###<a name="retrieving-config-settings"></a>Retrieving Config Settings

At various points in your code, you may need to retrieve a specific config value. This can be done with the <code>get_config()</code> method of a <code>maverick</code> instance:

```php
$maverick = \maverick\maverick::getInstance();

$db = $maverick->get_config('db.database');
```

Don't worry about creating many calls to the <code>getInstance</code> method, as the class is a singleton and only initiates one instance of itself.