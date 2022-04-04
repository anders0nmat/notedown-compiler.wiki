The parser is responsible for parsing a notedown document.

Although you should not need to know much about this class, there are some useful functions to know about that are listed here:

## Tokenizing

- `lastToken` : Contains the current token
- `lastString` : Contains string information about `lastToken` such as plain text
- `lastInt` : Contains integer data about `lastToken` such as amount of symbols read or the parsed number of `lastString`.
- `peektok()` : looks at the next character and returns its token (does not give additional information such as length, amount or other data)
- `gettok()` : consumes the current token and reads the next one, effectively writing new data to `lastToken`, `lastString` and `lastInt`
- `gettok(int num)` : Effectively identical to `gettok()` if `lastToken` is anything *but*  `tokSym` or `tokSpace`. Consumes `num` chars of token, calls `gettok()` if `lastInt <= num` and reduces `lastInt` otherwise. Useful if you parse closing characters and only need to consume one (or any other amount). Example use:
	
	File:
	```
	There is some Text here (And the classical
	Hello World (!execute showtime))
	```
	Input to handler: `Hello World (!execute showtime))`  
	Handler: 
	```c++
	gettok() // Consume opening '('
	
	toExecute = second_word_after('!')

	gettok(1) // consume one ')'
	```
	Output:
	```
	There is some Text here (And the classical
	Hello World 09:52:27)
	```
	Notice how one closing bracket is still there as opposed to calling `peektok()` which would have consumed the token and therefore *all* closing brackets.
- `currchar()` : Returns the char that caused result of `peektok()`. *Yes, it should be named peekchar() and yes, it is confusing that there is a function named this way doing something different*

## Parsing

- `parseLink(char delim)` : Intended for parsing text of structure `<url><space><command><delim>`. Returns a tuple of structure `{ url, command, success }`. `success` indicates whether it ended on `delim` or newline. Newline is automatically consumed. `command` can use `delim` in it, if it is inside of quotes (`"`).
	Example use:

	Input: `(some_id_without_spaces Text with "spaces (and delimiters)")`  
	Handler:
	```c++
	tie(url, command, success) = parseLink(')')
	```
	Variables:
	```
	url = some_id_without_spaces
	command = Text with "spaces (and delimiters)"
	success = true
	```
- `readUntil(function<bool(Parser *)>)` : Reads text until `func` returns `true` or newline (or EOF) is reached. Result is tuple of structure `{ string, success }`, where success indicates whether it returned because of `func`. If false, newline is automatically consumed. Func shall not return `true` on newline or EOF.
- `parseText(allowLb, unknownAsText, allowInlineStyling, symReturn)` : Parses text with additional flags:
  - `allowLb` : Whether a `<space><space><newline>` should be converted to a forced linebreak (`<br>`).
  - `unknownAsText` : Whether symbols without handler should be treated as text or return.
  - `allowInlineStyling` : Whether it is allowed to use inline styles. If false, behaviour depends on `unknownAsText`
  - `symReturn` : On which symbol to return (if it is registered as symbol)
  
  Return values are `{ ASTIlineText, success }` where success indicates whether it returned on linebreak. **Does not consume linebreak.**
- `parseLine(unique_ptr<ParserHandler> &)` : If you want to parse a line as if it was a line of document, you can use this function. It is also used to parse the document. You should not need to use this as the only use is in block elements and there is the BlockHandler template for this.
