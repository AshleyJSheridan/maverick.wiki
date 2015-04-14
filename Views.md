#<a name="views"></a>Views
Within your controllers you can call a view like this:

```php
$view = view::make('view_file')->render();
```

The <code>make()</code> call references the file of the view (without the <code>.php</code> file extension) and the <code>render()</code> call creates the HTML output.

To pass additional data along to the view you can chain on a <code>with()</code> call:

```php
$view = view::make('includes/template')->with('page', 'form')->render();
```

You can chain on as many <code>with()</code> calls as you need, and put whatever want into them. From within the view, you can get at your data with a call like this:

```php
data::get('page');
```

If you wish to suppress the automatic output of your rendered page, pass in a <code>false</code> parameter to the <code>render()</code> call like so:

```php
->render(false);
```

This causes the method to return the HTML (or other content) instead of echoing it to the output stream.

## <a name="headers"></a>View Headers
At times you will need to set specific headers for a request, which you can do by chaining a call to `headers()` with an associative array of headers to send. The most common headers have some validation on the values you can pass in, but anything outside of that is also allowed, so you can pass in custom header values too.

The headers that have validation attached are:

* `status` - you would pass this just a single number matching a valid HTTP status code, and the correct header will be produced
* `content-type` - this just checks that the passed value matches a traditional MIME type format
* `content-disposition` - this checks to see if the value is set to `attachment; filename="filename"` - _if any valid type is missing from this header please let me know what you think it should allow_
* `cache-control` - checks that the passed value is within the bounds of the specification for this header
* `pragma` - checks the passed value is set to either `cache` or `no-cache`
* `expires` and `last-modified` - this is checked for a valid date format with human-readable timezone
* `content-length` - checks the passed value is an integer

Any other headers are passed through as-is, so you should do the usual security checks if you are setting headers from any user-generated content.

If caching is enabled, the headers are also saved and added to the output when a page is served up from the cache.

## <a name="templating"></a> Templating

A basic templating system has been implemented which can be used to insert content from either values passed with a `with()` call, or from the I18n methods (if multi-lingual options are enabled in the config).

The basic syntax for a string or number passed in is:

```html
{{variable}}
```

This substitutes the `$variable` into the rendered output.

If the passed data is an array, the renderer will attempt to convert it to a string for the output. You can alternatively specify individual array elements with template code like this:

```html
{{data.4.colour1}}
```

Assuming a PHP construct like:

```php
$data = array(
	'red',
	'green',
	'blue',
	'yellow',
	array
		'colour1' => 'orange',
		'colour2' => 'purple',
		'colour3' => 'pink',
	)
);
```

To use the I18n language functions in your templates, the following will use the `_('string')` calls:

```html
{{_("string")}}
```

The type of quotes (single or double) does not matter, either are accepted.

## <a name="custom_template_parsing"></a> Custom Template Parsing

There may be times when the two existing template methods aren't quite enough for you, and you need something a bit more specific. This can be achieved with custom template parsers.

In order to add one, you need to first create a static method that will be the end result of a `preg_replace_callback()` call, like so:

```php
static function parse_handler_example($matches = array() )
{
	$char = '';
	switch($matches[1])
	{
		case 'arrow':
			$char = '→';
			break;
		case 'chess':
			$char = '♔';
			break;
		case 'snowman':
			$char = '☃';
			break;
	}
	
	if(strlen($char))
		$matches[0] = str_repeat ($char, intval($matches[3]));
	
	return $matches[0];
}
```

This would simply use a specific number of the special character as a replacement string.

The next thing to do is register this method with the `view` class:

```php
$view = view::make('home')->parse_handler('custom_snippet', 'main_controller->parse_handler_example')->render(true, true);
```

Which adds in this method as a handler for all template snippets that begin with `{{custom_snippet:`. You would then use it in your templates with:

```html
{{custom_snippet:arrow:5}}

{{custom_snippet:snowman:15}}
```

Which would output the following:

```
→→→→→
☃☃☃☃☃☃☃☃☃☃☃☃☃☃☃ 
```

The callback can be passed between 1 and 3 matched arguments, consisting of letters, numbers, and underscores. The parameters are passed on into the array in your static method with the following indexes:

* `1` is your first parameter
* `3` is your second parameter
* `5` is your third parameter

Custom template parsers are run before variable parsers, but after I18n parsers, so bear that in mind if you're relying on specific content to be in your template that your custom parsers might need.

If you add several custom template parsers, each one will be run in the order you added it.