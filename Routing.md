#Routing
The routing in MaVeriCk is fairly flexible, and allows you to route different types of request to different controllers or controller methods.

A point to note is that if the config setting <code>config.xss_protection</code> is enabled then the routes that are requested are filtered. This can prevent against some URL injection attacks.

A typical route to the URL <code>/form</code> would be setup like this:

```php
route::get('form', 'main_controller->form');
```

The first argument is the URL path you're trying to match against (without the leading forward slash). This does not have to be a plain string either, and you can pass it a string regex, for example:

```php
route::any('^te[st]{2}', 'main_controller->regex_route_test_controller');
```

This would match the following requests made to the application:

* /test
* /tess
* /tets
* /tett

Regular expression matching in the routes can be a very powerful and flexible way of building your application.

###<a name="route-arguments"></a>Route Arguments
You can pass in arguments to your controller from matched parts of the route, and even construct strings that allow you to include multiple parts of a match by using the third argument to the <code>get()</code> method:

```php
route::get('articles/([a-z]{2})/([a-z]{2})', 'main_controller->articles', '$1-$2');
```

This would take the two matched arguments from the regular expression (each one matches 2 letters) and pass them in as a string in the form <code>'aa-bb'</code> to your controller method.

If you wish to pass the matched URL parameters in as separate arguments, then you can do that by passing them in with an array:

```php
route::get('articles/([a-z]{2})/([a-z]{2})', 'main_controller->articles', array('$1', '$2') );
```

###<a name="post-and-get-routing"></a>POST and GET Routing
So, for example, imagine a form that posts to itself. You can have one route set up that just displays the form and does nothing more, and a second route that handles submitted data and processes it:

```php
route::get('form', 'main_controller->form');
route::post('form', 'main_controller->form_post');
```

This means that you can avoid loading in any extra validation classes when it's not necessary, and keep your requests as quick or complex as they actually need to be.

If you want a route that responds to both GET and POST requests, then you can use the <code>any</code> type:

```php
route::any('', 'main_controller->home');
```

###<a name="error-routing"></a>Error Routing
You can capture (404 only at the moment) errors and push them to a specific controller with a route like this:

```php
route::error('404', 'main_controller->error');
```

This allows you to set up a default action when there is a request to a route that does not yet exist.

###<a name="route-pre-parsing"></a>Route Pre-Parsing
At times it may be necessary to pre-parse the requested URLs before the routing happens, such as when you want to automatically set the language of the application based on URL segments.

In order to do this, you need to set a controller and method to call in your main config file, like this:

```php
'route_preparser' => 'route_controller->lang_filter',
```

This instructs the framework to call the <code>lang_filter()</code> method of the <code>route_controller</code> class before routing begins. <em>Note, it's not required that the route pre-parse method be in its own controller, but that can keep things a little tidier.</em>

The pre-parser has no requirements of what it must do. An example of how one might detect language culture parameters in the URL and set the application logic would be like this:

```php
function lang_filter()
{
	// any URL pre-parsing logic goes here
	// for example, this method will look for language culture segments in the URL, and return the default language of the app
	$regex = '/^\/?([a-z]{2})\/([a-z]{2})\b/';
		
	if(preg_match($regex, $_SERVER['REQUEST_URI'], $matches) )
	{
		// remove those matched segments from the URL so that regular routing can take place
		$_SERVER['REQUEST_URI'] = '/' . substr($_SERVER['REQUEST_URI'], 6);
			
		// as the app will use this if it exists - we should also strip the same parts out of this if they exist there
		if(isset($_SERVER['REDIRECT_URL']) && preg_match($regex, $_SERVER['REDIRECT_URL']) )
			$_SERVER['REDIRECT_URL'] = '/' . substr($_SERVER['REDIRECT_URL'], 6);
			
		// return the language culture member variable on main app object
		$app = \maverick\maverick::getInstance();
		$app->language_culture = "{$matches[1]}_" . strtoupper($matches[2]);
	}
}
```