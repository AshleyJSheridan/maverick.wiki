#Form Validation
Form validation is very important, and MaVeriCk takes advantage of the new validation features built into the latest versions of PHP. This means that validation is solid and doesn't rely on a half-baked regular expression. As [this quote by Jamie Zawinski](http://blog.codinghorror.com/regular-expressions-now-you-have-two-problems/) points out:

> Some people, when confronted with a problem, think 
> "I know, I'll use regular expressions."
> Now they have two problems.

At the heart of the validator class is the <code>make()</code> method which accepts an array of rules, one element per form element that you wish to validate.

```php
$rules = array(
	'name' => array('required', 'between:2:50'),
	'email' => array('required', 'email'),
	'vehicle' => array('required'),
	'colour' => array('required_if_value:vehicle:car'),
);

validator::make($rules);

if(validator::run())
{
	//...
}
```

There are two different ways to set up rules:

##<a name="multiple-vs-single-rules"></a>Multiple vs Single Rules
The most basic form of rule binding is a single rule per form element:

```php
$rules = array(
	'web_address' => 'url',
	'phone' => 'phone',
);
```

This is fine if you only want one rule to be applied, but often you want more, such as making a field both required and checking if the value is a valid email:

```php
$rules = array(
	'email' => array('required', 'email'),
);
```

This allows you to couple a lot of simple rules to create some quite useful validation. The rules you can use are:

##<a name="rules"></a>Rules
There are many types of validation rules:

