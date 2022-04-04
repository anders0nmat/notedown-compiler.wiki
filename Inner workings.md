The notedown compiler takes a file and parses it to create an AST. To do so, one needs to provide a variety of [block handlers]() and [inline handlers]() for the compiler to choose from. Those handlers have a `canHandle()`-function, that indicates whether they apply to the current input. If they do so, the compiler calls them via the `handle()`-function to parse the given input and return an AST.

Notedown files are parsed by line. The `Parser`-class is responsible for parsing files.  
The following is a step-by-step description of what happens (per line):

### 1. Read first Token

There are three variables that specify the last read token:
- `lastToken`
- `lastString`
- `lastInt`

A tokenizer reads the first char and decides which token it belongs to. It is then written into `lastToken`. Depending on the token, more characters are read:
- `tokEOF` : This is always the token if there is no more content to read.
- `tokSpace` : The first char of `lastString` is the space character that caused this token. `lastInt` contains the amount of consecutive identical spaces.
- `tokText` : `lastString` contains the text.
- `tokNewline` : No additional information is needed.
- `tokSym` : Similar to `tokSpace`, the first char of `lastString` contains the symbol that caused this token to occure. `lastInt` cotnains the amount of consecutive identical symbols.
- `tokNumber` : somewhat similar to `tokText`, `lastString` contains the number that was read (allowing one dot at the end). `lastInt` contais the number.

### 2. Find a handler

If there was a handler before that didn't finish, check if it applies to this line.

If no, or there is no previous handler: Search through registered handlers for one that can handle the current input.
**The order in which handlers are registered is important.**
The later a handler is registered, the later it is checked if it applies. As soon as one handler is able to apply (`canHandle()` returns `true`), no other handlers are checked.

If no handlers apply, a default handler is used (named `H_default`), that is supposed to give an accurate reaction to unknown input (such as literally printing it). The default handler is `ParagraphHandler` by default.

### 3. Apply handler

The handler that was found is then called to consume the current input and convert it into an AST element.
It also tells whether it finished parsing or if there could be more to come.

Finally, the AST element is added to the document and the procedure repeats on the next line with step 1.

## How to create/register handlers

Handlers are identified by a unique name, which must be passed during register. You are free to choose those names but the general rule is:  
`H_name`: For block handlers  
`I_name`: For inline handlers  
where everything the underscore is in lowercase. It is possible to register oen handler with multiple names (aka aliases).  
The name is not used otherwise. *But that may change in the future.*

### Structure of a handler

A handler is a class, which inherits from `ParserHandler` or `InlineHandler` and should define the following functions:

- `createNew()` : Returns a `std::unique_ptr` with a new Instance of the class.
- `triggerChars()` : Returns a `std::string` containing all symbols that need to be treated as non-text.
- `canHandle(Parser * lex)` : Returns a `bool` indicationg whether the handler applies to the current input in `lex`. See [Parser](https://github.com/anders0nmat/notedown-compiler/wiki/Parser).
- `handle(parser * lex)` : Returns a `std::tuple<std::unique_ptr<_ASTElement>, bool>`, where the first argument is a `std::unique_ptr` to an AST element to insert into the containing [block element]() (can be `nullptr`) and the second argument is a `bool` indicating whether the handler is done and should no longer be used. If `true`, it will be checked with priority next time a line is to be parsed.
- `finish(Parser * lex)` : Returns a `std::unique_ptr` to an AST element to insert into the containing [block element]() (can be `nullptr`). This is called, if the handler unexpectedly does not apply to the next line.

### Important behaviour

This is important behavior that the `canHandle()`-function should have:
- Never return `true` on `lastToken == tokEOF`.

This is important behavior that the `handle()`-function should have:
- Return on a linebreak (`tokNewline`) and consume it.
- Inline handlers should always finish at a linebreak and should therefore never return anything in their `finish()`-function.
