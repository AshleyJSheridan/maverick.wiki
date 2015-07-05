#Form Helper
The form helper is part of the HTML helper class, and allows you to build an HTML5 form with all elements.

The basic usage is:

```php
$elements = '{
	//json element objects, each element is an array of properties
}';

$form = new \helpers\html\form('name', $elements);
```

You can specifiy more detailed form parameters by setting options on the `$form` object directly. The options that can be set are:

* `name` - the form name
* `method` - either `get` or `post`
* `enctype` - one of: `application/x-www-form-urlencoded`, `multipart/form-data`, `text/plain`, or `application/json`
* `labels` - how should label tags wrap elements? One of:
	* `wrap` - wrap the element, the text of the label is before the element
	* `wrap-after` - wrap the element, label text is after the element
	* `before` - the label tag is before the element, and uses the `for` attribute
	* `after` - the label tag is after the element, and uses the `for` attribute
	* `none` - no label tags
* `novalidate` - adds the `novalidate` attribute to the `form` tag
* `snippets` - a directory containing HTML snippets which can override the default snippets used for elements, etc

## <a name="helpers-form-elements"></a> Defining Form Elements
Form elements are specified as a JSON formatted array of elements, with each element an object of parameters.

A typical form element would be like:

```json
{
	"element":{"type":"select","label":"Title","class":"form_title","id":"form_title","values":["Mr","Mrs","Miss","Other"],"validation":["required"]}
}
```

This creates an element of the `select` type, with the corresponding title, class, and id values. It then sets the option values to the following list. Finally, it adds the required attribute to the form element.

A typical text element is like:

```json
{
	"name":{"type":"text","label":"Name","class":"form_name","id":"form_name","value":"John Smith","placeholder":"John Smith","validation":["required","alpha"]},
}
```

This gives the element a default value and a placeholder, and sets the `required` attribute. Currently the only validation rule that adds an extra attribute to a form element is `regex` which specifies the regular expression `pattern` to use on the element.

Valid form element types are:

* Checkbox (Input)
* Color (Input)
* Datalist (Input)
* Date (Input)
* Email (Input)
* File (Input)
* Hidden (Input)
* Number (Input)
* Password (Input)
* Radio (Input)
* Range (Input)
* Select
* Submit (Input)
* Tel (Input)
* Text (Input)
* Textarea
* Time (Input)
* URL (Input)

More are planned to be added in the future.

## <a name="helpers-form-json-params"></a> Form JSON Parameters
The following parameters can be specified in the JSON string passed to the form constructor:

* `type` - required by every element, this indicates the element type
* `value` - sets the value for elements that use a single value, such as text, hidden, or email inputs
* `values`  - sets the values for elements that expect a series of values, such as select lists, or a group of checkboxes
* `label` - sets the text to use in the label for the element (or the group label for checkboxes and radio buttons)
* `placeholder` - sets the placeholder text for elements that can use them
* `class` - sets the class for the element
* `id` - sets the id for an element, required only when using labels that don't wrap their element
* `validation` - an array of any of the following that set certain restrictions on the type of input they accept as valid:
	* 'required' - sets the `required` attribute on the element
	* 'size:n' - sets the size of the element
	* 'min:n' & 'max:n' - the minimum and maximum values for a number field
	* 'minlength:n' & 'maxlength:n' - set the minimum and maximum length of values for the element, or valid dates and time formats for `date` and `time` elements respectively
	* 'accept:mime1,mime2' - set this to a list of mime types that a file input element will accept
	* 'step:n' - the step increment for a number field
	* 'regex:expression' - adds a placeholder attribute to a form element
* `spellcheck` - whether to enable spell checking on this field or not

## <a name="helpers-form-snippets"></a> Overriding Element Snippets
You can override any of the HTML snippets found in the `/maverick/vendor/helpers/html/snippets` directory by specifying a directory of alternative snippets like so:

```php
$form->snippets = MAVERICK_VIEWSDIR . 'includes/snippets';
```

This will instruct the form HTML helper to first look in this directory for a given element or form snippet. If one cannot be found, then MaVeriCk will default back to the one in the `/maverick/vendor/helpers/html/snippets` directory.

You can use the existing snippets as a template guide to see what you can add. As further additions are made to the framework, this documentation and the snippets in the repository will be updated.