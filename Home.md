- [What is Notedown?](#what-is-notedown)
	- [So why does it exist?](#so-why-does-it-exist)
	- [Duh, you can do this by xyz with markdown, just google](#duh-you-can-do-this-by-xyz-with-markdown-just-google)
- [How does it work?](#how-does-it-work)

## What is Notedown?

Notedown is a language similar but not fully compatible to markdown.

### So why does it exist?

I wanted to write a compiler for quite some time. And while writing plans (in markdown) for the compiler and the language it is supposed to compile, i got quite frustrated with the open "chaos" in the world of markdown. Multiple compiler options which support different features, a lack of easy possibilities to add features and stay within standard definition (think colored text without breaking said document with other compilers) and some features i thought would be neat missing.

### Duh, you can do this by xyz with markdown, just google

Sure. But i wanted to write a compiler anyway, so why not write a compiler to better plan a compiler? And i cant complain about a language if i am the one designing it, right? I mean, every design flaw will be my fault. Checkmate!

And i am bad at googling...

## How does it work?

The notedown compiler uses a handler-system to parse its files. There are [block handlers]() and [inline handlers]() and the compiler chooses based on the situation which type to use. A handler then takes care of correctly handling the current input and parsing it into an abstract syntax tree (AST). From there on, the AST is modified, simplified and finally turned into HTML code.

To learn more see [Inner workings]().