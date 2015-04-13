#Multiple Languages
MaVeriCk supports i18n language cultures using <code>gettext()</code> and <code>.po</code> files. Firstly, you need a config file called <code>lang.php</code> in your main config directory. The contents of the file should look like this:

```php
<?php
return array(
	
	// see https://msdn.microsoft.com/en-gb/library/ee825488%28v=cs.20%29.aspx for a full list of language cultures
	// this *is* case-sensitive and match the culture exactly for best interoperability with translating tools
	// this will be used as the defaul language culture
	// if this is set to empty, then it will default to en-GB from within the base maverick class itself, you should not specify the .utf8 ending for this!
	// finally, you can use either hyphens or the underscore here, as hyphens will be replaced by underscores internally
	'default' => 'en-GB',
	
	'active' => true,	// set this to true if you want to make use of i18n translation features in your application
);
```

This sets the default language to use for the application, and instructs MaVeriCk to use multiple languages. If <code>active</code> is missing or not set to true then the framework will not properly set the language environment settings, so you may get unexpected output from your <code>gettext()</code> calls.

That's it set up. From within your views you can then call any of the <code>gettext()</code> functions, such as:

```php
echo _('test');
```

The <code>.po</code> and <code>.mo</code> files should be kept within the <code>/maverick/locale/</code> directory, in the normal gettext structure, e.g.:

* /maverick/locale
	* en_GB
		* LC_MESSAGES
	* de_DE
		* LC_MESSAGE

Each <code>.po</code> file should be called <code>maverick.po</code> unless you change the gettext message space in any of your calls (such as with <code>dcgettext()</code> ).