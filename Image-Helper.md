# Image Helper
The image helper contains methods for dealing with images. This is still in progress so the helper methods are limited. The constructor works in one of two ways:

```php
$image = new \helpersimage('path/to/existing/image');
$image2 = new \helpers\image(null, 100, 100, 'jpg');
```

The second method accepts as arguments the width and height of your new image and the format you wish it to be. Currently only jpg, gif, and png are supported.

The available methods are:

```php
resize($width, $height, $type='regular');
/* the $width and $height arguments can be any of the following:
* # auto - will force $width to depend on the value of $height and vice-versa
* # nochange - force this dimension to remain unchanged
* # nn - a value of the pixel size for this dimension
* # nn% - a value of a percentage increase (above 100%) or decrease (below 100%) in size of the existing dimension value
*
* the $type is either 'regular' which allows the image to become distorted if no dimension is set to auto, or 'crop' which allows the image to be smart-cropped if necessary
*
* note that if both dimensions are set to 'auto' or 'nochange' then this method returns false and does nothing
*/

output($filename=null); // this outputs the image to the browser. Passing in a path and filename as a string argument will instead save the image to that location

write($text='', $x=0, $y=0, $width=0); // adds text to an image using the existing font, font size, and foreground colour

effect($filter, $params = array(), $repeat = 1 ); // this applies a filter effect to the image, the list of effects and their parameters is below

compare($img1, $img2, $level=5);
/*
* this is a static method which accepts two \helpers\image objects and returns a number that determines how visually similar the images are,
* the lower the number the more similar
* the third value determines how many chunks the image is broken into for comparison,
* higher values means a more detailed comparison
*/
```

##<a name="helpers-image-write"></a>Image Helper Write Method
The <code>write()</code> method is a little more complicated than some of the other image methods. First, you can set many of the font details by setting the member variables directly:

```php
$image->font = MAVERICK_BASEDIR.'views/LiberationSerif-Regular.ttf';
$image->foreground = '#fff';
$image->font_size = 18;
$image->line_height = 18;
```

The only requirements are:

* <code>font</code> must be a path to a valid ttf file. Some otf fonts can be used, but only if they contain ttf outlines
* <code>font_size</code> and <code>line_height</code> must be valid integers, representing the pixel sizes respectively
* <code>foreground</code> can be any valid hex colour value in the form:
	* &#35;rgb
	* &#35;rgba
	* &#35;rrggbb
	* &#35;rrggbbaa

The <code>write()</code> method itself takes 4 arguments (all optional):

* <code>$text</code> - the string to use, if empty the method does nothing and returns false
* <code>$x</code> and <code>$y</code> - the coordinates of the bottom left position for the line of text (or first line of text when forcing multi-line text)
* <code>$width</code> - the width of the text block to fit the text into. If this is 0 or not specified, the text will be all on one line. If it is a positive value, the text will wrap onto multiple lines in order to fit the width of the bounding box

##<a name="helpers-image-effects"></a>Image Helper Effects Filter

Below are the filter effects available and the parameters you will need to pass in, and a reference image:

![Reference image of earth](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth.jpg)

* <code>brightness</code> - this accepts a single number between -255 and 255 which is the brightness to apply
* <code>contrast</code> - this accepts a single number between -100 and 100 which adjusts the contrast
* <code>colorize</code> - this accepts 3 values in an array, each between -255 and 255 which is the colour adjustment you wish to apply. For example, passing in <code>array(-255, 0, 0)</code> will remove the red from the image
* <code>multiply</code> - this behaves like the multiply colour effect filter in Photoshop and accepts the same array of colour values as the <code>colorize</code> filter
<br/>![Multiply filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_multiply.jpg)
* <code>pixelate</code> - this pixellates the image, and accepts two parameters in an array. The first is the pixel block size, the second is a boolean that determines whether ot not to use advanced pixellation or not
<br/>![Pixelate filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_pixelate.jpg)
* <code>negate</code> - inverts the colours of the image
* <code>grayscale</code> - turns the image greyscale
* <code>edgedetect</code> - applies the edgedetect filter
* <code>emboss</code> - applies the GD emboss filter
<br/>![Emboss filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_emboss.jpg)
* <code>gaussian_blur</code> - applies the GD gaussian_blur filter
* <code>selective_blur</code> - applies the GD selective_blur filter
* <code>mean_removal</code> - applies the GD mean_removal filter
* <code>emboss2</code> & <code>emboss3</code> - different emboss methods which utilise the <code>imageconvolution()</code> matrix function
* <code>edgedetect2</code> & <code>edgedetect3</code> - different edgedetect methods which utilise the <code>imageconvolution()</code> matrix function
<br/>![Edge Detect 3 filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_edgedetect3.jpg)
* <code>gaussian_blur2</code> - a different blur method which utilises the <code>imageconvolution()</code> matrix function
<br/>![Gaussian Blur 2 filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_gaussian_blur2.jpg)
* <code>sharpen</code> - sharpens the image
* <code>rotate</code> - rotates the image byetween -360 or 360 degrees. This can alter the dimensions of the image
<br/>![Rotate filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_rotate.jpg)
* <code>round_pixelate</code> - a pixellation method which accepts a value between 0 and 255 which is the size of the pixels. The effect is a pixelised image which uses round instead of square pixels
<br/>![Round Pixelate filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_round_pixelate.jpg)
* <code>scatter</code> - an effect which scatters the pixels of the image. It accepts a parameter value between 0 and 50, which affects how much pixels can be scattered
<br/>![Scatter filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_scatter.jpg)
* <code>noise</code> - accepts a value between 0 and 255 which is how much noise is added to the image
<br/>![Noise filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_noise.jpg)
* <code>oil</code> - creates an oil painting effect. This effect accepts an array of 3 numbers: strength (0-255), difference (0-20), and brush size (0-50). The difference parameter affects the change in colour before it's reapplied as a brush
<br/>![Oil filter](https://raw.githubusercontent.com/AshleyJSheridan/maverick/master/docs/img/earth_oil.jpg)
