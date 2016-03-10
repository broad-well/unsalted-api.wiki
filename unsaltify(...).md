# `unsaltify(package, options)`
 ***
### Description
`unsaltify` is a frontend function that executes the text (, image and/or background) replacements to a webpage. It is the main function of the API.

### Parameters
The parameters of this function are:

`package -> string`<br>
`options -> Array(string) optional`

### Usage
One may select a declared package (text / image) to use, or specify `random` (Random package). A list of available options can be found in the output of `options_available()`.

### Returns
`true` if parameters valid and executed, otherwise `false`.

### Examples
Replace a webpage's text, image, and backgrounds with contents of package `usp`: `unsaltify('usp')`<br>
Replace a webpage's text and image with contents of package `billnye`: `unsaltify('billnye', ['ignore-background'])`