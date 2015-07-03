#File Helper
The file helper contains methods for dealing with files (obviously!) and are used like this:

```php
$file = new \helpers\file();
echo $file->type();
```

The constructor can accept an optional string path, but this can be set later:

```php
$file = new \helpers\file('/path/to/file');
// or...
$file = new \helpers\file();
$file->path = '/path/to/file');
```

The available methods for this class are:

```php
type($no_symbolic_check = false); // determine what a path points to, either a file or directory. The optional argument highlights if it's also a symbolic link.

size($human_size = false); // determines the size in bytes of a file (or directory on some file systems). The optional argument returns the size in a human-readable string

tree($dir=false); // creates a multi-dimensional array representing the directory/file tree of a given path

info(); // returns a stdClass object containing information on a file, such as mime type, creation dates, and permissions
```

If you're attempting to use the `info()` call and it's not correctly detecting the file type, it may be the case that your PHP installation doesn't have a Magic MIME file available. If so, you can use your own and instruct your instance where to find it with:

```php
$file = new \helpers\file();
$file->magic_file = '/path/to/magic/mime/file';
```