Coding standards often abbreviated as CS among developers and they aim to keep code consistent to be easily readable and maintainable

Remember that the main advantage of standards is that every piece of code looks and feels familiar, it's not about this or that being more readable.


### Table of Contents
* Indenting and Line Length
* Control Structures
* [Function Calls](#function-calls)
* Class Definitions
* Function Definitions
* Arrays
* Comments
* Including Code
* [PHP Code Tags](#php-code-tags)
* Using SVN
* Example URLs
* Naming Conventions
* File Formats
* [Error Handling Guidelines](#error-handling-guidelines)
* Best practices

***
### Function Calls <a name="function-calls"></a>
Functions should be called with no spaces between the function name, the opening parenthesis, and the first parameter; spaces between commas and each parameter, and no space between the last parameter, the closing parenthesis, and the semicolon.

### PHP Code Tags <a name="php-code-tags"></a>
Always use `<?php ?>` to delimit PHP code, not the `<? ?>` shorthand.

### Error Handling Guidelines <a name="error-handling-guidelines"></a>
AbanteCart offers sophisticated mechanism to handle errors and debug code. 
Error handling controlled in admin -> system -> settings . Click System tab - here you have controls for error logging
<p class="note-description">
<b>Display Errors:</b> <br>
Log Errors<br>
Show Debug Info<br>
<b>Debug Level:</b><br>
Level 0 - no logs , only exception errors<br>
Level 1 - errors and warnings<br>
Level 2 - #1 + mysql site load, php file execution time and page elements load time<br>
Level 3 - #2 + basic logs and stack of execution<br>
Level 4 - #3 + dump mysql statements<br>
Level 5 - #4 + intermediate variable <br>
</p>