* [accepted](#rule-accepted)
* [after](#rule-after)
* [alpha](#rule-alpha)
* [alpha_apos](#rule-alpha_apos)
* [alpha_dash](#rule-alpha_dash)
* [alpha_numeric](#rule-alpha_numeric)
* [before](#rule-before)
* [between](#rule-between)
* [confirmed](#rule-confirmed)
* [email](#rule-email)
* [in](#rule-in)
* [ip](#rule-ip)
* [mimes](#rule-mimes)
* [min](#rule-min)
* [max](#rule-max)
* [numeric](#rule-numeric)
* [phone](#rule-phone)
* [regex](#rule-regex)
* [required](#rule-required)
* [required_if](#rule-required_if)
* [required_if_yes](#rule-required_if_yes)
* [required_if_value](#rule-required_if_value)
* [size](#rule-size)
* [url](#rule-url)

###<a name="rule-accepted"></a>Accepted
This checks to see that a field has a value that is one of '1' (the string 1), 'y', 'yes', or 'checked'

###<a name="rule-after"></a>After
The <code>after</code> rule is given a date and the value is checked to see if it contains a date after the one in the rule. Note that dates are parsed by the <code>strtotime()</code> function so they should be in a format that PHP can understand.
The usage is:

```php
'birth' => array('after:2000-01-01'),
```

###<a name="rule-alpha"></a>Alpha
This rule checks that a fields value consists only of letters or spaces, using the regular expression <code>\p{L}</code> to check for letters instead of the older and incorrect <code>[a-z]</code>

###<a name="rule-alpha_apos"></a>Alpha_Apos
This rule is like the alpha rule but also allows apostrophes, to account for names like *O'Reilly*, for example

###<a name="rule-alpha_dash"></a>Alpha_Dash
Like the alpha rule, but it allows for hyphens and underscores also.

###<a name="rule-alpha_numeric"></a>Alpha_Numeric
Like the alpha rule but allows for numbers, including the characters <code>. - +</code>

###<a name="rule-before"></a>Before
The before rule behaves the same as the <code>[after](#rule-after)</code> rule, but checks that the field date is before the one specified in the rule

###<a name="rule-between"></a>Between
The between rule checks that the given fields value is a number (floating point values are allowed too) between two given values:

```php
'age' => array('between:18:100'),
```

Note that the field value will be converted to a number by the normal PHP parsing rules, so a value of <code>123abc</code> becomes <code>(int)123</code>

###<a name="rule-confirmed"></a>Confirmed
The Confirmed rule can be used to check that one field matches another, e.g. for passwords or email checking. The usage is:

```php
'email' => array('confirmed:name_of_field_to_match'),
```

This rule will fail if either the named field does not exist or its value does not match the field this rule is being applied to.

###<a name="rule-email"></a>Email
The email rule uses the internal <code>filter_var()</code> functionality to determine if the specified value is a valid email address. This is always preferred over [attempting to validate an email address with a regular expression](https://www.google.co.uk/search?q=why+not+to+validate+an+email+with+a+regex&oq=why+not+to+validate+an+email+with+a+regex).

###<a name="rule-in"></a>In
This rule checks that the given field value is within a finite range of values:

```php
'gender' => array('in:male:female:other'),
```

###<a name="rule-ip"></a>IP
The ip rule checks that the field value is a valid IPv4 or IPv6 formatted address, using the internal <code>filter_var()</code> function of PHP

###<a name="rule-mimes"></a>Mimes
This checks that an uploaded file matches against a list of specified mime-types. Wildcard types are accepted, for example:

```php
'file' => array('required', 'mimes:jpeg:gif:image/png:text/*'),
```

This would check to see that the uploaded file is either a text type (such as `text/plain`, or `text/html`) or one of the following image types:

* image/jpeg
* image/gif
* image/png

To make this rule more useful, it relies on the `\helpers\file` helper class to determine the file mime type (if the file was successfully uploaded to the temporary location, which it should be under normal circumstances) rather than rely on the mime type that is sent by the server. This makes the check more secure.

###<a name="rule-min"></a>Min
This rule checks a given field value is ≥ the value specified in the rule:

```php
'age' = array('min:18'),
```

If the field is a file upload, the filesize is checked. File sizes are measured in bytes.

###<a name="rule-max"></a>Max
This is like the min rule but checks that a field value is ≤ the one specified in the rule.

```php
'age' = array('max:100'),
```

If the field is a file upload, the filesize is checked. File sizes are measured in bytes.

###<a name="rule-numeric"></a>Numeric
The numeric rule just checks that the field value is recognised by PHP as being a number.

###<a name="rule-phone"></a>Phone
The phone rule checks that the field is at least 8 characters long and is made up of digits, spaces, or plus and minus sign.

###<a name="rule-regex"></a>Regex
The regex rule is fairly complicated, and allows you to create a regular expression by which you validate the user input. So, for example, to validate a valid UK postcode:

```php
'postcode' => array('required', 'regex:/^([a-pr-uwyz][a-hk-y]{0,1}\d[\da-hjkst]{0,1} \d[abd-hjlnp-uw-z]{2})$/i'),
```
###<a name="rule-required"></a>Required
Probably the most necessary rule, this checks that a field exists in the posted data and has a non-empty value.

###<a name="rule-required_if"></a>Required_if
This rule will set a field as required only if another exists and is not empty. So, to make the `email` field mandatory only if the `contact_me` field is set:

```php
'email' => array('required_if:contact_me'),
```

###<a name="rule-required_if_yes"></a>Required_if_yes
This rule is similar to the `required_if`, but it checks that the value of the second field is something that would pass with the `rule_accepted` rule (e.g. '1', 'yes', 'y', 'checked'):

```php
'email' => array('required_if_yes:contact_me'),
```

###<a name="rule-required_if_value"></a>Required_if_value
This rule is like `required_if_yes` but you pass in another argument which is the value you want your second field to match before making your first one mandatory. You can use this to set a field as required if another field has a specific value when submitted:

```php
'colour' => array('required_if_value:vehicle:car'),
```

###<a name="rule-size"></a>Size
This rule checks to see if a files' size or a string matches the exact value specified as the argument to the rule. File sizes are in bytes.

```php
'image' => array('size:1024'), // accepts a file of exactly 1MB
'pin' => array('size:4'), // accepts a pin of length exactly 4
```

###<a name="rule-url"></a>URL
This rule uses the internal PHP <code>filter_var()</code> function to check that the field value is a valid URL.

##<a name="failure-messages"></a>Failure Messages
The message that gets returned and made available in your view when a field fails the validation process is set out in the <code>/maverick/config/validator.php</code> file.

The format of these uses <code>%s</code> as placeholders. The first one is the name of the field, the second is the first argument of the rule, the third is the second argument, and so on. So, for example, the between rule uses 3 <code>%s</code> placeholders because it accepts two arguments:

```php
'between' => 'The %s field must be between %s and %s',
```

You can change these messages as your application requires. Currently there is no provision to allow for custom validation messages per form.

##<a name="displaying-errors"></a>Displaying Errors
There are a few different ways to display or return error messages in your view. The simplest and probably the most useful is to just show the first error for a given field:

```php
echo validator::get_first_error('name');
```

If you wish to get all errors for a given field, then you would use this syntax:

```php
echo validator::get_all_errors('name');
```


*Note that the returned value is an array of errors, so you can't just echo is straight out into your view, you will need to loop through it*

If instead you wish to get all errors for the entire form, then you can pass no field name to the <code>get_all_errors()</code> method.

Lastly, if you just want the number of fields with errors (if a field has more than one error it will only count once in this value) then you can use this method of the validator class:

```php
validator::get_error_count();
```

You could use this in your view to determine how best to display errors if there are a lot of them, for example.

###<a name="wrapping-tags-around-errors"></a>Wrapping Tags Around Errors
Displaying an error as-is might not be what you always want, and it may be beneficial to wrap your individual errors with custom HTML tags or other text. For this, both of the error methods mentioned above can take an optional second argument that is an array containing the opening and closing tags:

```php
validator::get_first_error('name', array('<span class="error">', '</span>'));

validator::get_all_errors(null, array('<span class="error">', '</span>'));
```

When using the latter method, each error for the every field is wrapped with the given tags. You can still pass in the name of a field to this method to only retrieve errors for a specific field.