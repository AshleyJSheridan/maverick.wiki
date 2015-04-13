# MaVeriCk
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
* [Routing](#routing)
	* [Route Arguments](#route-arguments)
	* [POST and GET Routing](#post-and-get-routing)
	* [Error Routing](#error-routing)
	* [Route Pre-Parsing](#route-pre-parsing)
* [Controllers](#controllers)
* [Models](#models)
	* [Select Queries](#select-queries)
		* [WHERE Clauses](#where-clauses)
		* [JOIN Clauses](#join-clauses)
		* [GROUP BY Clause](#group-by-clause)
		* [ORDER BY Clauses](#order-by-clauses)
	* [Insert Queries](#insert-queries)
	* [Update Queries](#update-queries)
	* [Delete Queries](#delete-queries)
* [Views](#views)
	* [Templating](#templating)
* [Form Validation](#form-validation)
	* [Multiple vs Single Rules](#multiple-vs-single-rules)
	* [Rules](#rules)
	* [Failure Messages](#failure-messages)
	* [Displaying Errors](#displaying-errors)
		* [Wrapping Tags Around Errors](#wrapping-tags-around-errors)
* [Caching](#caching)
* [Multiple Languages](#multiple-languages)
* [Error Logging](#error-logging)
* [Helpers](#helpers)
	* [File Helper](#helpers-file)
	* [Image Helper](#helpers-image)
		* [Image Helper Write Method](#helpers-image-write)
		* [Image Helper Effects Filters](#helpers-image-effects)
	* [Form Helper](#helpers-form)
		* [Defining Elements](#helpers-form-elements)
		* [Overriding Element Snippets](#helpers-form-snippets)

## <a name="licensing"></a>Licensing
MaVeriCk is available under the MIT License

The MIT License (MIT)

Copyright (c) 2015 Ashley Sheridan

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions: 

* The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
* THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.