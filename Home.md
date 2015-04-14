# MaVeriCk
![MaVeriCk Logo](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/large_w600.png)
MaVeriCk is a lightweight PHP MVC framework, that comes with the typical features required for small websites:


* Versatile config across multiple files - so you can split the DB config from your validation error messages, etc.
* Class autoloading - don't worry about everything being included at the beginning of your code, and load only what you use
* Versatile routing based on the type of request. You don't want to load in the validator the first time you display a form page, only once it's been submitted, so you can split your GET and POST requests right at the start
* Powerful DB abstraction layer based loosely on the ActiveRecord pattern - allowing for complicated queries to be built in an object orientated manner, and queries will be properly parameterised
* Powerful form validation based on arrays of rules, based a little on the concept behind triggering validation rules in Laravel.
* Simple views that you can chain as many extra parameters to as you want

This documentation will instruct on how to get it set up on a server and how to use it.

## Contents
* [Installing](https://github.com/AshleyJSheridan/maverick/wiki/Installing)
	* [Installing Composer Modules](https://github.com/AshleyJSheridan/maverick/wiki/Installing#composer-modules)
* [Configuration](https://github.com/AshleyJSheridan/maverick/wiki/Configuration)
	* [Retrieving Config Settings](https://github.com/AshleyJSheridan/maverick/wiki/Configuration#retrieving-config-settings)
* [Routing](https://github.com/AshleyJSheridan/maverick/wiki/Routing)
	* [Route Arguments](https://github.com/AshleyJSheridan/maverick/wiki/Routing#route-arguments)
	* [POST and GET Routing](https://github.com/AshleyJSheridan/maverick/wiki/Routing#post-and-get-routing)
	* [Error Routing](https://github.com/AshleyJSheridan/maverick/wiki/Routing#error-routing)
	* [Route Pre-Parsing](https://github.com/AshleyJSheridan/maverick/wiki/Routing#route-pre-parsing)
* [Controllers](https://github.com/AshleyJSheridan/maverick/wiki/Controllers)
* [Models](https://github.com/AshleyJSheridan/maverick/wiki/Models)
	* [Select Queries](https://github.com/AshleyJSheridan/maverick/wiki/Models#select-queries)
		* [WHERE Clauses](https://github.com/AshleyJSheridan/maverick/wiki/Models#where-clauses)
		* [JOIN Clauses](https://github.com/AshleyJSheridan/maverick/wiki/Models#join-clauses)
		* [GROUP BY Clause](https://github.com/AshleyJSheridan/maverick/wiki/Models#group-by-clause)
		* [ORDER BY Clauses](https://github.com/AshleyJSheridan/maverick/wiki/Models#order-by-clauses)
	* [Insert Queries](https://github.com/AshleyJSheridan/maverick/wiki/Models#insert-queries)
	* [Update Queries](https://github.com/AshleyJSheridan/maverick/wiki/Models#update-queries)
	* [Delete Queries](https://github.com/AshleyJSheridan/maverick/wiki/Models#delete-queries)
* [Views](https://github.com/AshleyJSheridan/maverick/wiki/Views)
	* [View Headers](https://github.com/AshleyJSheridan/maverick/wiki/Views#headers)
	* [Templating](https://github.com/AshleyJSheridan/maverick/wiki/Views#templating)
* [Form Validation](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation)
	* [Multiple vs Single Rules](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation#multiple-vs-single-rules)
	* [Rules](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation#rules)
	* [Failure Messages](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation#failure-messages)
	* [Displaying Errors](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation#displaying-errors)
		* [Wrapping Tags Around Errors](https://github.com/AshleyJSheridan/maverick/wiki/Form-Validation#wrapping-tags-around-errors)
* [Caching](https://github.com/AshleyJSheridan/maverick/wiki/Caching)
* [Multiple Languages](https://github.com/AshleyJSheridan/maverick/wiki/Multiple-Languages)
* [Error Logging](https://github.com/AshleyJSheridan/maverick/wiki/Error-Logging)
* [Helpers](https://github.com/AshleyJSheridan/maverick/wiki/Helpers)
	* [File Helper](https://github.com/AshleyJSheridan/maverick/wiki/File-Helper)
	* [Image Helper](https://github.com/AshleyJSheridan/maverick/wiki/Image-Helper)
		* [Image Helper Write Method](https://github.com/AshleyJSheridan/maverick/wiki/Image-Helper#helpers-image-write)
		* [Image Helper Effects Filters](https://github.com/AshleyJSheridan/maverick/wiki/Image-Helper#helpers-image-effects)
	* [Form Helper](https://github.com/AshleyJSheridan/maverick/wiki/Form-Helper)
		* [Defining Elements](https://github.com/AshleyJSheridan/maverick/wiki/Form-Helper#helpers-form-elements)
		* [Overriding Element Snippets](https://github.com/AshleyJSheridan/maverick/wiki/Form-Helper#helpers-form-snippets)

## <a name="licensing"></a>Licensing
MaVeriCk is available under the MIT License

The MIT License (MIT)

Copyright (c) 2015 Ashley Sheridan

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: 

* The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
* THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.