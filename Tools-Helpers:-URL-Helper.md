This helper adds functionality not available in the CodeIgniter URL Helper.

Functions

    url_title($str, $separator = 'dash', $lowercase = false)

**Overrides default CodeIgniter function.**

This behaves like the normal CodeIgniter url_title() function, except it adds Cyrillic alphabet support.

<table>
<tr>
<td>Name</td><td>Default</td><td>Required</td><td>Description</td>
</tr>
<td>str</td><td></td><td>Yes</td><td>The string to convert</td>
</tr>
<tr>
<td>separator</td><td>dash</td><td>No</td><td>Convert bad characters to this character</td>
</tr>
<tr>
<td>lowercase</td><td>false</td><td>No</td><td>Return result in lowercase?</td>
</tr>
</table>
     shorten_url($url = '')

Takes a long URL and uses the TinyURL API to return a shortened version.

<table>
<tr>
<td>Name</td><td>Default</td><td>Required</td><td>Description</td>
</tr>
<tr>
<td>url</td><td>	(Current URL)</td><td>	No</td><td>	The long URL</td>
</tr>
</table>
// usage

    shorten_url('https://www.google.com/search?q=what+is+tinyurl';);

// returns

    'http://tinyurl.com/cvwr4sn';
