# How PHP-CSAS Works

There are 4 main aspects of our app that provide the bulwark of CSAS's functionality:

1. String Marking

2. The Sanitize functions.

3. Function Overwriting 

4. The HTML parser

An overview of the semantics can be seen in the diagram below:

![Semantics Diagram](https://raw.githubusercontent.com/php-csas/php-csas/gh-pages/images/csas_semantics_diagram.png)

## String Marking:
Part of what allows CSAS to determine the potential danger of strings is it's ability to apply a label to a PHP string. This label is used to keep track of an unsafe string as it travels through the program. Whenever the string is used in the creation of a new string, like, for example, when it's used to create a sub-string, it's unsafe status is transferred on to its descendants.

Whether a string is considered safe or unsafe depends on its source. Unless intentionally marked unsafe by the user, like through the use of the csas() function, a string defined by the programmer, or generated via the program is always considered safe. A string read as input tends to be considered unsafe, with the level of safety dependent on where exactly it came from. Strings read locally from the server tend to be considered safer than input from the client. Additionally, marks are inherited between strings when one string is used to generate a new string. So a sub-string of an untrusted string will also be untrusted. 

An untrusted string remains that way until it comes time to output the string to the user. At this point, the string is evaluated, and marked with a more specific indicator in accordance to the particular way the string might be dangerous. The extension uses this indicator and the current context of the html parser to determine whether the string needs to be sanitized and if so, which sanitizer is appropriate.

## The Sanitization Functions
A string determined to be dangerous is run through a specific sanitizer function. First the extension must determine whether a string is dangerous and in what way. This is done through patterns in the string and the current context of the html parser. If the string is found dangerous it is sent to the appropriate function in our sanitizer library.
The sanitizer function then traverses the string replacing any unsafe characters with escape equivalents that will no be translated into unintended code. For instance, if a user submitted a post to a forum that contained html code, the html code bits would be replaced by safe equivalents and therefore, the browser won't interpret it as part of the website's formatting but just the text that was submitted. All without the need for explicit sanitization on the part of the server. It's handled automatically.
###Currently Supported Sanitizers:
As it currently stands CSAS supports the following auto sanitization:

* html attributes both quoted and unquoted

* javascript quoted attributes

* url attributes, including general sanitization, protocol sanitization, and sanitization of queries. 

New sanitizers can be added to the library as the potential contexts are expanded.

##Function Overwriting

Being able to overwrite functions was what allows our sanitization to be automatic. Several build in PHP function had to be overwritten in order to keep our extensions features happening in the background.Functions were generally overwritten by creating a sort of wrapper around the original function. The original function was stored away in a struct, and the new function takes its place in PHP's function table. To maintain implementation, the new functions typically call their overwritten counterparts, passing the parameters through and letting the old function do it's original processing. Outside of this function call, however, the new function does whatever operations it needs to in the context of CSAS. The kind of operations typically done is dependent on the type of function being overwritten.

CSAS typically overwrites either input functions, string functions, or output functions.
###Input Functions:
These functions typically take input from a source outside the program and generally output some sort of string. With these kinds of functions, CSAS passes the parameters through to the original implementation and after that returns marks the resulting string depending on the source of the input (determined by which function was called).

###String functions
These functions primarily deal with the modification of strings. They typically take a string and return a different string. An example of this is string concatenation, a function that produces a substring, conversion between a string and other types, or in some way modify the string and return a different string based on the results. Implementation for these kinds of overwriting functions is typically similar to Input functions. These functions typically try to maintain the markings between the inputted strings and the resulting strings. The assumption is that a string derived from an untrusted string should also not be trusted. They pass the parameters to their original functions, taking care of the non-CSAS related parts, before making sure to copy the untrusted markings of the input string onto the resulting string.

###Output functions
The final type of functions that were overwritten dealt with sending string to the client. This is where CSAS makes decisions about a string. Because the string has to be sanitized before being sent to the client and then the html parser's context must be updated, these functions have to be re-implemented rather than serving as a wrapper around the base function. Typically these functions will perform whatever operations are appropriate for the function. Then when the string is ready to be evaluated for safety, the function calls our new write function, that sanitizes the string if necessary, prints to the client and updates the html parser's context.

##HTML Parser:
The HTML parser is what allows CSAS to remain context sensitive. Responsible for taking safe input and sending it to the browser the html parser also keeps track of what operations are currently being performed by the page. This information is then fed back to the sanitizer functions, that use it to determine the potential threat of an untrusted string and which sanitizer would be appropriate to deal with it. For example, if the html parser is currently processing javascript, it will warn the sanitizer to escape javascript character. After sanitizing the string of any threat, the sanitizer can then pass the string back to the HTML parser who can send it on its way to the client's browser. The html parser can then update it's context for the next string it will receive.